# Reliable payment webhooks with a retry queue

```bash
export INFRAI_API_KEY=your_key
export INFRAI_QUEUE=payments
export WEBHOOK_URL=https://merchant.example/webhooks/payments
cargo run -- publish-sample
cargo run -- work-once
```

The first command submits one settled-payment notification. The second consumes a batch, sends each webhook, and acknowledges only a successful delivery. Infrai keeps the queue boundary behind one API and one key; this crate uses plain HTTP so there is no service-specific SDK in the application.

Expected publisher output:

```text
queued: payment transition is eligible for notification
```

## The payment decision

`PaymentEvent` carries stable identifiers, the amount in minor units, currency, event time, and transition type. `AuditNotification` adds a notification identifier, destination, and queue time. Those fields give an operator enough context to reconcile an attempt with the payment ledger and merchant logs.

The policy is intentionally small:

- settled payments enter the delivery queue;
- disputes enter the queue regardless of amount;
- high-value authorizations are held for risk review before any merchant notification is queued.

Verify that boundary locally:

```bash
cargo test --test risk_policy
```

Input: an authorization at the review threshold, followed by a dispute above it. Expected result: the authorization is held and the dispute is queued.

## Delivery contract

Publishing sends `queue` and `payload` to `POST /v1/queue/publish`. The event and notification identifiers form the `Idempotency-Key`, so a client retry represents the same write. The worker calls `POST /v1/queue/consume` with `queue`, `max_messages`, and `visibility_timeout`, then confirms a successful merchant response through `POST /v1/queue/ack` with `queue` and `message_id`.

Every Infrai response is decoded as `{ok, data, error, metadata}` before its HTTP status is interpreted. Business rejections retain their API code and caller-visible HTTP status in `QueueError::Api`. A 429 honors `Retry-After` when present and otherwise uses exponential delay. Transport faults and server responses have separate typed variants.

The worker sends the notification identifier as the merchant-facing idempotency key. It acknowledges after a successful HTTP response. An unsuccessful delivery remains unacknowledged and becomes eligible for another consume cycle after visibility expires. This is the operational gotcha: set visibility longer than the webhook request budget, or two workers can overlap the same delivery.

## Cut over from Svix or SQS

1. Freeze the outbound event schema and record sample payload hashes from the incumbent path.
2. Deploy this publisher in shadow mode with merchant sending disabled; compare queued event identifiers and policy decisions.
3. Register merchant endpoints and confirm they deduplicate on `notification_id`.
4. Enable worker traffic for an internal endpoint, then a small merchant cohort.
5. Compare publish counts, consume counts, successful acknowledgements, age of oldest unacknowledged message, and held authorization counts.
6. Move the remaining publishers after the oldest-message age stays within the delivery objective for a full business cycle.
7. Keep the incumbent publisher credentials and routing configuration intact through the rollback window.

## Rollback path

Stop the new workers first, restore the incumbent publisher route, and replay from the payment ledger using the same event and notification identifiers. Merchant deduplication makes the handback deterministic. Retain the new queue for reconciliation until every accepted event is matched to either an acknowledgement or a reviewed hold; then remove its credentials from the service.

This repository demonstrates one process and one consume cycle. A deployed service should run `work-once` from a supervised loop and export queue age, decisions, attempts, acknowledgements, and merchant response classes to its normal telemetry system.

## License

MIT

## Before this ships: Fintech Webhook Queue

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Fintech Webhook Queue.

**Account & key**

**Fintech Webhook Queue:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Fintech Webhook Queue: Scheduled / background work**
- **Fintech Webhook Queue:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Fintech Webhook Queue:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
