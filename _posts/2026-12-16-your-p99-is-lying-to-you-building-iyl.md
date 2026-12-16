---
title: "Your p99 Is Lying to You: Building iyl in 6,000 Lines of iyi"
subtitle: "Most load testers tell you how fast your server answers. iyl tells you how long your users waited, and fails the build when it's too long."
date: 2026-12-16 15:00:00 +0300
categories: programming iyi benchmarking ci
description: "iyl is a single-binary HTTP load tester written in 6,000 lines of pure iyi with zero third-party dependencies. Here is why naive p99 lies, how capacity bisection works, and what building a real systems tool in iyi looked like."
---

Six months ago I shipped [cryload 5.0.0](/cryload-5-release), a CI-first HTTP load tester written in Crystal. It solved a specific annoyance: failing a pipeline when p99 crossed a threshold, without wrapping `wrk` in bash and `awk`.

Then I watched what happened when a server stalled in the middle of a run, and realized the number failing the build was still lying.

Most load testers time a request from the moment the client writes the first byte to the moment the response comes back. That measures how fast your server answered the requests it got around to serving. It does not measure how long your users waited while your server was frozen, paused in GC, or saturated behind a full queue.

That gap has a name — coordinated omission — and it is the reason a pipeline can print `p99: 44ms · PASS` during an outage.

