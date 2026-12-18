# Project status

[← Project overview](../README.md) · [Architecture](architecture.md) · [Tests](testing.md)

**Source review: 14 October 2026.** TicketHub is a learning project being stabilized for a first portfolio version. This page describes implementation and known limits, not a production certification or a fresh end-to-end test report.

## What is already implemented

| Area | Current implementation |
|---|---|
| Events | Event/seat management, publication, cancellation and an Elasticsearch search projection |
| Booking | Ten-minute `HOLD`, guest token checks, request idempotency, PostgreSQL reservations, locking and expiry |
| Payments | Separate gRPC payment creation, mock HTTP success/failure, payment events and cancellation/compensation handling |
| Tickets | Event-driven issuance, guest-protected retrieval, scanning and cancellation |
| Background delivery | SQL outbox relays, persisted Redis operations, MongoDB email jobs with leases and retry |
| Notifications | QR for every ticket in one email, a local Mailpit inbox, four sender tests and nine repository tests |
| Statistics | Persistent SQL counters with event deduplication and WebSocket dashboard snapshots |
| Local operations | Docker Compose builds, Keycloak gateway security, metrics/log/trace infrastructure |

These entries describe code that exists. They do not mean all concurrent and failure scenarios are covered by automated tests.

## Known limitations

The identifiers below refer to the [detailed mentoring backlog](mentoring-backlog.md). Older backlog descriptions are historical; use the dated updates there rather than assuming every old issue is still present.

| Area | Current limitation | Planned follow-up |
|---|---|---|
| Individual ticket cancellation | `ticket.cancelled` can release the last reservation and leave a booking `CANCELLED` without emitting the booking event that triggers financial compensation | TH-15 / TH-19: align this path with the chosen full-cancellation policy and test the refund outcome |
| Late payment failure | `failPayment` rejects bookings outside `HOLD`; a late failure for an already terminal booking can repeatedly fail processing | TH-44: define safe no-op cases separately from contradictory payment outcomes |
| Search synchronization | Search changes are sent directly to Kafka rather than through the event outbox; updates can be missed or arrive out of order | TH-34: reliable publication, ordering/version semantics and rebuild strategy; public reads do recheck `PUBLISHED` in PostgreSQL |
| Email contact | Booking accepts phone-only contact, while notification handling assumes an email address | TH-28 / TH-32: define and validate the contact contract |
| Email retry | Permanent delivery failures currently have no bounded retry policy; sending and marking `SENT` are separate operations | TH-46: explicit permanent-failure handling; document the remaining duplicate-email window |
| Redis task concurrency | An enqueue can overlap cleanup of an existing task; the suspected lost-work ordering has not been reproduced | TH-25: write a controlled concurrency test before choosing a fix |
| Ticket cancellation lock | A remote booking-access check happens while a ticket row lock is held | TH-45: shorten the locked section while retaining authorization and transactional rechecks |
| Statistics | Counters accumulate confirmations and generated tickets; cancellations are not subtracted | Describe them as cumulative activity, not current net sales or active ticket inventory |
| Fresh setup | `.env-example` is empty; the Keycloak realm/client is not imported automatically; some migrations/configuration still need a clean-start audit | TH-38 / TH-39: follow the manual setup guide today; automate and verify bootstrap later |
| Observability | Notification/statistic are absent from the current Prometheus targets; complete HTTP/gRPC/Kafka trace continuity has not been demonstrated | TH-40: verify propagation and useful failure metrics rather than relying on installed dependencies |
| Validation pipeline | Current automated tests focus on notification behavior; no repository CI workflow is bundled | TH-01 / TH-41: broaden scenario coverage and run it in CI |

The mock payment service does not contact a bank. Marking a payment `REFUNDED` simulates the domain result; a real provider, authenticated callbacks, and financial reconciliation are outside this version.

## Plan for the first version

```mermaid
flowchart LR
    A["Test important behavior"] --> B["Reproduce and fix confirmed defects"]
    B --> C["Verify setup and document limits"]
    C --> D["Freeze the first portfolio version"]
    B -.->|"Regression tests"| A

    classDef stage fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    class A,B,C,D stage
```

1. **Finish the notification baseline.** The next planned scenario is duplicate `ticket.generated` handling against MongoDB. This handler test has not been implemented.
2. **Cover booking, money and tickets.** Focus on duplicate requests/messages, competing seat reservations, expiry, late payment outcomes, full cancellation/refund, and scan-versus-cancel behavior. Reuse tests that already exist.
3. **Fix demonstrated defects alongside those tests.** A failing regression scenario should explain why a change is needed. Do not rewrite all services or add infrastructure to satisfy a technology checklist.
4. **Make the first version reproducible.** Document and verify configuration and startup, add CI, and demonstrate a purchase plus cancellation/refund across services.
5. **Stop expanding scope.** Record accepted limitations, prepare the project explanation, and publish a stable first version when the acceptance scenarios pass.

There is no 100% coverage target or fixed test-count target. The acceptance criteria are business outcomes and recovery behavior. One scenario may require several test cases; failures found along the way may change the scope.

## Definition of done

- A demonstrated purchase produces the intended reservation, payment, tickets and email job.
- The agreed cancellation policy reaches a consistent ticket/seat/payment outcome, including late or duplicate events.
- Important concurrency and retry invariants have automated checks; remaining gaps are stated explicitly.
- A new developer can follow setup instructions, run the checks, and understand which parts are local simulations.
- The author can explain the purpose and limitations of the main mechanisms: row locks, idempotency, outbox, task leases and compensation.

Kubernetes, additional databases, a real payment provider, comprehensive performance tuning and more features are not prerequisites for this first version.

## Verification scope of this documentation update

The documentation was compared with source, service configuration, Compose, test source and the existing local test report. The current repository report records **9 tests, 0 failures and 0 errors** for `NotificationTaskRepositoryTest` on 14 October 2026. Four sender tests also exist in source; this update did not rerun them or the application stack.

Documentation changes do not close historical acceptance tasks automatically. Fresh-environment startup, full trace continuity, concurrency stress tests and end-to-end payment/cancellation checks remain separate verification work.
