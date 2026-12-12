---
layout: post
title: "Our Go service failed 96% of requests at 3,000 RPS, every failure under a millisecond"
date: 2026-12-12 07:00:00 +0000
reading_time: 5
tags:
  - golang
  - http
  - performance
  - debugging
  - ktms
description: "How Go's default HTTP transport, reached through vendor SDKs, ran a gateway out of outbound ports under load, and the one shared transport that fixed it: 4,000 RPS with no errors, p99 at 2,000 RPS down from 50–60 ms to 13 ms."
---

A failure that takes a second is a slow upstream. A failure that takes under a millisecond never
left the machine.

We hit the second kind while [benchmarking Keystone against nine other gateways](/2026/10/26/go-vs-python-llm-gateway/).
Keystone. The Model Switchboard. (KTMS) handled every step up to 2,000 RPS, then failed 96% of
requests at 3,000 RPS, each one almost instantly. This post is the debugging story, the fix, and how
to check whether your own Go service has the same problem.

---

## The symptom

The log said:

```
connect: cannot assign requested address
```

That is `EADDRNOTAVAIL` from `connect()`. The kernel had no free local port to give the outgoing
connection. Nothing was sent on the wire, which is why each failure was so fast: the request died
in a system call, not in the network.

A gateway that runs out of outbound ports at a few thousand requests per second is opening far too
many connections. With keep-alive, a busy client talking to one upstream should need roughly one
connection per concurrent request, reused over and over.

## The cause: two idle connections per host

The OpenAI, Anthropic and Gemini Go SDKs each accept an `*http.Client`, and if you don't pass one,
they use a default. All three ended up on `http.DefaultTransport`. Our client for judge endpoints
did too: it built a bare `&http.Client{}`.

`http.DefaultTransport` keeps at most `http.DefaultMaxIdleConnsPerHost` idle connections per host,
and that constant is 2. Under load, the sequence goes like this:

1. N requests to the same upstream are in flight at once, each on its own connection.
2. As they finish, the first two connections go back to the idle pool.
3. The pool is full, so the transport closes the other N − 2.
4. The next wave of requests finds two idle connections and dials new ones for the rest.

The side that closes a TCP connection first holds it in TIME_WAIT for a while, and here that side
was the gateway. Every request beyond two became a new connection and, a moment later, a socket in
TIME_WAIT that still owned its local port. At 3,000 RPS the ephemeral port range ran out.

Below the cliff it still hurt. A fresh TCP handshake on almost every call is extra latency, and the
benchmark's p99 at 2,000 RPS was 50–60 ms.

Where the upstream speaks HTTP/2, many requests share one connection and the per-host idle limit
matters much less. Plain HTTP/1.1 upstreams are where it bites: local inference servers such as
Ollama or vLLM, internal proxies, and test mocks.

## The fix: one transport for every vendor client

The fix is
[`internal/llm/http_client.go`](https://github.com/ai-process/ktms/blob/main/internal/llm/http_client.go),
26 lines in total:

```go
// vendorIdleConnsPerHost bounds the keep-alive pool per vendor host. Go's default of 2
// makes every concurrent request beyond two open a fresh connection; at a few thousand
// RPS the closed ones pile up in TIME_WAIT until outbound ports run out.
const vendorIdleConnsPerHost = 1024

var vendorHTTPClient = &http.Client{Transport: newVendorTransport()}

func VendorHTTPClient() *http.Client { return vendorHTTPClient }

func newVendorTransport() *http.Transport {
	t := http.DefaultTransport.(*http.Transport).Clone()
	t.MaxIdleConns = 0 // no global cap; the per-host cap below bounds the pool
	t.MaxIdleConnsPerHost = vendorIdleConnsPerHost
	t.IdleConnTimeout = 90 * time.Second
	return t
}
```

![96% of requests failed at 3,000 RPS; the fix was one transport](/assets/posts/shared-http-transport/03-transport.png)

A few choices in there are deliberate.

**Clone, don't build from scratch.** `Clone()` keeps everything the default transport gets right:
proxy settings from the environment, dial and TLS handshake timeouts, and HTTP/2 negotiation.
Only the pool sizes change.

**`MaxIdleConns = 0`.** The default transport also has a global cap of 100 idle connections across
all hosts. Zero means no global cap, so the per-host value is the real bound.

**No `Timeout` on the client.** Every call is already bounded by its context. `http.Client.Timeout`
covers the whole exchange, reading the body included, so a client-wide value would cut off long
streaming responses that are perfectly healthy.

**One client, shared.** A pool only helps if requests to the same host go through it. Each vendor
SDK now gets the same client
([`internal/registry/build.go`](https://github.com/ai-process/ktms/blob/main/internal/registry/build.go)),
and so do the client for local inference nodes and the plain HTTP calls to judge endpoints:

```go
opts := []option.RequestOption{option.WithAPIKey(key), option.WithHTTPClient(llm.VendorHTTPClient()), option.WithMaxRetries(0)}
```

The `WithMaxRetries(0)` next to it is a separate decision: the router retries and falls back
itself, so one router attempt is exactly one vendor call.

AWS Bedrock is the exception. Its SDK brings its own HTTP stack, configured through the AWS config
loader, and isn't on the shared client.

## The result

The same benchmark, rerun with the fix, on the same 4 vCPU machine:

- 4,000 RPS, the highest rate we tested, with no errors;
- p99 at 2,000 RPS down from 50–60 ms to 13 ms, against 11 ms for calling the mock upstream
  directly.

The fix landed in commit `6389270` ("fix: reuse vendor connections under load", #72) and first
shipped in 0.13.1, before 1.0.

## A test that would have caught it

A load test found this; a unit test now keeps it found.
[`http_client_test.go`](https://github.com/ai-process/ktms/blob/main/internal/llm/http_client_test.go)
starts an `httptest` server that counts new connections through `ConnState`, then runs 32 goroutines
doing 50 requests each through the vendor client:

```go
srv.Config.ConnState = func(_ net.Conn, s http.ConnState) {
	if s == http.StateNew {
		opened.Add(1)
	}
}
```

It fails if more than twice the number of callers, 64, connections were opened. Dials can race an
idle connection coming back to the pool, hence the slack. With Go's default of two idle connections
per host, the same load opens hundreds; the test's comment puts it at about fifteen times the
number of callers.

The test runs in milliseconds and needs no network beyond loopback. If your service talks to an
upstream through an SDK, it's a cheap test to copy.

## How to check your own service

- Find every place an SDK client is constructed and check whether you pass an `*http.Client`. If you
  don't, you're probably on `http.DefaultTransport`.
- Look for `&http.Client{}` without a `Transport`. It's the same default.
- Under load, count sockets in TIME_WAIT towards your upstream with `ss -tan state time-wait`. A
  number that grows with RPS means connections aren't being reused.
- Count new connections, not just requests, in a test like the one above.

None of this is specific to LLMs. It's specific to one service sending a lot of concurrent traffic
to a few hosts, which is what every gateway, proxy and API client does.
