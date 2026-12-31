# API reference

Use the `httptrace` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. Each method reads or updates the trace you supply. No clock or HTTP client is required.

## Limits

Each trace allows 1–1,024 attempts and defaults to 32. Timestamps are monotonic milliseconds. Record at most one first byte per attempt. A redirect continuation requires status 301, 302, 303, 307 or 308.

## Event order

1. Call `start` to open an attempt. This immediately uses one slot.
2. Optionally call `first_byte`. Only report an observation the transport exposes.
3. Call `response` or `failure`. Use `.Done` to finish, `.Retry` to plan a retry, or `.Redirect` for a redirect you intend to follow.
4. For a continuation, call `start` again. The next start adds the gap to `wait_ms()` and increments the corresponding counter.

All timestamps are unsigned milliseconds from one monotonic clock. They can repeat. The first start defines the zero point for elapsed time. An empty trace reports zero for all durations.

## Functions and methods

### Attempt.after_first_byte_ms

Return elapsed milliseconds from first byte through response or failure, including processing. Missing or inconsistent first-byte times yield `.None`.

```text
pub fn Attempt.after_first_byte_ms(a: Attempt) -> Option<u64>
```

### Trace.outcome

Read the terminal response or failure. While more work is planned this returns `.None`.

```text
pub fn Trace.outcome(t: Trace) -> Option<Outcome>
```

### Trace.pending_ms

Return the duration of the current attempt through the latest observation. Zero means just started. Outside an active attempt the result is `.None`.

```text
pub fn Trace.pending_ms(t: Trace) -> Option<u64>
```

### Trace.phase

Return `.Ready`, `.Active`, `.Waiting(.Retry)`, `.Waiting(.Redirect)` or `.Finished` without parsing a rendered trace.

```text
pub fn Trace.phase(t: Trace) -> Phase
```

### Trace.progress

Advance the active clock without marking a first byte or finishing the attempt. Timestamps must be nondecreasing, including subsequent first-byte and completion events.

```text
pub fn Trace.progress(mut t: Trace, at_ms: u64) fails { Error }
```

### Trace.redirect_wait_ms

Sum gaps preceding redirects that have started. Added to retry wait, this equals total wait.

```text
pub fn Trace.redirect_wait_ms(t: Trace) -> u64
```

### Trace.retry_wait_ms

Sum gaps preceding retries that have started.

```text
pub fn Trace.retry_wait_ms(t: Trace) -> u64
```

### Trace.started

Count completed exchanges plus any active attempt. Planned retries do not count.

```text
pub fn Trace.started(t: Trace) -> u64
```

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
pub fn Trace.attempts(t: Trace) -> [Attempt] from { t }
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

Produce a summary and one line per started attempt. The heading starts with `ready`, `active`, `waiting`, or `finished`. Active attempts appear as `pending` and show time through the latest event. The text uses relative times and fixed labels. It omits `ttfb` when no first byte was recorded.

```text
pub fn Trace.render(t: Trace) -> str
```

### Trace.response

Record a completed response with its final HTTP status. Use 101 or 200 through 599. To continue, supply `.Retry` or `.Redirect` and start the next attempt separately.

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

### Phase

```text
pub enum Phase { Ready, Active, Waiting(Next), Finished }
```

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

| Error                | How to proceed                                                                            |
| -------------------- | ----------------------------------------------------------------------------------------- |
| `InvalidLimit`       | Choose 1 through 1,024 attempts.                                                          |
| `AttemptLimit`       | Close the active attempt with `.Done`.                                                    |
| `AlreadyActive`      | Complete the open attempt before starting another.                                        |
| `NotActive`          | Call `start` before reporting a first byte or an outcome.                                 |
| `Finished`           | Create a new trace for a new operation.                                                   |
| `TimeReversed`       | Use a timestamp at least as large as the previous event.                                  |
| `DuplicateFirstByte` | Keep the original observation and report the outcome.                                     |
| `InvalidStatus`      | Record the final status, allowing 101 for a protocol switch.                              |
| `InvalidRedirect`    | Reserve `.Redirect` for supported redirect responses. A failure can only finish or retry. |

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