So I built [iyl](https://github.com/sdogruyol/iyl): a single-binary HTTP load tester written from scratch in 6,000 lines of [iyi](/why-i-built-iyi), with zero third-party packages.

## The lie in your p99

Consider a concrete run: you ask for 200 requests per second across 16 connections, and four seconds in, the target freezes for 1.5 seconds.

A client that times each request from when it was *sent* sees the 16 in-flight requests stall, waits for them to finish, and resumes sending. During the freeze it sends nothing new. When the run ends, the numbers look harmless:

| Metric | Timed from send (service) | Timed from due (iyl) |
|---|---|---|
| p50 | 336 us | 1.00 ms |
| p90 | 41.85 ms | 1.00 s |
| p95 | 42.27 ms | 1.25 s |
| **p99** | **44.43 ms** | **1.43 s** |
| p99.9 | 1.49 s | 1.49 s |
| `--max-p99 100ms` | **PASS (exit 0)** | **FAIL (exit 1)** |

Both numbers are describing the exact same run against the exact same server. The `44.43 ms` service p99 is mathematically true for the requests that entered the server. The `1.43 s` corrected p99 is what users actually experienced, because the 200 requests scheduled during the freeze did not vanish — they waited in line (worst send delay: `1.42 s`).

Under saturation, the lie gets worse. Ask a target that takes 200 ms per request for 50 requests a second on a single connection. The server happily answers 5 requests a second with a service p99 of `203.6 ms`. Meanwhile, users waited `3.46 s` at p99, and 130 out of 150 scheduled requests were skipped because the client fell behind its own clock.

`iyl` reports both columns — service time and corrected latency — alongside `send delay` and explicit schedule accounting (`requested`, `attained`, `scheduled`, `issued`, `skipped`). And when you pass `--max-p99 100ms`, the gate reads the corrected number, not the flattering one. A target that stalls cannot make its own numbers look better.

## From cryload to iyl

People who read my earlier posts will reasonably ask why I wrote a new tool instead of keeping everything in `cryload`.

Two reasons. First, `cryload` taught me what I got wrong the first time. Fixing coordinated omission, schedule accounting, traffic stages, capacity search, and post-clock body assertions was not a flag on top of an old loop — it meant designing the scheduler and the tally model around scheduled due times from line one.

Second, [iyi](/why-i-built-iyi) needed a real systems test. Porting Kemal's router proved that `iyi`'s module rules, traits, and derive-scoped macros could express an idiomatic web DSL. It did not prove that you could ship a multithreaded networking binary with built-in TLS, exact histograms, TOML config, JUnit/JSON output, and static musl builds across Linux, macOS, and Windows without reaching for a single external package. `iyl` is that proof: 6,000 lines of `iyi`, 2,200 lines of tests, and an `iyi.mod` file with one line in it:

```text
module github.com/sdogruyol/iyl
```

## Don't guess capacity. Ask.

In CI, picking a fixed rate is usually guesswork. You pick `100 req/s`, it passes for six months, and you never notice that your service's real ceiling dropped from `240 req/s` to `110 req/s` until Black Friday.

`iyl find-limit` flips the question around. Give it your gates and let it search for the highest sustainable rate that still holds them:

```sh
iyl find-limit http://localhost:3000/api -c 64 -d 10s \
  --max-p99 100ms --max-fail-rate 0.1 --min-limit 80
```

It doubles until a gate breaks, then bisects until the bracket narrows within your precision target (default 5%). Against a single-threaded target doing 10 ms of work per request (`32` connections, `2s` trials, starting from `40/s`):

| Trial | Rate asked | Attained | Corrected p99 | Result |
|---|---|---|---|---|
| 1 | 40/s | 40.3/s | 16.35 ms | PASS |
| 2 | 80/s | 80.1/s | 13.73 ms | PASS |
| 3 | 160/s | 99.3/s | 1.23 s | FAIL (`max-p99`, attainment 62.06%) |
| 4 | 120/s | 91.5/s | 713.3 ms | FAIL |
| 5 | 100/s | 99.0/s | 29.54 ms | PASS |
| 6 | 110/s | 99.3/s | 222.7 ms | FAIL |
| 7 | 105/s | 99.2/s | 126.3 ms | FAIL |

Seven trials, and you get a clean verdict: `LIMIT holds 100/s; 105/s does not`. Pair it with `--min-limit` in CI and a capacity regression fails the build even before latency crosses your SLA at nominal traffic.

## Traffic shapes and assertions that don't poison latency

Real traffic does not arrive as a flat rectangle, and an HTTP `200` is not proof that your endpoint worked.

For shaped runs, `--stages` takes steps, linear ramps, and pauses, with per-stage gates:

```sh
iyl http://localhost:3000/api -c 64 \
  --stages "30s:100,1m:100-500,30s:500,30s:0,30s:100" \
  --stage-threshold "2 max-p99 400ms" \
  --stage-threshold "5 max-p99 150ms"
```

Linear ramps compute exact slot due times analytically by integrating the rate curve (`from*t + (to - from)*t^2/(2d) = m`), and every request is attributed to the stage in which it was *scheduled*, not the stage in which the response happened to limp back.

For correctness under load, assertions check the response body after the latency timer stops:

```sh
iyl http://localhost:3000/orders/1 -d 30s -c 32 \
  --assert-json '.status == ok' \
  --assert-json '.items[0].price < 20' \
  --assert-json '.error missing' \
  --assert-body-not-contains 'Traceback'
```

Stopping the clock before running assertions means JSON parsing does not inflate your latency numbers, while still catching the classic failure mode where an overloaded backend returns `200 OK` with an empty body or a serialized stack trace.

For pipelines, `iyl` also handles the boring pieces that usually turn into glue scripts: `iyl.toml` with `[profile.*]` overrides and `${ENV}` checks, `--baseline` regression gates and `iyl compare`, outputs in `text`, `json` (`schema_version: 1`), `csv`, `markdown`, and `junit`, automatic GitHub Actions annotations, and exit codes that actually mean something (`0` pass, `1` gate breached, `2` config/usage/fd-limit error, `3` target unreachable).

## Under the hood: 6,000 lines of iyi

Writing `iyl` in `iyi` forced real engineering choices across the compiler and standard library. A few details worth calling out:

- **Compile-time immutability across threads.** Workers run on `iyi`'s thread pool (`spawn_parallel`), with each connection running as a cooperative task yielding on network I/O. The shared `Plan` is verified immutable at compile time through `iyi`'s `Share` constraint. Cross-thread mutable state is isolated to a small `Live` struct of atomics. Each worker writes into its own lock-free `Tally` and histograms, merged once at the end (Welford's algorithm for mean/variance, merged in parallel via Chan et al.).
- **Zero-`Math.log` histograms.** `iyl/histogram.iyi` uses 2,203 log-spaced buckets growing by `1.01` (1% relative precision from `1 µs` to `1 hour`). Bucket edges are precomputed into an immutable `List(Float64)` before workers start, so recording a sample does a binary search with no `Math.log` call on the hot path. Primary histograms use a ~17 KB dense array; per-URL and per-status breakdowns use sparse maps.
- **Zero-copy HTTP/1.1 + stdlib TLS.** `iyl/wire.iyi` parses responses in place inside a per-connection fixed buffer (marked `@[Unsafe]` with explicit bounds invariants) on top of `std/socket` and `std/tls` (TLS 1.3 and 1.2, no OpenSSL). Transport errors are classified into 13 fixed fault categories (`dns_failure`, `connect_timeout`, `tls_error`, `connection_reset`, etc.). Stale keep-alive connections trigger one clean retry for idempotent methods per RFC 9110 §9.2.2, and cross-origin redirects strip `Authorization` and `Cookie` headers.
- **Preflight FD-limit checks.** Before opening sockets, `iyl/fdlimit.iyi` uses compile-time platform flags to call `prlimit64` on Linux or `setrlimit` on macOS and raises the open-file limit if needed — failing fast with exit `2` instead of spewing half-broken `EMFILE` errors mid-benchmark.

How fast does a pure `iyi` load generator actually run? Here are the scaling numbers against `iyi`'s own HTTP server (2-byte loopback answers, both built `--release`, median of three 3-second runs, 128 connections, Windows 11 on 12 virtual CPUs under QEMU):

| Workers (`-w`) | Requests / sec | p50 | p99 |
|---|---|---|---|
| 1 | 18,554 | 5.95 ms | 26.7 ms |
| 4 | 100,912 | 0.88 ms | 5.95 ms |
| 8 | 181,637 | 0.54 ms | 2.94 ms |
| 12 | 184,178 | 0.57 ms | 2.63 ms |

On one worker, `iyl` reached **96%** of a bare socket write/read loop on the same machine (`19,266 req/s`).

And the release artifacts are tiny and self-contained: static Linux `musl` binaries (`4.52 MB` x86_64, `4.99 MB` aarch64 — `ldd` reports `not a dynamic executable`), `2.67 MB` on macOS arm64, `2.02 MB` on Windows x86_64, a ~5 MB `FROM scratch` Docker image, and SLSA build provenance attestations on every release.

## What it doesn't do (and what it costs)

Every tool makes tradeoffs, and it is better to put them on the page up front:

- **HTTP/1.1 only.** There is no HTTP/2 support yet. If you need HTTP/2 load testing today, use [oha](https://github.com/hatoo/oha).
- **No scripting runtime.** There is no Lua or JavaScript engine for stateful multi-step user journeys. If you need scripted scenarios, use `wrk` or `k6`.
- **No `--insecure` flag.** This one is deliberate. Pass `--cacert` for internal or self-signed certificates instead of teaching CI pipelines to ignore broken TLS.
- **Body assertions cost CPU.** Stopping the timer keeps latency numbers honest, but parsing JSON on every response still burns CPU — roughly a fifth of peak throughput against a tiny loopback body.
- **No Intel Mac binary.** Prebuilt binaries cover Linux x86_64/aarch64, macOS arm64, and Windows x86_64, matching `iyi`'s supported targets.

## Try it

Linux and macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/sdogruyol/iyl/master/scripts/install.sh | sh
iyl http://localhost:3000 -d 30s -c 64 --max-p99 250ms
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/sdogruyol/iyl/master/scripts/install.ps1 | iex
```

Docker (~5 MB image):

```sh
docker run --rm ghcr.io/sdogruyol/iyl http://host.docker.internal:3000 -d 30s --max-p99 250ms
```

GitHub Actions:

```yaml
- uses: sdogruyol/iyl@v1
  with:
    url: http://localhost:3000/health
    duration: 30s
    connections: 64
    max-p99: 250ms
```

- Source & releases (`v1.0.1`): [github.com/sdogruyol/iyl](https://github.com/sdogruyol/iyl)
- Deep dive on honest latency: [docs/honest-latency.md](https://github.com/sdogruyol/iyl/blob/master/docs/honest-latency.md)
- How it works: [docs/how-it-works.md](https://github.com/sdogruyol/iyl/blob/master/docs/how-it-works.md)
- The language underneath it: [iyi.dev](https://iyi.dev)

If you need a quick graph on your laptop, `wrk` is still great. If you want to fail a CI pipeline when p99 crosses 200 ms — and be sure that p99 is telling the truth — give `iyl` a try.
