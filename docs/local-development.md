# Local development

[← Project overview](../README.md) · [Booking lifecycle](booking-flow.md) · [Tests](testing.md)

This guide describes the checked-in configuration for running TicketHub locally with Docker Compose v2. It is based on source inspection, not a verified fresh-machine startup. The stack needs local credentials and manual Keycloak setup before all flows are usable.

Use this stack on a development machine. Keycloak runs in development mode, Elasticsearch security is disabled, mock payments are enabled, and several published ports bind to all host interfaces. It is not a production deployment configuration.

## Prerequisites

- Docker Engine with Compose v2 and Linux containers; on Windows, use Docker Desktop's Linux container engine.
- Network access for container images, Maven/Gradle dependencies, and Go modules on the first build.
- Available host ports listed below. The full stack includes multiple JVMs, databases, Kafka, Elasticsearch, and observability services; check Docker's available memory and disk if containers fail or are killed.
- For Java commands outside Docker: JDK 21, with `JAVA_HOME` or `PATH` pointing to it. All Java Dockerfiles build and run with Eclipse Temurin 21. The Gradle build does not declare a Java toolchain.
- For Go commands outside Docker: the Go version declared in `payment-service/go.mod` is `1.25.7`, matching its builder image. See [testing](testing.md) for separate Go checks.

The repository supplies Gradle 8.14 through its wrapper and the tracked `gradle/wrapper/gradle-8.14-bin.zip`; a separate Gradle installation is unnecessary. Spring Boot is declared as `3.5.0`, and the gateway, booking, and ticket modules import Spring Cloud `2025.0.0`.

Run the commands below from the repository root. Compose commands work in PowerShell and POSIX shells. Java commands use PowerShell's `./gradlew.bat` spelling; on Linux/macOS use `./gradlew` instead.

```powershell
docker version
docker compose version
```

## Configure local credentials

Create a root `.env` file if one does not already exist. Preserve an existing file and edit only the necessary values. The checked-in `.env-example` is currently empty, so copying it alone does not configure the stack.

These are all four variables interpolated from the environment by `docker-compose.yml`:

```dotenv
DB_USERNAME=<local-postgres-user>
DB_PASSWORD=<local-postgres-password>
KEYCLOAK_ADMIN_USERNAME=<local-keycloak-admin-user>
KEYCLOAK_ADMIN_PASSWORD=<local-keycloak-admin-password>
```

Replace every placeholder with a non-empty local value. `.env` is ignored by Git; keep credentials out of documentation and commits. Compose also accepts these values from the invoking shell. The database credentials are shared by the services and Keycloak. They are interpolated into the payment service's PostgreSQL URL as well, so URL-reserved characters in credentials require care; the current Compose file does not encode them.

Compose sets the application endpoints and topic names itself. Putting an extra variable into `.env` only affects settings that the Compose file actually references; it does not automatically inject that variable into every service.

Validate the Compose model without printing its resolved credentials:

```powershell
docker compose config --quiet
```

Resolve missing-variable warnings before continuing. This validates configuration syntax; it does not test database credentials, service readiness, or application behavior.

## Start infrastructure, then applications

Start the dependencies first:

```powershell
docker compose up -d db redis mongodb kafka elasticsearch mailpit keycloak
docker compose ps
docker compose logs --tail=100 db kafka elasticsearch keycloak
```

The database, Kafka, and Elasticsearch have Compose health checks. Keycloak, Redis, MongoDB, and Mailpit do not have application-readiness checks in this file. Wait for them to finish starting before exercising dependent flows.

Initialize Kafka topics explicitly:

```powershell
docker compose run --rm kafka-init
```

The initializer creates nine topics with `--if-not-exists`: payment, booking, ticket, and event lifecycle topics plus their `.dlt` topics, and `tickethub.events.changes.v1` for search updates. Broker topic auto-creation is disabled. Application services depend on Kafka health, but do not wait for `kafka-init` to finish, so initializing topics first avoids that startup race.

