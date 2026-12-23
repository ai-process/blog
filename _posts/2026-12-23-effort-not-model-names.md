---
layout: post
title: "Hardcoded model names are the new hardcoded IP addresses"
date: 2026-12-23 07:00:00 +0000
reading_time: 6
tags:
  - routing
  - ktms
  - architecture
  - migration
description: "Why a model name in application code ages badly, how Keystone routes by what a request needs and what models can do, with rules and fallback chains, and a step-by-step way to move existing call sites without changing behaviour on day one."
---

![Hardcoded model names](/assets/posts/effort-not-model-names/02-model-names.gif)

We used to put IP addresses in config files. Then a server moved, and someone spent a weekend
grepping. DNS fixed it: a service asks for a name, and someone else decides where that name points.

Today `model="gpt-4o"` sits in every service that calls an LLM, and models move faster than servers
ever did. New ones arrive every few weeks, old ones are retired on the vendor's schedule, prices
change, and rate limits hit at the worst moment. Each of those becomes a code change, a review and
a deploy, times the number of services.

This post is about the alternative in Keystone. The Model Switchboard. (KTMS): call sites state what
they need, models state what they can do, the gateway picks the model, and you can migrate an
existing codebase there one call site at a time without changing what any of them gets on the first
day.

---

## What a model name really says

Look at why a call site names a particular model. It is almost never "this exact model". It is
"a cheap, fast answer is fine here" or "give me the best reasoning available". The name is an
encoding of intent, frozen at the time someone wrote the code.

KTMS makes the intent explicit. A request states its **needs**: a topic and a level, such as
`general: basic` or `medical: proficient`. A model declares its **competencies** the same way. The
levels are ordered, `basic` < `proficient` < `expert`, and a model meets any need at its own level
or below. The operator chooses the topics; the code only names them. Everything else about a
request's purpose travels as free-form attributes (`task`, `language`, whatever matters to you),
which rules can match but Keystone itself does not interpret.

Over the OpenAI-compatible API that is the `model` value:

```python
client = OpenAI(base_url="https://ktms.internal/v1", api_key=os.environ["KTMS_API_KEY"])

reply = client.chat.completions.create(
    model="auto:general=basic",                        # what the call needs, not a model
    messages=[{"role": "user", "content": text}],
    max_tokens=300,
    user=user_id,                                      # per-user limits and reports
    metadata={"task": "classify", "action_id": "tickets.triage"},
)
```

An SDK that won't let you change the model value can send the header `X-KTMS-Needs: general=basic`
instead. `metadata` becomes the request's attributes; `action_id` is lifted out as the usage label.
Over gRPC the same request has `needs: {general: basic}`, `attributes` and `action_id`.

## Competencies: where the names live now

Model names don't disappear. They move into one registry, each with what it is good at:

```yaml
models:
  - {id: deepseek-chat,  vendor: deepseek, competencies: {general: basic}}
  - {id: gpt-4o-mini,    vendor: openai,   competencies: {general: proficient}}
  - {id: gemini-2.5-pro, vendor: google,   competencies: {general: expert, legal: proficient}}
```

With no rule at all, a request goes to the models that meet every need, ordered so that an expert
is not spent on a basic task and the cheaper of two equal fits goes first; the first three make the
chain. Rules are for the cases you want to pin, a tenant that must stay on one vendor or a language
with a model you trust:

```yaml
rules:
  - {name: spanish, priority: 30, attributes: {language: es},
     needs: {general: proficient}, use: [gemini-2.5-pro, gpt-4o-mini]}
```

A rule matches when the request needs each of its topics at least at the rule's level, and the
check is short enough to read in full:

```go
func RuleMatchesNeeds(ruleNeeds, needs map[string]string) bool {
	for t, l := range ruleNeeds {
		if LevelRank(needs[t]) < LevelRank(l) {
			return false
		}
	}
	return true
}
```

Validation keeps this safe to edit: a rule with needs must have a model in its chain that meets
them, and a rule can't point at nothing. A configuration that still describes models by the old
`efforts` routes exactly as before and keeps its catch-all rule per effort.

## Fallbacks: what moves the chain

`use` is a fallback chain, not a list of equals. Keystone tries the first model and moves to the
next one when:

* the model is paused after a vendor `429` or `503` with a long `Retry-After`;
* its circuit breaker is open after repeated upstream failures;
* the client's RPM for it is used up, or a token budget or spend cap would be crossed;
* a retryable error (`429`, `5xx`, a transport failure) survives one retry on the same model;
* the model answered but couldn't produce the requested JSON shape, even on a second try.

