# Testing

[← Project overview](../README.md) · [Local setup](local-development.md) · [Next steps](project-status.md)

This page records the tests present in the repository and commands for running them. The counts below come from source inspection; no test run, clean build, or full-stack startup is asserted by this documentation update.

## Current automated coverage

| Scope | Tests currently present | Dependencies |
| --- | --- | --- |
| `notification-service`: `NotificationSenderTest` | 4 JUnit tests using Mockito | JDK 21; no running application, SMTP server, or Docker container needed |
| `notification-service`: `NotificationTaskRepositoryTest` | 9 MongoDB repository tests | JDK 21 and a working Docker engine; Testcontainers starts `mongo:7` |
| `api-gateway`, `booking-service`, `event-service`, `ticket-service`, `statistic-service` | No test source files currently present | Their Gradle test tasks still exist |
| `payment-service` | No `*_test.go` files currently present | Go toolchain and module dependencies |

There are 13 Java test methods across two classes. Passing these tests would establish only the behavior covered by the notification tests. It would not establish booking/payment consistency, ticket issuance, authentication, search indexing, Kafka recovery, or full-flow correctness. No automated end-to-end or load-test suite is checked in.

The sender tests cover an empty queue, successful delivery, delivery failure, and bundling multiple tickets into one email. The repository tests cover claiming pending work, active and expired locks, current and stale lock tokens, successful completion, failed work becoming due for retry, and excluding already sent work.

## Toolchain and Docker prerequisites

Use JDK 21 to match the Java container builds. The root build uses Spring Boot `3.5.0`, Spring Boot's test starter, and JUnit Platform. The Gradle wrapper is `8.14`; its distribution URL points to the tracked `gradle/wrapper/gradle-8.14-bin.zip`. Java test tasks use JUnit Platform; there is no separate `integrationTest` task configured.

`notification-service/build.gradle.kts` explicitly sets `testcontainers.version` to `1.21.4` and includes the JUnit Jupiter and MongoDB modules plus Spring Boot's Testcontainers support. The repository test uses `@DataMongoTest`, `@Testcontainers`, a `MongoDBContainer("mongo:7")`, and `@ServiceConnection`. It creates a dedicated test container instead of using the Compose MongoDB instance. The full Compose stack and its `.env` credentials are not required for these tests.

Before running the repository tests, make Docker available to the same user and shell as Gradle. On Windows, use Docker Desktop with Linux containers. The first execution may need network access to obtain the MongoDB image and other Testcontainers images, as well as Gradle dependencies.

Run from the repository root:

```powershell
java -version
./gradlew.bat --version
docker version
```

The `docker version` output should include a reachable server. If Testcontainers reports that it cannot find a valid Docker environment, resolve the daemon/context/access problem before rerunning the integration tests. Starting the Compose MongoDB container alone does not resolve Testcontainers connectivity.

## Java commands

Run all configured Java test tasks:

```powershell
./gradlew.bat test
```

Run the current notification suite:

```powershell
./gradlew.bat :notification-service:test
```

Run only the Mockito tests, without starting the MongoDB integration test:

```powershell
./gradlew.bat :notification-service:test --tests "dev.project.service.NotificationSenderTest"
```

Run only the repository tests; this requires Docker:

```powershell
./gradlew.bat :notification-service:test --tests "dev.project.repository.mongodb.NotificationTaskRepositoryTest"
```

On Linux/macOS, use `./gradlew` in place of `./gradlew.bat`. If the script is not executable, run it with `sh ./gradlew` or restore its executable permission.

Gradle may report tasks as `UP-TO-DATE` or `NO-SOURCE`. `NO-SOURCE` is expected for a module with no test files; it is not test coverage. To force a new execution when investigating a changed Docker environment or reproducing a failure:

```powershell
./gradlew.bat :notification-service:test --rerun-tasks --stacktrace
```

After an executed notification run, inspect:

- HTML report: `notification-service/build/reports/tests/test/index.html`.
- JUnit XML results: `notification-service/build/test-results/test/`.

Check report timestamps and the task output before treating an existing report as a result of the latest command. Build directories may contain artifacts from earlier local runs.

To build one Java application without asserting that tests ran:

```powershell
./gradlew.bat :notification-service:bootJar -x test
```

All Java Dockerfiles similarly use `bootJar -x test`. `docker compose up --build` does not run the Java suite.

## Go checks

`payment-service/go.mod` declares Go `1.25.7`, and the Dockerfile uses `golang:1.25.7-bookworm` for its build stage. Use that declared toolchain as the starting point. Dependency resolution may require network access; a dependency/toolchain error must be resolved before a command can count as a successful check.

In PowerShell, from the repository root:

```powershell
Push-Location payment-service
go version
go test ./...
go vet ./...
Pop-Location
```

In a POSIX shell, the equivalent is:

```sh
(cd payment-service && go version && go test ./... && go vet ./...)
```

There are currently no Go test files. `go test ./...` can still check package compilation and report `[no test files]`, but does not exercise payment behavior. `go vet ./...` is a separate static check. Neither command starts the payment server or proves that its migrations, database transactions, gRPC, or Kafka integrations work.

The payment image build runs `go build ./cmd/server` with Linux/static-build flags; it does not run a Go test suite.

## Manual local validation

Use [local development](local-development.md) to configure and start the stack, initialize Kafka topics, and create the Keycloak realm and role-bearing access tokens. Use [the booking flow](booking-flow.md) for the business request sequence and [architecture](architecture.md) for service ownership.

For a manual check, record the exact scenario, request and response status, relevant entity IDs, and observed asynchronous state changes. Keep bearer tokens, booking access tokens, and credentials out of shared reports. Useful checks include:

| Scenario | What to observe |
| --- | --- |
| Event administration and public reads | Authorized staff can manage events; public reads return the expected data; search reflects asynchronous indexing |
| Booking and mock payment success | Booking/payment states progress, tickets appear, and the expected notification arrives in [Mailpit](http://localhost:8025) |
| Failed payment, cancellation, and expiry | Each path reaches its expected state and releases or preserves seats according to the implemented flow |
| Repeated requests and event delivery | Idempotency and duplicate handling do not produce extra business effects |
| Ticket scanning | Staff roles and ticket state enforce the scan rules |
| Notification retries | Failed sends become eligible for retry; lock ownership prevents stale workers from completing another claim |

These are validation targets, not recorded passing results or an implemented automated suite. Kafka consumers, outbox relays, and notification processing run asynchronously; one successful HTTP response is not proof that every downstream step completed. Poll the relevant read endpoints and inspect logs rather than assuming a fixed sleep establishes completion.

For diagnostics without changing application state:

```powershell
docker compose ps -a
docker compose logs --tail=200 booking-api payment-api ticket-api notification-api
docker compose exec kafka kafka-topics --bootstrap-server kafka:29092 --list
```

Host port `9092` is Kafka, not the gateway's management endpoint. The gateway exposes management internally at `api-gateway:9092`; its public API is `localhost:8080`. Health and metrics checks help establish availability but do not replace a business-flow check.
