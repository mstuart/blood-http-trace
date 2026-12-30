# blood-http-trace

[![Blood checks](https://github.com/mstuart/blood-http-trace/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-http-trace/actions/workflows/check.yml)

Measure how long an HTTP operation spends in requests and between attempts. Supply monotonic timestamps in milliseconds from your Blood application.

[Install](#install-in-an-application) · [Get started](docs/pages/start.md) · [Timing guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

## Measure one request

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

The first byte arrived after 12 ms. The response took 30 ms. The offsets in `trace.render()` start at zero.

```text
finished attempts=1 retries=0 redirects=0 elapsed=30ms active=30ms wait=0ms
#1 +0ms GET duration=30ms wait=0ms ttfb=12ms status=200
```

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The library has no package dependencies and requires no capabilities.

Run these commands from the directory containing your application's `package.blood`. The first fetch needs network access.

```sh
blood pkg add https://github.com/mstuart/blood-http-trace.git --name=httptrace --rev=cc11dfadc16dea9669bf9469cdf3cad02c3fea85
blood check --frozen
```

Commit `package.blood` and `package.lock` together. To run the example, save [`timeline_tests.blood`](examples/timeline_tests.blood) in your application's source directory, match the namespace to your package name, and run `blood test --engine native --frozen`.

## Record retries and redirects

Use one trace per operation. Call `start` before each attempt and record the outcome your client observed.

| Outcome | How to record it |
| --- | --- |
| A complete HTTP response, including 404 or 503 | Call `response(status, at_ms)`. |
| A transport failure | Call `failure(kind, at_ms)` with a category such as `.Timeout`. |
| [A retry](examples/retry_tests.blood) | Pass `.Retry` as the last argument to `response` or `failure`, then call `start` again. |
| [A redirect you follow](examples/redirect_tests.blood) | Pass `.Redirect` to `response` for 301, 302, 303, 307, or 308. Record the actual next method. |

`wait_ms()` sums gaps between attempts. `active_ms()` counts time inside them. Both use the latest event you supplied. If your client buffers the response, [omit the first-byte event](examples/client_tests.blood) unless you can observe it.

## Bound the timeline

`Trace.new()` allows 32 attempts. Choose a limit from 1 through 1,024. When `remaining()` reaches zero, finish the active attempt with `.Done`. [A rejected retry](examples/budget_tests.blood) leaves that attempt open. [Other errors](docs/pages/api.md#error) also leave the trace unchanged.

Your client controls retries, redirects, and timeouts. The trace can only measure attempts you report. It records methods, times, statuses, and failure categories. URLs, headers, bodies, and exception messages stay outside the trace.

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify the package

Run the tests from the root of this repository.

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the first test without capabilities, then fetches Blood's official `http` package for the integration example. Allow Git access to the official repository. The tests use local fixtures.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP's `zip` command. If Chromium is already installed, set `CHROMIUM_PATH` to its executable and skip the browser installation.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

`npm run check` runs Ultracite. `npm test` builds the site and runs the browser tests. By default, `npm start` serves `http://127.0.0.1:4187`.

## License

[MIT](LICENSE)
