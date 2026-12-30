# blood-http-trace

Measure how much time an HTTP operation spends making requests and waiting between attempts. Record a response or failure for each attempt, then inspect the timeline or render a summary for your logs.

The `httptrace` package takes monotonic timestamps in milliseconds from your application. It accepts only numeric status codes, timestamps, and fixed labels. URLs, headers, bodies, and raw error messages stay out of the trace.

[Get started](docs/pages/start.md) · [Tracing guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](examples/)

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The library has no package dependencies and requests no capabilities.

Start with a Git checkout of `blood-http-trace`. If you downloaded a source archive, extract it to a new directory and create a local revision there first.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-http-trace 0.1.0"
```

From your application's root, replace the example path with the absolute path to your checkout. Use a path without spaces.

```sh
lib=/absolute/path/to/blood-http-trace
blood pkg add "file://$lib" --name=httptrace --rev="$(git -C "$lib" rev-parse HEAD)"
blood check --frozen
```

For a shared project, use a Git URL accessible to every developer and CI runner. The remote must contain the pinned commit. Commit `package.blood` and `package.lock` together.

## Measure one request

Save this test as `timeline_tests.blood` in your application's source directory. Change the namespace to match your package name.

```blood
namespace examples

test "measure a completed request" {
    let trace = httptrace.Trace.new()?
    trace.start(.Get, 1000)?
    trace.first_byte(1012)?
    trace.response(200, 1030)?

    assert trace.finished()
    assert trace.elapsed_ms() == 30
    assert trace.attempts()[0].ttfb_ms() == .Some(12)
    assert trace.render().contains("status=200")
}
```

Run `blood test --engine native --frozen`. The test uses fixed timestamps. In your application, read the same monotonic clock at each event. If your HTTP client only reports a buffered response, skip `first_byte()`.

The call to `trace.render()` returns these two lines.

```text
finished attempts=1 retries=0 redirects=0 elapsed=30ms active=30ms wait=0ms
#1 +0ms GET duration=30ms wait=0ms ttfb=12ms status=200
```

The first byte arrived after 12 ms. The complete response took 30 ms. The rendered offsets start at zero. The structured records in `trace.attempts()` retain the timestamps you supplied.

## Record retries and redirects

Use one trace for each logical operation. Call `start` immediately before each exchange. Record HTTP status codes with `response`, including error responses such as 503. For transport failures, pass a category such as `.Timeout` to `failure`.

The last argument to `response` and `failure` defaults to `.Done`. Pass `.Retry` if the caller will make another attempt. For a 301, 302, 303, 307, or 308 response, pass `.Redirect` if your application will follow the redirect. Record the actual method at the next start.

Your client controls retry policy, delays, and redirect destinations. The trace only records events you report. Use one trace per concurrent operation, and instrument individual attempts if your client handles follow-ups internally.

| Measurement | What it includes |
| --- | --- |
| `elapsed_ms()` | First start through the most recent accepted event |
| `active_ms()` | Time spent in attempts, including the observed portion of an active attempt |
| `wait_ms()` | Gaps between completions and subsequent starts |
| `retries()` and `redirects()` | Follow-up attempts that have started |
| `attempts()` | Completed attempts in chronological order |

Compare the [retry delay](examples/retry_tests.blood), [redirect](examples/redirect_tests.blood), and [HTTP client](examples/client_tests.blood) examples.

## Bound the timeline

`Trace.new()` accepts 32 attempts by default. Choose a limit from 1 through 1,024 with `Trace.new(max_attempts)`. An active attempt already occupies a slot. When `remaining()` returns zero, finish that attempt with `.Done`. Requesting another attempt returns `Error.AttemptLimit` and leaves the current attempt open.

Timestamps may repeat. Moving backward returns `Error.TimeReversed`. Failed calls leave the trace unchanged, so you can correct the event and submit it again.

## Verify the package

From the library root, run the tests and the consumer examples.

```sh
blood check --frozen --offline
blood lint --frozen
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script tests the timeline in an isolated application, then adds Blood's official `http` package for the client stub. The first fetch needs access to the package repository. The stub handles the example request in memory.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP's `zip` command. From the library root, run the following commands and open [the local site](http://127.0.0.1:4187).

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

[MIT license](LICENSE)
