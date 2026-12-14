---
layout: post
title: "Local inference nodes with cloud fallback: what a node does, and what 1.5 added"
date: 2026-12-14 07:00:00 +0000
reading_time: 7
tags:
  - nodes
  - ktms
  - local-llm
  - ollama
  - freetoken
description: "How Keystone routes to Ollama, vLLM, llama.cpp and FreeToken boxes on your own hardware, when it gives up on a node and calls the cloud, and what Keystone 1.5 added for the people whose machines these are."
---

![A node pool with a cloud model behind it](/assets/posts/local-nodes-freetoken/03-local-nodes.gif)

Most teams have hardware that could answer some of their LLM calls: a Mac under a desk, a Linux
box with an RTX card. The calls still go to a cloud vendor, because nobody wants a service to
depend on a colleague's machine.

Keystone. The Model Switchboard. (KTMS) treats such a machine as one more model in a fallback chain.
The service asks for an effort, the node answers when it can, and the next model in the chain,
usually a cloud one, answers when it can't. This post walks through how the gateway decides that
a node "can't", and what 1.5.0 added: a FreeToken engine, a desktop tray, pause and schedule from
KTMS, and restricted calls that never leave your hardware.

---

## What a node is

A node is `ktms-node`, an agent that runs next to an inference engine: `ollama`, `vllm`, `tgi`,
`llamacpp`, `freetoken`, or a `generic` OpenAI-compatible server. It registers with Keystone using
a node key bound to one node id, and sends heartbeats with the loaded models, GPU metrics and the
engine's own queue. vLLM, TGI and llama.cpp expose running and waiting requests in `/metrics`
(start `llama-server` with `--metrics`); Ollama has no such API, so its nodes report no queue.

On a Mac or a Linux box, one command installs Ollama, the model and the agent as background
services:

```bash
curl -fsSL https://raw.githubusercontent.com/ai-process/ktms/vX.Y.Z/scripts/install-node.sh | sh -s -- \
  --proxy proxy.example.com --node-id anna-mac --model gemma4:26b-a4b-it-qat
```

KTMS dials the node, so the node has to be reachable. With `--expose=cloudflared` the agent puts a
small gateway in front of the engine and a Cloudflare quick tunnel in front of that. The gateway
forwards only `POST /v1/chat/completions` and `GET /v1/models`, so pulling or deleting models is
not reachable from outside.

On the gateway, the node's model is a model of vendor `local` whose `id` is the Ollama tag, with a
`queue_timeout_ms`. That number is the heart of the fallback.

## When a node is "busy"

