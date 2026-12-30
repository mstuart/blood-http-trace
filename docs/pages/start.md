# Get started

Record HTTP attempts, redirects and retries with bounded timelines and explicit timing in Blood.

<!-- download -->

## Verify your checkout

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a supported C compiler. Extract the source archive and run these commands in the library directory.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The script uses a temporary application and a fresh package cache. Allow Git access to fetch any dependencies. The examples use local fixtures.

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

Read the [guide](guide.md) for more examples and the [API reference](api.md) for signatures.
