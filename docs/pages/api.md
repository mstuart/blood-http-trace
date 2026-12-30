# API reference

Use the `httptrace` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

Each trace allows 1–1,024 attempts and defaults to 32. Timestamps are monotonic milliseconds. Record at most one first byte per attempt. A redirect continuation requires status 301, 302, 303, 307 or 308.

## Functions and methods

### Attempt.duration_ms

Time from starting the attempt through response or failure.

```text
pub fn Attempt.duration_ms(a: Attempt) -> u64
```

### Attempt.ttfb_ms

Time to the first response byte, if observed during this attempt.

```text
pub fn Attempt.ttfb_ms(a: Attempt) -> Option<u64>
```

### Trace.active_ms

Time spent in attempts through the most recent accepted event.

```text
pub fn Trace.active_ms(t: Trace) -> u64
```

### Trace.attempts

Borrow all completed attempts in chronological order.

```text
pub fn Trace.attempts(t: Trace) -> [Attempt] from
```

### Trace.elapsed_ms

Elapsed time through the most recent accepted event. Never reads a clock.

```text
pub fn Trace.elapsed_ms(t: Trace) -> u64
```

### Trace.failure

Record a failure. Retry is valid when another attempt fits the budget.

```text
pub fn Trace.failure(mut t: Trace, kind: Failure, at_ms: u64, next: Next = .Done) fails { Error }
```

### Trace.finished

True after a terminal response or failure.

```text
pub fn Trace.finished(t: Trace) -> bool
```

### Trace.first_byte

Optionally mark when the first response byte arrived. A buffered client without this signal can omit the event.

```text
pub fn Trace.first_byte(mut t: Trace, at_ms: u64) fails { Error }
```

### Trace.new

Allocate a trace with room for 1 through MAX_ATTEMPTS exchanges.

```text
pub fn Trace.new(max_attempts: u64 = 32) -> Trace fails { Error }
```

### Trace.redirects

Number of redirect follow-ups that have started.

```text
pub fn Trace.redirects(t: Trace) -> u64
```

### Trace.remaining

Count unused slots. An active attempt already occupies one.

```text
pub fn Trace.remaining(t: Trace) -> u64
```

### Trace.render

Produce a summary and one line per started attempt. Only relative milliseconds, counts, HTTP status codes, and fixed labels appear.

```text
pub fn Trace.render(t: Trace) -> str
```

### Trace.response

Record a completed response with its final HTTP status. To continue, supply Retry or Redirect and start the next attempt separately.

```text
pub fn Trace.response(mut t: Trace, status: u16, at_ms: u64, next: Next = .Done) fails { Error }
```

### Trace.retries

Number of retries that have started.

```text
pub fn Trace.retries(t: Trace) -> u64
```

### Trace.start

Begin the first attempt, a retry, or a redirect follow-up.

```text
pub fn Trace.start(mut t: Trace, method: Method, at_ms: u64) fails { Error }
```

### Trace.wait_ms

Sum of gaps from one completion to the next start.

```text
pub fn Trace.wait_ms(t: Trace) -> u64
```

## Types and errors

### Attempt

One completed exchange. Timestamps are monotonic milliseconds in the caller's clock domain. wait_ms is the gap immediately before this attempt.

```text
pub struct Attempt {
    pub method: Method
    pub start_ms: u64
    pub first_byte_ms: Option<u64>
    pub end_ms: u64
    pub outcome: Outcome
    pub next: Next
    pub wait_ms: u64
}
```

### Error

All errors leave the previous trace state intact.

```text
pub enum Error {
    InvalidLimit
    AttemptLimit
    AlreadyActive
    NotActive
    Finished
    TimeReversed
    DuplicateFirstByte
    InvalidStatus
    InvalidRedirect
}
```

### Failure

Classify errors at the call site. No exception messages are retained.

```text
pub enum Failure { Timeout, Cancelled, Dns, Connect, Tls, Transport, Body, Other }
```

### Method

Use Other for an extension method. The trace never receives a raw token.

```text
pub enum Method { Get, Head, Post, Put, Patch, Delete, Options, Connect, Trace, Other }
```

### Next

The caller decides what happens after an attempt.

```text
pub enum Next { Done, Retry, Redirect }
```

### Outcome

HTTP errors such as 404 and 503 are responses. A failure records a transport or processing error in place of a completed HTTP response.

```text
pub enum Outcome { Response(u16), Failure(Failure) }
```

### Trace

A sequence of nonoverlapping attempts for one logical HTTP operation. Only caller-provided timing, enums, and numeric status codes enter the trace.

```text
pub struct Trace  // opaque
```

## Constants

### MAX_ATTEMPTS

Hard ceiling on completed and in-progress attempts in one trace.

```text
pub const MAX_ATTEMPTS: u64 = 1024
```
