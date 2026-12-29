---
layout: post
title: "Smooth weighted round-robin for GPU nodes of different speed"
date: 2026-12-29 07:00:00 +0000
reading_time: 6
tags:
  - golang
  - load-balancing
  - gpu
  - ktms
description: "Weighted random and plain weighted round-robin send bursts to the strongest box. How Keystone picks a local GPU node with smooth weighted round-robin, and where the weights come from: base weight, measured speed and load."
---

![Same weights, 5:1:1. The order decides how long a GPU's queue gets.](/assets/posts/smooth-weighted-round-robin/10-smooth-wrr.png)

Keystone. The Model Switchboard. (KTMS) can serve models from your own machines: a Mac Studio, a
Linux box with a 4090, an older card under a desk. The
[local nodes post](/2026/12/14/local-nodes-freetoken/) covers how a machine joins the pool. This
one is about a smaller question: when three nodes can take the next request, which one gets it?

The answer lives in
[`internal/nodes/selector.go`](https://github.com/ai-process/ktms/blob/main/internal/nodes/selector.go),
and the part that picks is about fifteen lines.

---

## Weights, and why the order matters

Nodes are not equal, so each one gets a weight. The obvious ways to use weights are a weighted
random pick or plain weighted round-robin: with weights 5:1:1, send five requests to A, then one
to B, one to C, and repeat.

Both are fine on average and bad in the short run. Plain WRR goes `A A A A A B C`. Weighted random
can do the same by chance. On a web upstream five requests in a row is nothing. On a GPU running
an LLM, it means requests waiting in that box's queue while the other two sit idle, and with LLMs
a queue means seconds, not milliseconds.

What we want is the same 5:1:1 share, spread out over time.

## Smooth weighted round-robin

Keystone uses smooth weighted round-robin, the algorithm nginx uses for its upstreams. Every node
keeps a running score. On each pick:

1. add each node's weight to its score;
2. take the node with the highest score;
3. subtract the total weight from the winner's score.

The winner drops back by exactly as much as everyone gained together, so the scores always sum to
zero and nobody runs away. Here is the 5:1:1 case, one pick per row:

| Pick | Scores after adding (A, B, C) | Winner | Scores after subtracting 7 |
|---|---|---|---|
| 1 | 5, 1, 1 | A | −2, 1, 1 |
| 2 | 3, 2, 2 | A | −4, 2, 2 |
| 3 | 1, 3, 3 | B | 1, −4, 3 |
| 4 | 6, −3, 4 | A | −1, −3, 4 |
| 5 | 4, −2, 5 | C | 4, −2, −2 |
| 6 | 9, −1, −1 | A | 2, −1, −1 |
| 7 | 7, 0, 0 | A | 0, 0, 0 |

The order is `A A B A C A A`: five to A, one each to B and C, with B and C spread through the
cycle instead of bunched at the end. After seven picks the scores are back at zero and the cycle
repeats. Where two cycles meet, A still gets four in a row: with five sevenths of the traffic,
some run is unavoidable, but it is shorter than plain WRR's five. No randomness, no state beyond
one number per node.

In Keystone the loop looks like this (shortened):

```go
s.mu.Lock()
defer s.mu.Unlock()

var totalWeight, maxCur float64
var best *Candidate
for i, c := range eligible {
	id := c.Snapshot.Meta.NodeID
	totalWeight += c.EffectiveWeight
	s.curWeight[id] += c.EffectiveWeight
	if i == 0 || s.curWeight[id] > maxCur {
		maxCur, best = s.curWeight[id], c
	}
}
if best != nil {
	s.curWeight[best.Snapshot.Meta.NodeID] -= totalWeight
}
return best, nil
```

`curWeight` is a `map[string]float64` on the `Selector`, guarded by a mutex. It lives in the memory
of the gateway process, so each Keystone replica keeps its own scores and interleaves its own
traffic.

## Where the weights come from

A fixed 5:1:1 would already beat weighted random. But a GPU's speed is not a constant: the model
on it, the prompt lengths and other work on the same box all change it. So KTMS recomputes every
candidate's weight on every pick:

```
W_eff = base_weight × F_perf × F_load
```

**Base weight** is what the node claims at registration: `ktms-node --base-weight`, 100 by
default. The node key it registers with can carry a cap, `max_base_weight`, so a node can't claim
more of the pool than its owner allowed.

**F_perf** compares the node with the pool average for the same model:

```go
// clamp(0.7 * (TPS / avgTPS) + 0.3 * (avgTTFT / TTFT), 0.1, 2.0)
fPerf = math.Max(0.1, math.Min(2.0, 0.7*tpsRatio+0.3*ttftRatio))
```

TPS is output tokens per second of finished requests. TTFT is time to first token, normalised per
1,000 input tokens so a long prompt doesn't make a fast node look slow. Both are kept per node and
model as exponential moving averages in Redis, updated by a small Lua script with α = 0.2. A node
twice as fast as the average on both measures gets `F_perf` = 2.0, the top of the clamp; the
clamp keeps one outlier node from taking all the traffic or none.

**F_load** looks at how busy the node is right now:

```go
// F_load: max(0.1, 1 - util^2). Other clients' requests waiting in the
// engine count as load, so a node they keep busy draws less traffic.
fLoad = math.Max(0.1, 1.0-util*util)
```

`util` is in-flight requests divided by the node's slots. The square keeps a half-loaded node at
75% of its weight and drops sharply only near full. The "other clients" part matters for shared
machines: vLLM, TGI and llama.cpp report running and waiting requests in their metrics, and the
node agent forwards them in heartbeats. If someone else's work is queued in the engine, Keystone
counts it, and the node draws less of our traffic.

Because the weights change between picks, the scores from the table above never settle into a
fixed cycle in production. That's the point: a node that slows down or fills up loses share at the
very next request, without any rebalancing step.

## Before the weights: who is eligible at all

Smooth WRR only runs over the best group of candidates. Before it, `SelectNodeForCapability`
filters and sorts:

- **States.** Offline, draining and paused nodes are out. A node reporting GPU temperature of
  88 °C or more, or 98% utilisation or more, is `SUSPECT`. Healthy nodes win over suspect ones.
- **Capacity.** A node with all its slots taken is skipped.
- **Warm over cold.** A node that already has the model loaded wins over one that would have to
  load it.

The first non-empty group out of healthy-warm, healthy-cold, suspect-warm and suspect-cold goes to
the WRR loop. Only if all four are empty does Keystone try nodes whose circuit breaker is open:
warm ones first, one probe at a time, and the probed node's score is reset to zero. The
[dependency failures post](/2026/12/16/when-a-dependency-fails/) has more on the breakers.

If every node that serves the model is simply full, the selector returns `ErrNodePoolFull`. The
request may then wait for a slot up to the model's queue timeout (at most 250 ms for interactive
callers), and if none frees up in time, the routing chain moves on to its next model.

## Try it on your own numbers

The table above is easy to reproduce: three counters, add, pick the maximum, subtract the total.
Change 5:1:1 to your own nodes' weights and you'll see the order a pool of them would get before
speed and load start moving the weights.

How do you balance across backends of different speed: weights, least-connections, or power of
two choices?
