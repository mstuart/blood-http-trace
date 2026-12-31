# Tracing guide

Use [a single request](start.md#measure-one-request) as the baseline for a retry or redirect. Read one monotonic clock at each event. Equal timestamps are valid, so two events can share a millisecond.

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

At every event, `active_ms() + wait_ms()` equals `elapsed_ms()`. These values stay fixed between events. Before you start a follow-up, its delay and counter are still absent from the totals.

## Bound the timeline

`Trace.new()` accepts 32 attempts by default. Choose a limit from 1 through 1,024 with `Trace.new(max_attempts)`. An active attempt already occupies a slot. When `remaining()` returns zero, finish that attempt with `.Done`. Requesting another attempt returns `Error.AttemptLimit` and leaves the current attempt open.

Timestamps may repeat. Moving backward returns `Error.TimeReversed`. Failed calls leave the trace unchanged, so you can correct the event and submit it again.

If a retry would exceed the budget, record the same response again with the default `.Done`. This closes the trace without issuing another request.

```blood
namespace examples

test "close the last attempt after a rejected retry" {
    let trace = httptrace.Trace.new(1)?
    trace.start(.Get, 20)?
    assert trace.remaining() == 0
    let result = try trace.response(503, 80, .Retry)
    assert result is .Err(.AttemptLimit)
    assert trace.attempts().is_empty()
    trace.response(503, 80)?
    assert trace.finished()
    assert trace.elapsed_ms() == 60
}
```

## Separate retry delay from request time

In this example, the first request times out after 80 ms. The caller waits 100 ms and tries again. The second request takes 20 ms. Half of the 200 ms total comes from the gap between requests.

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

A 303 leads the client to fetch another resource with GET. The 3 ms between receiving the redirect and sending the next request belongs to the second attempt as `wait_ms`. Your client decides which destinations and credentials to allow.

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

This test uses the official HTTP client stub and fixed timestamps. The client returns a buffered response, so the trace omits `first_byte`. The summary includes the status and excludes the path, authorization token, and body.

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

In an application, handle a failed `execute` call before propagating it. Record the [failure category](api.md#failure) and current timestamp so the attempt closes. If the client retries internally, place the trace around each actual attempt when you need individual timings. Otherwise, the trace can only measure the entire call.

## Measure an in-flight download

For a request starting at 100 ms, call `first_byte(105)` when the response starts, then `progress(118)` as another chunk arrives. The pending duration is now 18 ms while time to first byte remains 5 ms. If the body fails at 120 ms, the completed attempt reports 15 ms after the first byte. A buffered client can report progress without supplying a first-byte timestamp.

When comparing a trace to a retry budget, use `retry_wait_ms()` for observed retry gaps. Use `redirect_wait_ms()` for redirect gaps. Neither counts a planned follow-up until it starts.
