# Release History: opentelemetry-auto-instrumentation

## v1.0.0 / 2026-12-22

- feat!: replace Bundler patching with a TracePoint-driven installer (#39)

## Unreleased

- feat: install instrumentation lazily via a `TracePoint(:end)` as libraries load, replacing the `Bundler::Runtime#require` patch. Libraries loaded after startup are now instrumented and Bundler is no longer required. Removes the `OTEL_RUBY_REQUIRE_BUNDLER` environment variable.

## v0.1.1 / 2026-12-01

- chore: use sdk version as the instrumentation-ruby image version (#147)
- chore: protobuf musl support (#142)

## v0.1.0 / 2026-09-01

- Initial release.
