# Tracing guide

Measure response times, retry gaps, redirects and failures without recording payloads.

Run `bash scripts/check-examples.sh` in the library root to try each example in a separate consumer package. Start with the [installation instructions](start.md).

## Record retries and redirects

Use one trace for each logical operation. Call `start` immediately before each exchange. Record HTTP status codes with `response`, including error responses such as 503. For transport failures, pass a category such as `.Timeout` to `failure`.

The last argument to `response` and `failure` defaults to `.Done`. Pass `.Retry` if the caller will make another attempt. For a 301, 302, 303, 307, or 308 response, pass `.Redirect` if your application will follow the redirect. Record the actual method at the next start.

Your client controls retry policy, delays, and redirect destinations. The trace only records events you report. Use one trace per concurrent operation, and instrument individual attempts if your client handles follow-ups internally.

| Measurement                   | What it includes                                                            |
| ----------------------------- | --------------------------------------------------------------------------- |
| `elapsed_ms()`                | First start through the most recent accepted event                          |
| `active_ms()`                 | Time spent in attempts, including the observed portion of an active attempt |
| `wait_ms()`                   | Gaps between completions and subsequent starts                              |
| `retries()` and `redirects()` | Follow-up attempts that have started                                        |
| `attempts()`                  | Completed attempts in chronological order                                   |

Compare the retry delay, redirect, and HTTP client examples.

## Bound the timeline

`Trace.new()` accepts 32 attempts by default. Choose a limit from 1 through 1,024 with `Trace.new(max_attempts)`. An active attempt already occupies a slot. When `remaining()` returns zero, finish that attempt with `.Done`. Requesting another attempt returns `Error.AttemptLimit` and leaves the current attempt open.

Timestamps may repeat. Moving backward returns `Error.TimeReversed`. Failed calls leave the trace unchanged, so you can correct the event and submit it again.

## Separate retry delay from request time

Record the failed attempt first. The time until the next start counts as waiting, separate from request work.

```blood
namespace examples

test "separate retry delay from request time" {
    let trace = httptrace.Trace.new(2)?
    trace.start(.Get, 0)?
    trace.failure(.Timeout, 80, .Retry)?
    trace.start(.Get, 180)?
    trace.response(200, 200)?

    assert trace.retries() == 1
    assert trace.wait_ms() == 100
    assert trace.active_ms() == 100
    assert trace.elapsed_ms() == 200
}
```

## Record a redirect from POST to GET

Record each redirect explicitly. Your client still controls origin checks, credentials and the destination.

```blood
namespace examples

test "record a redirect from POST to GET" {
    let trace = httptrace.Trace.new()?
    trace.start(.Post, 50)?
    trace.response(303, 65, .Redirect)?
    trace.start(.Get, 68)?
    trace.response(200, 105)?

    assert trace.redirects() == 1
    assert trace.attempts()[1].method == .Get
    assert trace.attempts()[1].wait_ms == 3
    assert trace.attempts()[1].duration_ms() == 37
}
```

## Trace a buffered HTTP call without recording its contents

Use a stub to exercise the same measurement boundary as a real request. Pass the clock readings from your application.

```blood
namespace examples

test "trace a buffered HTTP call without recording its contents" {
    provide { http.Client.Stub(http.ClientStubConfig.empty()) } {
        http.ClientStubCtrl.on(.Get, .Target { target: "/orders" }, 200u16, "private data")
        let request = http.ClientRequest.get("https://api.test/orders")
            .with_header("Authorization", "Bearer test-token")?
        let trace = httptrace.Trace.new()?
        trace.start(.Get, 100)?
        let response = http.Client.execute(request)?
        trace.response(response.status, 132)?

        let summary = trace.render()
        assert summary.contains("status=200")
        assert !summary.contains("orders")
        assert !summary.contains("test-token")
        assert !summary.contains("private data")
    }
}
```

See the [API reference](api.md) for the complete list of declarations.