The node pool lives in Redis: registrations, heartbeats and slot leases. A call to a node model
goes through
[`internal/nodes/node_adapter.go`](https://github.com/ai-process/ktms/blob/main/internal/nodes/node_adapter.go)
in three steps.

**A free slot right away.** The selector picks a node and takes a lease. Warm nodes come before
cold ones: if any node has the model loaded and a free slot, nodes that would have to load it are
not considered. Among the rest, the weight is
`base_weight × F_perf × F_load`, spread with smooth weighted round-robin
([`selector.go`](https://github.com/ai-process/ktms/blob/main/internal/nodes/selector.go)).

**A predicted wait.** If every slot is taken, the adapter estimates the wait from Little's law
before waiting at all: the queue position (in-flight requests, minus slots, plus the engine's own
queue of other clients) times the average request duration, divided by the slots. The duration
comes from each node's measured tokens per second, with a 500 ms default before there is any
telemetry. If the estimate is longer than the timeout, the call goes straight to the next model:

```go
waitEstMs := (float64(queuePos) * durationEMA) / totalShare
if waitEstMs > float64(timeout.Milliseconds()) {
	return nil, "", ErrNodeSlotExhausted // next model in the chain
}
```

**A short poll.** Otherwise it polls for a slot with jittered backoff until the timeout.

The timeout depends on who is waiting. A call with a `user_id` attribute is treated as
interactive, and its queue wait is capped at 250 ms to protect time to first token. A service
call without one (the gateway identifies it as `svc:<key name>`) waits the model's full
`queue_timeout_ms`. A nightly summarizer can wait two seconds for a free Mac; a chat user can't.

Placement decides whether the cloud is allowed at all. The default `nodes_first` tries nodes, then
cloud models; `auto:nodes-only` keeps the call on nodes; `auto:cloud-only` skips them. The
[`model: "auto"` post](/2026/10/28/how-model-auto-decides/) covers how effort is chosen before
any of this runs.

![Your GPUs first, the cloud when they are busy](/assets/posts/local-nodes-freetoken/05-nodes.png)

## FreeToken as a node engine

[FreeToken](https://github.com/FlashML-org/FreeToken) runs large MoE models on one consumer NVIDIA
RTX (30 to 50 series): expert weights stay in RAM and the GPU caches the experts in use. One card
makes a capable node and a fragile single point of failure, which is the case the fallback chain
is for. 1.5.0 added `--engine freetoken`:

```bash
ft serve --model <hf-id or path> --served-model-name qwen3.6-35b
./bin/ktms-node --proxy-addr proxy.example.com:443 --tls --engine freetoken
```

The inspector in
[`internal/nodeagent/freetoken.go`](https://github.com/ai-process/ktms/blob/main/internal/nodeagent/freetoken.go)
reads three endpoints on `127.0.0.1:1919`, FreeToken's default:

- `/v1/models` for the model and its context length;
- `/health`: the model counts as warm only once it says `ok`, so a node still reading weights is
  reported cold and skipped while a warm node exists; `error` reports no models at all;
- `/v1/stats`, whose `requests.active` counts every admitted request. FreeToken generates 4 at a
  time by default (`--max-running-requests`), so the agent splits the count:

```go
active := stats.Requests.Active
if active <= limit {
	return EngineLoad{Running: active}, nil
}
return EngineLoad{Running: limit, Waiting: active - limit}, nil
```

Those waiting requests feed the predicted wait above, so a box busy with someone else's clients
hands calls to the next model. FreeToken rejects `response_format`, so its nodes get the JSON
schema in the prompt; declare `no_structured_output` on the model and the router checks the reply
and retries a wrong shape. `ktms-node doctor` says when `ft` is missing, the key is wrong or the
model is not loaded. We have not run a FreeToken node
on a real RTX card ourselves yet, so there are no speed numbers here.

![FreeToken node in Keystone 1.5](/assets/posts/local-nodes-freetoken/freetoken.gif)

## The owner's side: schedule, pause, tray

A node on someone's own machine has to give the machine back. The agent follows a schedule in
local time, one rule per line:

```
# [days] HH:MM-HH:MM level
23:00-07:00 100
07:00-10:00 50
mon-fri 10:00-23:00 0
```

The level is the share of time the node spends on gateway requests. The gateway gives it
`ceil(max_concurrent × level)` slots and, where rounding up overshoots, holds the slot idle after
each request: one slot at 50% means a 20 s request, then 20 s idle
([`capacity.go`](https://github.com/ai-process/ktms/blob/main/internal/nodes/capacity.go)). At 0%
the gateway sends nothing, the agent's own gateway answers 503 after a 5 s grace, and the agent
unloads the models from Ollama; it loads them again `--warmup` (5 minutes by default) before the
next window.

1.5.0 added three things on top.

**Pause and level by hand.** The owner overrides the schedule from the same machine, for 1 minute
to 24 hours:

```bash
ktms-node pause 10m              # 0% for 10 minutes, then the schedule again
ktms-node pause 10m --now        # also cut the requests running now
ktms-node level 30 --for 1h      # 30% for an hour
ktms-node resume
```

These talk to the agent over an owner-only Unix socket (mode 0600) that never returns the node key
or any token. A manual pause does not
warm the models before it ends, so the memory stays free for the owner.

**A tray app.** `install-node.sh --tray` adds a menu bar app on macOS or a tray icon on Linux. It
shows the level and a countdown during a pause, pauses for 5, 10 or 30 minutes, edits the schedule
as a week grid, and shows the machine's usage log. Quitting it leaves the node running.

**Schedule set by KTMS.** With `--schedule-source=ktms` (the tray's "Schedule set by KTMS") the
node takes its schedule from the gateway instead of the local file:

```bash
ktms nodes schedule set anna-mac --file office-hours.txt
ktms nodes schedule override anna-mac --level 0 --for 2h
```

It reaches the node with a heartbeat within about 15 seconds, the node stores the last one it got,
and the owner's own pause or level on the machine still wins.

## Restricted calls

`placement: nodes_only` is a preference of one request. 1.5.0 added a guarantee:
`data_classification: restricted`, set on a request, a key or a whole team.

```bash
ktms keys mint scribe --team clinic/notes --data-classification restricted
```

A restricted call routes as `nodes_only`, and when every node fails it gets
`UNAVAILABLE vendors_unavailable` instead of a cloud fallback. The auto-effort judge is asked only
on nodes. The response cache is skipped, so the answer can't be served to another key. A request
can add the restriction but never lift its key's or team's. One caveat from the README: it covers
the model chain, not `LATENT_ENCODER_URL` or MCP servers, so point those at your own
infrastructure too.

## Where to start

Start with service traffic: it tolerates a two-second queue, and a busy node costs it only a
fallback. If a node doesn't appear, run the install command again with `--doctor`. The full reference is in the README under
[Run a node](https://github.com/ai-process/ktms/blob/main/docs/nodes.md#run-a-node) and
[FreeToken](https://github.com/ai-process/ktms/blob/main/docs/nodes.md#freetoken).
