---
layout: post
title: "Before you change a rule: ktms route explain and canary weights"
date: 2026-12-21 07:00:00 +0000
reading_time: 7
tags:
  - routing
  - ktms
  - canary
  - cli
description: "How to see where a Keystone request would go before it goes there, what each 'dropped' reason means, and how weighted rules roll out a new model to a sticky share of users."
---

![ktms route explain](/assets/posts/route-explain-canaries/09-route-explain.gif)

A routing rule is a small piece of configuration with a large blast radius. One line in a
rule decides which model answers every request of a service. And when a request ends up somewhere
unexpected, the question is always the same: which rule matched, and why was the model I expected
skipped?

Keystone. The Model Switchboard. (KTMS) answers that question before the request is sent, with
`ktms route explain`. This post covers what it prints, how to read each reason, and how the same
routing code handles canary rollouts with weighted rules.

---

## A dry run on the real routing code

```bash
ktms route explain billing --needs general=basic
```

```text
rule: default   needs: general=basic   route mode: direct
#  MODEL                  VENDOR  STATE
1  gpt-6-luna             openai  kept
2  gemini-3.5-flash-lite  google  dropped: no_vendor_key
3  gpt-6.2-sol            openai  kept
tries: gpt-6-luna → gpt-6.2-sol
```

*(Real output from KTMS 1.12 on a scratch configuration. Your rules, models and keys will differ.)*

`billing` is the name of a client key, not a key value; the CLI refuses anything that looks like a
key. The command asks Keystone how a request carrying that key would be routed: which rule
matches, every model of the rule's chain kept or dropped, and the final order a real call would try.

`--needs` is what the request needs, a topic and a level, the same as `model: "auto:general=basic"`
over HTTP or `needs` over gRPC. Since 1.7 that replaced effort; [Keystone 1.7](/2026/11/26/keystone-1-7/)
explains why. `--effort low` still works until 2.0 and reads as `general=basic`, so an older script
prints the same table.

It is not a separate simulator. `AdminService/ExplainRoute` runs the same `planRoute` function a
real `GenerateText` call runs, with a trace attached. The chain filter is shared too:
`FilterChain` and `ExplainChain` both walk the chain through one function, `walkChain`, whose
comment says it exists "so a dry run cannot drift from a call". With a trace, routing never calls
the judge, and nothing calls a vendor. An `admin:read` key is enough.

The flags mirror what a request can carry:

```bash
ktms route explain billing --needs legal=basic --attr language=es   # attributes the rules match on
ktms route explain billing --auto                                    # model: "auto" without needs
ktms route explain billing --needs general=basic --placement nodes_only
ktms route explain billing --model gpt-6.2-sol                       # a model override, no rule
ktms route explain billing --needs general=basic --capability google_search
ktms route explain billing --needs general=basic --data-classification restricted
ktms route explain billing --modality translate --from fr --to de    # or judge, tts, image
```

With `--auto` and no needs, the output adds a line saying a real call would ask the judge first,
and shows the judge's fallback, medium (`general=proficient`). How the judge decides is covered in
[How model: "auto" decides](/2026/10/28/how-model-auto-decides/).

## When no rule matches

Once any model declares competencies, rules are optional: without a matching rule Keystone ranks
the models itself, and explain shows that ranking with an extra column:

```text
rule: (none: selected by needs)   needs: general=basic   route mode: direct
#  MODEL                  VENDOR  STATE                   EXCESS, USD/MTOK
1  gpt-6-luna             openai  kept                    +1, $0.2
2  gpt-6.2-sol            openai  kept                    +2, $3.438
3  gemini-3.5-flash-lite  google  dropped: no_vendor_key  -
4  gemini-4-carbon        google  dropped: no_vendor_key  -
tries: gpt-6-luna → gpt-6.2-sol
```

Excess is how many levels a model has above the need, so an expert is not spent on a basic task;
then the blended price `(3 × in + out) / 4` per million tokens. The first three kept models make
the chain, and the rest are shown as `dropped: chain_length`.