A terminal error, such as a request the vendor rejects as invalid, ends the chain: it would fail
the same way on every model. Every move down the chain is counted in
`ktms_fallbacks_total{from_model, to_model, reason}`, which is the metric to watch when a model you
depend on starts to wobble. The full table of vendor failures is in
[When a vendor fails](https://github.com/ai-process/ktms/blob/main/docs/concepts.md#when-a-vendor-fails).

Changing a rule is an Admin API call, a `ktms config apply`, or a click in the web console. Every
replica picks it up within `ROUTING_RELOAD_SECONDS` (60 by default). The cost of the indirection
is small: the benchmark in the KTMS docs puts Keystone's added latency at about 0.6 ms at p50.

## Migrating call sites without a big bang

A codebase with forty call sites can't switch in one pull request, and shouldn't. This is the order
that keeps every step reversible.

**1. Inventory.** List every call site with its model, before changing anything:

```bash
grep -rnE '"(gpt|o[0-9]|claude|gemini|deepseek)[-.a-z0-9]*"' --include='*.py' --include='*.go' --include='*.ts' .
```

**2. One client module.** Base URL, key, timeouts and attribution go in one place, read from
`KTMS_BASE_URL` and `KTMS_API_KEY`. Turn off the SDK's own retries: Keystone already retries once
per model and falls back, and two layers of retries multiply.

**3. Point it at Keystone, names unchanged.** Any `model` value that isn't `auto…` is an exact
model id, a `model_override`. It bypasses the rules but not throttles, spend caps or usage
reporting. The model must be registered in Keystone, or the call is a `bad_request: unknown model`.
Behaviour is the same as before, with one difference to know about: an override is a chain of one,
so there is no fallback yet. What you gain on day one is attribution and caps.

**4. Write down the needs of each call site.** A rule of thumb that holds up: `general: basic` for
classification, extraction and short answers; `proficient` for ordinary generation; `expert` for
multi-step reasoning and long documents; plus a domain topic where the call needs one
(`medical: proficient`). One line of justification per call site in the pull request is enough.

**5. Reproduce today.** Give each model honest competencies. Where a call site must keep its current
model for now, write a rule for its needs and attributes that starts with that model, followed by a
fallback. The switch changes nothing a user can see, except that an outage now has somewhere to go.

**6. Check before you switch.** For each set of needs and attributes the service uses:

```bash
ktms route explain tickets --needs general=basic --attr task=classify
```

The chain must not end in `no_vendor_key` or `no_capable_model`. [`ktms route explain` and canaries](/2026/12/21/route-explain-canaries/)
covers the output in detail.

**7. Switch the call site** to `auto:general=basic` and log `X-KTMS-Rule`, `X-KTMS-Vendor` and the
response's `model` at debug level. From here on, moving basic work to a cheaper model is a change to
`ktms.yaml`, planned with `ktms config plan` and applied in one place.

If a call site really can't know what it needs (a chat box where users ask anything), `model: "auto"`
lets a judge pick the general level; [How model: "auto" decides](/2026/10/28/how-model-auto-decides/) covers that
path.

## Where an exact name still belongs

Not every name is a smell. Embeddings need an exact model, because vectors from two models can't be
compared. An evaluation that compares models pins each one on purpose. And a call site that depends
on one vendor's feature is better served by an attribute and a rule whose chain holds only the
models that have it, than by a name in code.

The test is simple: if the model disappeared tomorrow, would you want a deploy, or a config change?
For most call sites the answer is the second, and that is what stating needs buys.

Docs: [Needs and competencies](https://github.com/ai-process/ktms/blob/main/docs/concepts.md#needs-and-competencies),
[Rules](https://github.com/ai-process/ktms/blob/main/docs/configuration.md#4-rules),
[Choosing a model and placement](https://github.com/ai-process/ktms/blob/main/docs/http-api.md#choosing-a-model-and-placement).
Code: [`internal/router/match.go`](https://github.com/ai-process/ktms/blob/main/internal/router/match.go),
[`internal/router/select.go`](https://github.com/ai-process/ktms/blob/main/internal/router/select.go),
[`internal/registry/competency.go`](https://github.com/ai-process/ktms/blob/main/internal/registry/competency.go),
[`internal/router/execute.go`](https://github.com/ai-process/ktms/blob/main/internal/router/execute.go),
[`plugin/skills/integrate/SKILL.md`](https://github.com/ai-process/ktms/blob/main/plugin/skills/integrate/SKILL.md).
