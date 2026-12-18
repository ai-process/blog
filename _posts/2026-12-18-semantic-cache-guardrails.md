---
layout: post
title: "A semantic cache that never serves the wrong order: matching, scoping and guardrails in Keystone"
date: 2026-12-18 07:00:00 +0000
reading_time: 7
tags:
  - caching
  - guardrails
  - ktms
  - security
  - llm
description: "How Keystone's exact and semantic caches decide what counts as the same request, why numbers and personal data never take part in a near match, and how the guardrails pipeline of regex, PII and latent checks runs around them."
---

![Same question, different words](/assets/posts/semantic-cache-guardrails/06-semantic-cache.gif)

A semantic cache is the riskiest optimisation in an LLM stack. A miss costs one model call. A wrong
hit hands one customer the answer meant for another, and nothing in the logs looks wrong.

Keystone. The Model Switchboard. (KTMS) has an exact cache and, on top of it, an experimental
semantic one. Both are built around the same rule: anything that could make two requests mean
different things must match exactly, and only the wording of the last user message is allowed to
be fuzzy. This post goes through what that means in the code, and how the guardrails share the
same machinery.

Both features are off by default. The semantic cache and latent guardrails are marked Experimental
in 1.x.

---

## Turning it on

Caching is opt-in per request: `enable_cache` on gRPC or in the body of `/v1/chat/completions`, or
the `X-KTMS-Cache: true` header (handy for clients that can't add body fields, such as Claude Code
with `ANTHROPIC_CUSTOM_HEADERS`). On the server:

```bash
CACHE_ENABLED=true                        # exact cache in Redis
CACHE_TTL=1h
SEMANTIC_CACHE_ENABLED=true               # needs Redis; reuses CACHE_TTL and CACHE_MAX_BYTES
SEMANTIC_CACHE_SIMILARITY_THRESHOLD=0.95
```

A call with `data_classification: restricted` skips both caches whatever it asks for, so a stored
answer can't reach another key.

## The exact cache: what "the same request" means

