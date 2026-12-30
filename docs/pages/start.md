# Get started

Measure how long an HTTP operation spends in requests and between attempts. Supply monotonic timestamps in milliseconds from your Blood application. This example runs as a native test without a live server.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The library has no package dependencies and requires no capabilities.

If you already have a Blood application, open its root directory and skip the setup block. To try the example in a new directory, create a package named `examples`.

```sh
mkdir examples
cd examples
git init
printf '%s\n' 'Package { name: "examples", toolchain: "0.0.27", caps: [] }' > package.blood
```

Add the public Git dependency at a fixed revision. Allow network access for the first fetch.

```sh
blood pkg add https://github.com/mstuart/blood-http-trace.git --name=httptrace --rev=cc11dfadc16dea9669bf9469cdf3cad02c3fea85
```

Check that `package.blood` lists `httptrace` and that `package.lock` records the revision. Commit both files together in a shared application.

## Measure one request

Save this test as `timeline_tests.blood` next to the new manifest. For an existing application, use its source directory and change `namespace examples` to match the package name.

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

Check the package and run the test from the application root.

```sh
blood check --frozen
blood test --engine native --frozen
```

The new package should report one passing test. The first byte arrived after 12 ms. The response took 30 ms. The offsets in `trace.render()` start at zero.

```text
finished attempts=1 retries=0 redirects=0 elapsed=30ms active=30ms wait=0ms
#1 +0ms GET duration=30ms wait=0ms ttfb=12ms status=200
```

Use the same monotonic clock for the whole operation. The test supplies fixed readings. If your client reports only a complete buffered response, omit `first_byte`. Then `ttfb_ms()` returns `.None`. The records in `attempts()` keep the original readings.

See the [guide](guide.md) for integration examples and the [API reference](api.md) for limits and failures.

## Run all examples

You can run the [example project](https://github.com/mstuart/blood-http-trace/tree/main/examples) with its own `package.blood`. Extract the example ZIP into an empty directory and run these commands there. Git needs access to GitHub for the first install.

<!-- examples -->

```sh
git init -q
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

## Verify your checkout

To test the library itself, use the [public repository](https://github.com/mstuart/blood-http-trace) or extract the source archive below.

<!-- download -->

Run these commands from the library root.

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the first test without capabilities, then fetches Blood's official `http` package for the integration example. Allow Git access to the official repository. The tests use local fixtures.
