# quarkus-otel-cdi-or-not

Behaviour monitor for one Quarkus property: OpenTelemetry `@WithSpan` on a plain Java class is only intercepted when the CDI producer wraps the instance with [`InterceptionProxy`](https://quarkus.io/guides/cdi-reference#intercepting-producer-methods-and-synthetic-beans).  A producer that returns `new T()` directly gets no `@WithSpan` span.

The tests assert the current behaviour, so a green CI means "unchanged" and a red CI means "something moved" (see [Reading CI](#reading-ci)).

## What is guarded

| Producer style | Service class | Endpoint | `@WithSpan` span expected? | Test |
|---|---|---|---|---|
| `InterceptionProxy<T>.create(new T())` | `GreetingService` | `GET /v1/hello` | Yes | `InterceptionProxySpanTest` |
| Plain `new T()` | `PlainGreetingService` | `GET /v1/plain-hello` | No | `PlainProducerSpanTest` |

Both service classes are identical plain Java classes (not CDI beans) with `@WithSpan` on `greet`.  The only difference is how each is produced as an `@ApplicationScoped` bean.

Upstream basis:

* The Quarkus CDI reference states that by default "interception is only supported for managed beans (also known as class-based beans)", and that producer methods need `InterceptionProxy` ([cdi-reference.adoc at 4.0.2](https://github.com/quarkusio/quarkus/blob/4.0.2/docs/src/main/asciidoc/cdi-reference.adoc?plain=1#L1260-L1262)).
* The Quarkus OpenTelemetry guide documents `@WithSpan` for methods "in any CDI aware bean" ([opentelemetry-tracing guide, CDI section](https://quarkus.io/guides/opentelemetry-tracing#cdi)).

## Current status on Quarkus 4

* Built against Quarkus 4.0.2 (`io.quarkus` Gradle plugin and `io.quarkus.platform:quarkus-bom`), Java 25.
* Both tests pass on 4.0.1 (CI on `main`, [run 46507652464](https://github.com/lloydmeta/quarkus-otel-cdi-or-not/actions/runs/46507652464), and a local run) and on 4.0.2 (local run, and CI on [PR #88, run 49204783180](https://github.com/lloydmeta/quarkus-otel-cdi-or-not/actions/runs/49204783180)).
* `InterceptionProxySpanTest` observed both `GET /v1/hello` and `GreetingService.greet` (child of the server span) in the local 4.0.1 and 4.0.2 runs.  The proxied path is therefore verified to produce the span.
* `PlainProducerSpanTest` passing does not, on its own, prove the span is absent.  See [Known limitation](#known-limitation).

Quarkus 4 changes that are relevant when reading results:

* Test dependency is `io.quarkus:quarkus-junit`.  `quarkus-junit5` is a relocation kept "for now but will be dropped in a future `4.x`" ([Migration guide 4.0, Dropped relocations](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0#dropped-relocations); rename introduced in [Migration guide 3.31](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-3.31)).
* The default sampler ratio dropped from 100% to 10% in Quarkus 4 ([Migration guide 4.0, Sampling](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0#sampling)).  In test and dev mode Quarkus still defaults `quarkus.otel.traces.sampler.arg` to `1.0d` ([`TracerProcessor` at 4.0.2](https://github.com/quarkusio/quarkus/blob/4.0.2/extensions/opentelemetry/deployment/src/main/java/io/quarkus/opentelemetry/deployment/tracing/TracerProcessor.java#L153-L161)), so these tests are not affected.  A production application on default config samples 10% of traces ([`TracesRuntimeConfig` at 4.0.2](https://github.com/quarkusio/quarkus/blob/4.0.2/extensions/opentelemetry/runtime/src/main/java/io/quarkus/opentelemetry/runtime/config/runtime/TracesRuntimeConfig.java#L64)), which is a separate reason for missing spans.

## Known limitation

Spans reach the in-memory exporter through the batch span processor, whose default export interval is 5s ([`BatchSpanProcessorConfig` at 4.0.2](https://github.com/quarkusio/quarkus/blob/4.0.2/extensions/opentelemetry/runtime/src/main/java/io/quarkus/opentelemetry/runtime/config/runtime/BatchSpanProcessorConfig.java#L17-L19)).

* `PlainProducerSpanTest` checks for absence after a 2s poll delay.  In the local 4.0.1 and 4.0.2 runs it saw no spans at all at that point, not even the `GET /v1/plain-hello` server span, and passed after about 2s.  The test therefore passes before any batch is exported.
* Verified locally on 4.0.2 that the test does not detect the change it guards against: with `PlainGreetingServiceProducer` temporarily changed to take an injected `InterceptionProxy<PlainGreetingService>` and return `proxy.create(new PlainGreetingService())` (so `PlainGreetingService.greet` is intercepted), `PlainProducerSpanTest` still passed in 2 of 2 runs, again after about 2s with no spans collected.  The plain path is effectively unguarded until the test waits past a batch export.
* `InterceptionProxySpanTest` waits up to 5s.  Locally the spans arrived after about 4.9s, so the margin is small.

## Reading CI

* Green: no observed change.  The proxied path still produces `GreetingService.greet`.  The plain path is not effectively checked (see above), so green does not confirm the plain path is still un-intercepted.
* Red on `InterceptionProxySpanTest`: either `InterceptionProxy` no longer makes `@WithSpan` fire on a produced plain class (a real regression), or the batch export took longer than 5s (timing).  Check the "Collected spans" output in the test report: no spans at all suggests timing, a `GET /v1/hello` span without a `GreetingService.greet` child suggests a real change.
* Red on `PlainProducerSpanTest`: a `PlainGreetingService.greet` span was exported within 2s, meaning plain produced instances are now intercepted.  That would be a behaviour change worth reading the Quarkus release notes for.
* Red at build or dependency resolution: usually a Quarkus or Gradle upgrade issue (for example a dropped relocation) rather than a change in the monitored behaviour.

## Running

```bash
./gradlew clean test
```

If port 8081 is in use, `QUARKUS_HTTP_TEST_PORT=0 QUARKUS_HTTP_TEST_SSL_PORT=0 ./gradlew clean test` picks random ports.

## Requirements

* Java 25
* Quarkus 4.0.x (verified on 4.0.1 and 4.0.2)
