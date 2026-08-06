# resilience — Copilot instructions

Training/workshop codebase demonstrating Resilience4j patterns (Retry, Circuit Breaker,
Bulkhead, Rate Limiter, Timeout, Idempotency) on Spring Boot 3 / Java 21. It is meant to be run
and clicked through in a browser during a live session, not a production service.

## Build & test

No Maven wrapper — use the system `mvn` (Java 21).

```
mvn test                                          # full test suite
mvn test -Dtest=RetryDemoTest                     # one test class
mvn test -Dtest=RetryDemoTest#oneFailure           # one test method
mvn spring-boot:run                               # run the app, browse http://localhost:8080 (links in index.html)
```

Tests need network access the first time (offline mode fails resolving surefire plugin artifacts
not yet in the local repo).

**The build/tests may currently fail on purpose.** This repo is filled in live during workshops:
files under `src/main/java` contain `// TODO` markers for attendees to complete, and some classes
are intentionally left in a broken intermediate state (e.g. `BulkheadDemo` currently declares two
`@GetMapping("bulkhead")` handlers — `bulkheadAOP`/`bulkheadDIY` — which collide until one is
commented out). Don't "fix" a TODO or a broken/duplicate mapping unless the user asks you to
implement that specific exercise.

## Architecture

Each `*Demo` class under `src/main/java/victor/training/resilience/` is a self-contained
`@RestController` showing one resilience pattern, always with two parallel implementations of the
same endpoint:
- **AOP style**: an annotation from `io.github.resilience4j.*.annotation` (`@Retry`,
  `@CircuitBreaker`, `@Bulkhead`, `@RateLimiter`) on a `-aop`/plain endpoint (e.g. `GET /retry`).
- **FP style**: the same logic wrapped manually via the matching `*Registry` bean
  (`RetryRegistry`, `CircuitBreakerRegistry`, ...) calling `.executeSupplier(...)` on a `-fp`
  endpoint (e.g. `GET /retry-fp`).

Demo controllers simulate calling a downstream service by making an HTTP call *back into the same
app*: `RestClient`/`RestTemplate` calls `${target.url.base}/xxx-api`, and the `xxx-api` endpoint
(further down in the same class, under the `for further experiments w/o @Test` divider) is the
fake "remote" that randomly fails/sleeps to trigger the resilience behavior. `target.url.base`
defaults to `http://localhost:8080` in `application.yml` but is overridden per-test.

The `reactive/` subpackage is entirely commented-out reference code showing the WebFlux/Reactor
equivalents (`RetryOperator`, `CircuitBreakerOperator`, `BulkheadOperator`, ...). It only compiles
if the commented-out `spring-boot-starter-webflux` and `resilience4j-reactor` dependencies in
`pom.xml` are uncommented.

Resilience4j instances are configured by name in `src/main/resources/application.yml`
(`retry1`, `rate1`, `rate-tenant-42`, `bulkhead1`, `circuit1`, ...) and referenced by that same
name from both the annotations and the registry lookups — check this file to know timing/
threshold values a test should expect.

## Testing conventions

- Tests are `@SpringBootTest` and call methods directly on the autowired `*Demo` bean (not through
  MockMvc or a real HTTP client) — assertions run against the FP method so the resilience wrapper
  is exercised without going through Spring MVC dispatch.
- The downstream call is stubbed with WireMock: annotate the test `@EnableWireMock`
  (`org.wiremock.spring`) and add
  `@TestPropertySource(properties = "target.url.base=http://localhost:${wiremock.server.port}")`
  to redirect the app's self-call to the WireMock server.
- To script a sequence of different responses across retries (e.g. fail, fail, succeed), use the
  WireMock Scenario API — see `RetryDemoTest.wireMockSequence(...)` for the helper used across
  these tests.
- Concurrency-sensitive tests (bulkhead, rate limiter) fire overlapping calls with
  `CompletableFuture.supplyAsync(...)` plus short `Thread.sleep` staggers, then assert on which
  futures succeed vs. throw.

## Conventions

- Lombok is used everywhere; `lombok.config` sets `chain=true` accessors and makes
  `@Value("${prop}") private final String x;` work together with `@RequiredArgsConstructor`
  (`copyableAnnotations += @Value`).
- Prefer `@Slf4j` + `@RequiredArgsConstructor` on controllers, matching existing classes.