The exact key in
[`internal/cache/hash.go`](https://github.com/ai-process/ktms/blob/main/internal/cache/hash.go) is
a SHA-256 over the API key ID, the configuration version, and every parameter that can change the
answer: effort, model override, system prompt, request instruction, max tokens, temperature,
`top_p`, stop sequences, seed, sorted attributes and every message.

```go
fmt.Fprintf(h, "key_id:%s\n", apiKeyID)
fmt.Fprintf(h, "cfg_ver:%d\n", configVersion)
```

Those two lines are the scoping. The cache is per API key: two keys never share an entry, even in
the same team. The config version means a rule or model change invalidates everything cached under
the old routing. Responses are encrypted at rest with the same keyring as vendor keys (the
[configuration reference](https://github.com/ai-process/ktms/blob/main/docs/configuration.md#rotating-the-encryption-key)
covers how it rotates), and a
response over `CACHE_MAX_BYTES` (1 MB) isn't stored.

A hit is still a call. It counts against the key's RPM limit, costs no tokens, and is recorded in
usage with `cache: hit`. It is also served only if the key may still use the model that produced
it.

## The semantic cache: fuzzy in one place only

After an exact miss, the semantic cache takes over
([`internal/cache/semantic.go`](https://github.com/ai-process/ktms/blob/main/internal/cache/semantic.go)).
It splits the request in two:

- **The utterance**: the final user message, or the request instruction when there are no
  messages. Only this is compared by meaning. A request that ends in a tool result or contains a
  non-text part isn't semantically cacheable at all.
- **The bucket**: a hash of everything else, built like the exact key: key ID, config version,
  encoder model and dimensions, parameters, and every earlier message.

Then the important part: numbers in the utterance go into the bucket, not the vector.

```go
for _, tok := range latent.Tokenize(text) {
	if strings.IndexFunc(tok, unicode.IsDigit) >= 0 {
		fmt.Fprintf(h, "num:%s\n", tok)
	}
}
```

"Convert 100 USD" and "convert 1000 USD" embed close together, and an embedding model can't be
trusted to keep them apart. Hashing every token with a digit into the bucket means they land in
different buckets and are never compared. "Refund order 1041" can't reuse the answer to "refund
order 1042".

Inside a bucket, the lookup encodes the utterance and scans up to `SEMANTIC_CACHE_MAX_ENTRIES`
(256) stored vectors by cosine similarity. The best one at or above the threshold (0.95 by default)
is served with `cached: true`, and the usage event gets `cache_match=semantic` and the
`cache_similarity` score, so you can audit near hits later.


### What is never cached

Two more rules sit in
[`internal/grpcapi/cache.go`](https://github.com/ai-process/ktms/blob/main/internal/grpcapi/cache.go):

**Prompts with personal data.** Before both lookup and store, the utterance goes through the PII
detector. A hit on "my email is a@x.com, where's my order?" would hand one person's answer to a
differently personal prompt, so such prompts don't take part at all.

**Answers with tool calls.** Their arguments echo specifics of the exact prompt.

Vectors are encrypted at rest along with the responses, since embeddings can be partly inverted
back to text.

## Where the vectors come from

Both the semantic cache and the latent guardrails use an encoder at `LATENT_ENCODER_URL`: any
OpenAI-compatible `/v1/embeddings` endpoint, such as a node serving a JEPA encoder. Each call is
bounded by `LATENT_ENCODER_TIMEOUT` (50 ms), and an in-memory LRU of 4,096 embeddings means the
guardrails and the cache encode a prompt once.

Without an encoder, or when it fails, KTMS falls back to a local hash encoder
([`internal/latent/hash.go`](https://github.com/ai-process/ktms/blob/main/internal/latent/hash.go)).
Be clear about what it is: lexical, not semantic. It hashes words, word bigrams and character
trigrams, so it catches rephrasings that share most of their words, not paraphrases that share
none. For a cache that matches by meaning, run a real encoder, and calibrate the threshold on your
own traffic with it.

## The guardrails pipeline

With `GUARDRAILS_ENABLED=true`, every prompt goes through
[`internal/guardrails`](https://github.com/ai-process/ktms/blob/main/internal/guardrails/guardrails.go)
in a fixed order:

1. **Prompt injection, by regex.** Three rules: instruction override ("ignore all previous
   instructions"), mode switch ("developer mode", "DAN mode"), and prompt leak ("reveal the system
   prompt"). `GUARDRAILS_PROMPT_INJECTION_ACTION` is `block` or `log`. Logs name the rule
   (`ignore_instructions`, `mode_switch`, `prompt_leak`), never the matched text, which could
   contain secrets.
2. **PII.** Email, phone, US SSN, IPv4, and card numbers that pass the Luhn check, so random
   16-digit IDs don't trigger it. `GUARDRAILS_PII_ACTION=block` rejects the call; `redact` replaces
   each value with a placeholder before the vendor sees it and puts the originals back in the
   answer.
3. **Latent screening** (Experimental, `GUARDRAILS_LATENT_ENABLED`). Each prompt, after redaction,
   is scored against centroids of four built-in categories: `prompt_injection`, `jailbreak`,
   `system_prompt_leak` and `data_exfiltration`. At or above `GUARDRAILS_LATENT_THRESHOLD` (0.70)
   it blocks or logs with `latent <category> intent detected`. You can add categories from a JSON
   file.

The tokenizer is built for evasion: it folds compatibility forms, diacritics, zero-width
characters and Cyrillic or Greek lookalikes into plain Latin, and joins "i g n o r e"-style spaced
letters back into a word.

The latent step fails open. The regex and PII checks have already run, and an encoder outage
shouldn't take the gateway down with it; the failure is logged and the call goes on.

### How the cache and the guardrails meet

An exact hit is served before the guardrails run. That is safe: an identical request under the
same key and config already passed them when it was first answered.

A semantic hit is different. The new utterance never passed the guardrails itself, so before a near
match is served, the utterance is screened. If a check would block it, the lookup is skipped and
the request takes the normal path, where the guardrails return the proper error.

## Before you turn it on

- Start with internal tools, where a wrong hit is an annoyance, not an incident.
- Watch `cache_similarity` in usage for a week before trusting the 0.95 threshold. The 0.70
  guardrail threshold is tuned for the local encoder; recalibrate it for a real one.
- Measure the overhead on your hardware:
  `go test -bench . ./internal/latent ./internal/guardrails ./internal/cache`.
- A Redis outage turns both caches into misses, not errors. The
  [dependency failures post](/2026/12/16/when-a-dependency-fails/) has the full table.

The reference is in the KTMS docs under
[Semantic cache and latent guardrails](https://github.com/ai-process/ktms/blob/main/docs/concepts.md#semantic-cache-and-latent-guardrails).