Complete the Keycloak setup below, then build and start the full stack:

```powershell
docker compose up -d --build
docker compose ps -a
docker compose logs --tail=100 api-gateway event-api booking-api payment-api ticket-api notification-api statistic-api
```

`kafka-init` is a one-shot service, so a successful exited container is expected. The Java image builds run `bootJar -x test`; the Go image runs `go build`. A successful image build is not evidence that tests passed.

Application dependencies generally use `service_started`, not readiness checks. A container being listed as running does not establish that its migrations, dependencies, or API calls work. Check logs and then perform the relevant [testing checks](testing.md).

## Keycloak setup

Open [Keycloak](http://localhost:8180) and sign in with the bootstrap administrator configured in `.env`. The repository does not include a realm import, client configuration, seeded realm users, or an automated setup script. `start-dev` alone does not create the `tickethub` realm.

Configure the following manually:

1. Create a realm named `tickethub`.
2. Create uppercase realm roles `ADMIN`, `ORGANIZER`, and `CONTROLLER` as needed for development.
3. Configure an OpenID Connect development client and a user or service account suitable for your chosen token flow. Assign the required realm roles and ensure the access token includes them under `realm_access.roles`. The gateway does not read client roles from `resource_access`.
4. Obtain access tokens using Keycloak through `http://localhost:8180`. Do not commit client secrets, passwords, or tokens.

The gateway expects the exact issuer `http://localhost:8180/realms/tickethub`. A token issued with `http://127.0.0.1:8180/...` or `http://keycloak:8080/...` as its issuer does not match that configuration. Inside Docker, the gateway fetches signing keys separately from `http://keycloak:8080/realms/tickethub/protocol/openid-connect/certs`; this internal key URL does not change the token's expected issuer.

Current gateway access rules include:

| Request | Access |
| --- | --- |
| Event administration under `/api/v1/events/admin` | `ADMIN` or `ORGANIZER` realm role |
| `POST /api/v1/tickets/{ticketId}/scan` | `ADMIN` or `CONTROLLER` realm role |
| Public event reads and the explicitly allowed booking/ticket routes | Permitted by the gateway; booking access checks still apply in services |
| `/api/v1/internal/**` | Denied through the gateway |
| Unmatched routes | Denied |

See [the booking flow](booking-flow.md) for business operations and their access-token requirements. The Keycloak bearer token used for staff operations and the booking access token used by guest flows are separate mechanisms.

## Addresses and ports

Compose service names resolve inside `app-network`. From the host, use the published addresses below.

| Application | Host address | Docker address / notes |
| --- | --- | --- |
| API gateway | [localhost:8080](http://localhost:8080) | `api-gateway:8080`; routes event, booking, and ticket APIs |
| Booking | Not published | `booking-api:8081` |
| Ticket | Not published | `ticket-api:8083` |
| Event | Not published | `event-api:8084` |
| Payment mock HTTP API | [localhost:8085](http://localhost:8085) | `payment-api:8085`; bound to host loopback; routes under `/api/v1/mock/payments/{paymentId}` |
| Payment gRPC | Not published | `payment-api:9090` |
| Notification | Not published | `notification-api:8086` |
| Statistics | [localhost:8087](http://localhost:8087) | `statistic-api:8087`; WebSocket path `/ws/metrics` |
| Gateway management | Not published | `api-gateway:9092`, separate from the gateway's API port |

The application root URLs are addresses, not a claim that each service serves an HTML home page. Payment has `/metrics`, but no dedicated health route in the checked-in HTTP router.

| Infrastructure | Host address | Docker address / notes |
| --- | --- | --- |
| PostgreSQL 15 | `localhost:5433` | `db:5432`; bound to host loopback |
| Redis 7 | `localhost:6379` | `redis:6379`; bound to host loopback |
| MongoDB 7 | `localhost:27017` | `mongodb:27017` |
| Kafka, Confluent image 8.1.1 | `localhost:9092` | `kafka:29092`; external listener advertises `localhost:9092` |
| Keycloak 26.7.3 | [localhost:8180](http://localhost:8180) | `keycloak:8080`; bound to host loopback |
| Elasticsearch 8.12.2 | [localhost:9200](http://localhost:9200) | `elasticsearch:9200` |
| Kibana 8.12.2 | [localhost:5601](http://localhost:5601) | `kibana:5601` |
| Mailpit inbox | [localhost:8025](http://localhost:8025) | `mailpit:8025` |
| Mailpit SMTP | `localhost:1025` | `mailpit:1025`; notification mail is captured locally |
| Prometheus | [localhost:9091](http://localhost:9091) | `prometheus:9090` |
| Grafana | [localhost:3000](http://localhost:3000) | `grafana:3000`; Compose configures the local admin password as `admin` |
| Jaeger UI | [localhost:16686](http://localhost:16686) | `jaeger:16686` |
| Jaeger OTLP | `localhost:4317` (gRPC), `localhost:4318` (HTTP) | `jaeger:4317`, `jaeger:4318` |
| Loki | [localhost:3100](http://localhost:3100) | `loki:3100` |

Host port `9092` belongs to Kafka. It does not expose the gateway's management server. Prometheus scrapes that server over the Docker network, alongside booking, ticket, event, and payment metrics. Notification and statistics are not listed in the checked-in Prometheus scrape targets.

Grafana, Prometheus, Jaeger, Loki, Promtail, and Mailpit currently use `latest` image tags, so their exact versions are not pinned by the repository. Grafana datasource/dashboard provisioning is not checked in. Promtail mounts Linux Docker paths and the Docker socket; log collection on a particular Docker Desktop installation needs verification.

## Rebuild, inspect, and stop

After changing one service, rebuild and recreate only that service when its dependencies are already running:

```powershell
docker compose up -d --build --no-deps notification-api
docker compose logs -f --tail=100 notification-api
```

Use the Compose service name, such as `booking-api`, not its Gradle module name `booking-service`. `docker compose restart` restarts an existing container but does not rebuild changed source code.

Useful read-only diagnostics:

```powershell
docker compose ps -a
docker compose logs --tail=200 booking-api payment-api ticket-api
docker compose exec kafka kafka-topics --bootstrap-server kafka:29092 --list
```

Stop containers while keeping them available for a later restart:

```powershell
docker compose stop
docker compose up -d
```

To remove the stack's containers and network while retaining its named volumes:

```powershell
docker compose down
```

PostgreSQL, MongoDB, Kafka, and Elasticsearch use named volumes. Do not remove volumes as a routine restart step. `db-init/create-databases.sql` runs only when PostgreSQL initializes an empty data directory and creates `event_db`, `booking_db`, `payment_db`, `ticket_db`, `keycloak_db`, and `statistic_db`. Changing `.env` credentials or editing the initialization SQL does not rewrite an existing database volume. Investigate initialization and migration logs before changing persistent data.

## Running a service on the host

The Compose workflow above is the documented full-stack path. A JVM launched from an IDE does not automatically receive Compose's environment. Override Docker-only names such as `db`, `kafka`, `redis`, `mongodb`, and `elasticsearch` with their published host addresses, and provide the appropriate database credentials.

For example, a host notification process needs `KAFKA_BOOTSTRAP_SERVERS=localhost:9092`, `MONGODB_URI=mongodb://localhost:27017/notification_db`, `MAIL_HOST=localhost`, and `MAIL_PORT=1025`. Stop its Compose counterpart first to avoid unintentionally sharing the consumer group and notification work.

Booking, ticket, and event ports and the payment gRPC port are not published. A mixed host/container setup therefore also needs deliberate endpoint and port overrides; changing a hostname alone is insufficient. The Go tracing configuration currently hardcodes `jaeger:4318`, which is a Docker-network address. Host execution is not a preconfigured equivalent of the Compose stack.