## Reading the reasons

Each dropped model carries one reason. They come from two places: the chain filter, and the checks
a call would make right now.

| Reason | What it means | What to do |
|---|---|---|
| `not_found` | The rule names a model that is no longer enabled | Fix the rule or re-enable the model |
| `effort` | The model's `general` competency is below the request's general need | Expected for a mixed chain, or raise the competency |
| `needs` | The model lacks a need of another topic, `legal=basic` for example | Expected, or add a model that has it |
| `capability` | The request needs `google_search`, `vision` or similar and the model lacks it | Usually expected |
| `no_vendor_key` | This client key has no credential for the model's vendor | `ktms vendor-keys set` |
| `key_policy`, `team_policy` | The key's or the team's `allowed_models` excludes it | Intended, or widen the policy |
| `placement` | `nodes_only` or `cloud_only` removed it | Intended |
| `circuit_open` | The breaker for this vendor and model is open after failures | Wait, or look at the vendor |
| `vendor_paused` | A 429 or 503 with a long `Retry-After` paused it | Shown with the time left |
| `node_unavailable`, `node_pool_disabled` | No node may take this local model now, or this server has no node pool | Check `ktms nodes list` |
| `language_pair` | A translate model that doesn't declare the requested languages | Add the pair to its `languages` |
| `chain_length` | Selection only: a capable model ranked below the first three | Nothing, it is a spare |

A model meets any need at its own level or below, so an `expert` model is kept for a `basic`
request. A model still described by the deprecated `efforts` list keeps serving exactly the
efforts it lists, as in 1.6. A pause prints its remaining time, `dropped: vendor_paused (41s left)`
for example. Behind it is the vendor back-off described in
[When a dependency fails](/2026/12/16/when-a-dependency-fails/).

If nothing is left, the last line says what a real call would get:

```text
rule: default   needs: general=basic,legal=basic   route mode: direct
#  MODEL                  VENDOR  STATE
1  gpt-6-luna             openai  dropped: needs
2  gemini-3.5-flash-lite  google  dropped: no_vendor_key
3  gpt-6.2-sol            openai  dropped: needs
tries: -
a call would fail: FAILED_PRECONDITION: no_vendor_key
```

The one model that knows some law is there, but this key can't pay for it. Had nothing in the chain
met the needs at all, the error would be `no_capable_model`.

Two limits are worth knowing. Rate limits and spend caps are not checked, because checking them
would mean taking a slot or reserving money. And circuit breakers and vendor pauses live in each
replica's memory, so `circuit_open` and `vendor_paused` reflect the replica that answered the admin
call, not every replica.

## A check you can put in CI

The configuration can live in a file and be planned before it is applied (`ktms config plan -f
ktms.yaml`). Plan tells you what changes; explain tells you what that means for a request. A small
script after `ktms config apply` on a staging Keystone catches the classic mistake of a new model
without a vendor key for the service that will use it:

```bash
for level in basic proficient expert; do
  ktms route explain billing --needs "general=$level" -o json \
    | jq -e '(.error // "") == ""' > /dev/null \
    || { echo "billing/$level would fail"; exit 1; }
done
```

A failing explain still exits 0, since the command itself worked, so the script checks the `error`
field. An unknown client key exits 5, as in the CLI's exit code table.

## Canary rollouts with weights

The second half of the problem is moving traffic to a new model without moving all of it. A rule
can carry `weights`, one positive integer per model in `use`:

```yaml
rules:
  - name: summaries
    priority: 30
    needs: {general: expert}
    attributes: {task: summary}
    use: [gpt-6.2-sol, gemini-4-carbon]
    weights: [90, 10]
```

Validation refuses a rule whose weights don't match its chain, or contain zero or a negative
number. Weights exist only in rules: selection without a rule has no canary. The draw happens in
`router.ResolveChain`, and it reorders rather than replaces:

```go
chain := make([]string, 0, len(rule.Use))
chain = append(chain, rule.Use[selectedIdx])
for i, m := range rule.Use {
	if i != selectedIdx {
		chain = append(chain, m)
	}
}
```

The picked model goes first; the others keep their order as fallbacks. So a request drawn for the
candidate falls back to the stable model on a retryable failure. Note the reverse too: requests
drawn for `gpt-6.2-sol` fall back to `gemini-4-carbon`, so the candidate also receives the stable
model's overflow.

### Sticky by user

A random 10% can give one user both models within one conversation. When the request has a
`canary_key` attribute, or a `user_id`, the draw is a hash instead:

```go
h := fnv.New64a()
_, _ = h.Write([]byte(rule.Name + ":" + hashKey))
val = int64(h.Sum64() % uint64(totalWeight))
```

The same user always lands on the same model for that rule. The rule name is part of the hash, so
being in the 10% of one rule says nothing about another rule. `canary_mode: random` turns stickiness
off for a request.

The arithmetic gives a useful property when you ramp up. A user is on the candidate when `val` is
at or above the first weight. Going from `[90, 10]` to `[80, 20]` moves users with `val` between
80 and 89 to the candidate, and everyone already on it stays there. That holds while the total
stays the same. Change `[90, 10]` to `[4, 1]` and the modulus changes, so users are reshuffled.

We checked this on a scratch Keystone with 200 user ids. At `[90, 10]`, 24 of them drew the
candidate. At `[80, 20]` it was 46, and all 24 were still among them. At `[4, 1]` it was 36, and
20 of the original 24 had moved back to the stable model. Keep weights summing to 100 and ramp in
steps.

### Check it before and after

`route explain` shows the draw. Without a key it draws at random on every run; with one it is
deterministic:

```bash
ktms route explain reports --needs general=expert --attr task=summary --attr user_id=u-6 -o json \
  | jq -c '{rule, weights, chain, models}'
```

```text
{"rule":"summaries","weights":[90,10],"chain":["gemini-4-carbon","gpt-6.2-sol"],"models":["gemini-4-carbon","gpt-6.2-sol"]}
```

`chain` is the order after the draw; `models` is what that user's call would try. User `u-6` is in
the 10%, on every run.

After the fact, every HTTP response carries `X-KTMS-Rule` and `X-KTMS-Vendor`, and the response's
`model` field is the model that answered. Usage events carry the rule and model of every call, so
comparing the two arms of a canary is a group-by over them. Why the logged model name matters is
the subject of [Which model answered?](/2026/11/26/which-model-answered/).

A rule can also mirror a share of traffic to a `shadow_model` without affecting the response, and
explain prints it as `shadow: <model> at 5%`. Shadow traffic is marked experimental in 1.x, so
treat it as a tool for comparing, not yet as a contract.

## The short version

* Before a rule change: `ktms route explain KEY --needs ...` for each kind of request the service
  sends.
* For a rollout: `weights` summing to 100, a `user_id` or `canary_key` on requests, and ramp in
  steps.
* After: read `X-KTMS-Rule` and the model in the response, not your config file.

Code: [`internal/grpcapi/explain.go`](https://github.com/ai-process/ktms/blob/main/internal/grpcapi/explain.go),
[`internal/router/match.go`](https://github.com/ai-process/ktms/blob/main/internal/router/match.go),
[`internal/router/select.go`](https://github.com/ai-process/ktms/blob/main/internal/router/select.go),
[`cmd/ktms/admin_cmd.go`](https://github.com/ai-process/ktms/blob/main/cmd/ktms/admin_cmd.go).
Docs: [Command-line tool](https://github.com/ai-process/ktms/blob/main/docs/console-and-cli.md#command-line-tool),
[Rules](https://github.com/ai-process/ktms/blob/main/docs/configuration.md#4-rules),
[Needs and competencies](https://github.com/ai-process/ktms/blob/main/docs/concepts.md#needs-and-competencies).
