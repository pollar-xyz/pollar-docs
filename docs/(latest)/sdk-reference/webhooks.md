---
title: "Webhooks"
---

Pollar uses webhooks in two directions:

- **Inbound**: Pollar sends a signed `POST` to your backend when something changes, such as a ramp order that needs a signature or reaches its end.

- **Outbound**: your backend calls Pollar to trigger an action (e.g. `POST /v3/wallets/fund`)

---

## Inbound webhooks

### Configure an endpoint

In the dashboard, open **Developers > Webhooks > Endpoints** and add your endpoint's URL. The application owner or an app admin can add, edit, rotate and test endpoints.

- The URL must be `https://`, on a public host and the default port.
- The signing secret (`whsec_…`) is shown **once**, when the endpoint is created or its secret is rotated. Store it in your backend's secrets.
- **Send test** delivers a `webhook.test` event to the endpoint, up to 20 per endpoint per hour.
- An application can have several endpoints. Every endpoint receives every event type, so ignore the types you do not handle.

### The request

Each event is a `POST` with a JSON body and these headers:

| Header | Value |
|---|---|
| `Content-Type` | `application/json` |
| `User-Agent` | `Pollar-Webhooks/1` |
| `webhook-id` | The event's id. It is the same on every retry and replay of that event, and equals `eventId` in the body |
| `webhook-timestamp` | When this attempt was signed, in Unix seconds |
| `webhook-signature` | One or more space-separated `v1,<signature>` entries |

The signature follows [Standard Webhooks](https://www.standardwebhooks.com): an HMAC-SHA256 of `${webhook-id}.${webhook-timestamp}.${body}`, keyed with the base64-decoded part of your secret after `whsec_`, encoded in base64.

### Verify the signature

Verify the **raw** body before parsing it. Any of the Standard Webhooks libraries does it; in Node:

```bash
npm install standardwebhooks
```

```typescript
import { Webhook } from 'standardwebhooks';

const webhook = new Webhook(process.env.POLLAR_WEBHOOK_SECRET!); // whsec_…

// Next.js route handler
export async function POST(req: Request) {
  const body = await req.text();
  let event;
  try {
    event = webhook.verify(body, {
      'webhook-id': req.headers.get('webhook-id') ?? '',
      'webhook-timestamp': req.headers.get('webhook-timestamp') ?? '',
      'webhook-signature': req.headers.get('webhook-signature') ?? '',
    });
  } catch {
    return new Response('Invalid signature', { status: 401 });
  }
  await handle(event); // deduplicate on event.eventId, see below
  return new Response(null, { status: 204 });
}
```

Without a library:

```typescript
import { createHmac, timingSafeEqual } from 'node:crypto';

function verifyPollarWebhook(body: string, headers: Headers, secret: string): boolean {
  const id = headers.get('webhook-id') ?? '';
  const timestamp = headers.get('webhook-timestamp') ?? '';
  // Reject a timestamp more than 5 minutes away, either way.
  if (!/^\d+$/.test(timestamp) || Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;
  const key = Buffer.from(secret.slice('whsec_'.length), 'base64');
  const expected = createHmac('sha256', key).update(`${id}.${timestamp}.${body}`).digest();
  return (headers.get('webhook-signature') ?? '').split(' ').some((entry) => {
    const [version, signature] = entry.split(',');
    if (version !== 'v1' || !signature) return false;
    const received = Buffer.from(signature, 'base64');
    return received.length === expected.length && timingSafeEqual(received, expected);
  });
}
```

**Rotating the secret.** After a rotation, the previous secret stays valid for 24 hours: every delivery in that window carries a signature with each secret, so your backend can switch to the new one at any point inside it.

### Respond, retries and replays

Answer with any `2xx` within **10 seconds**. Acknowledge first and do the work afterwards: a slow handler turns into a timeout and a retry.

| Outcome | What Pollar does |
|---|---|
| `2xx` | Delivered |
| Timeout, connection error, `408`, `425`, `429` or `5xx` | Sends it again later |
| Any other status (`400`, `401`, `404`, …) | Stops: the delivery is exhausted |

Retries back off exponentially from 30 seconds up to one hour between attempts, with jitter, and honor a `Retry-After` header up to one hour. A delivery stops after 20 attempts or 24 hours from its first attempt, whichever comes first.

Every delivery and its attempts show in **Developers > Webhooks > Deliveries**. The owner or an app admin can **replay** a delivered or exhausted delivery: it sends the same body under the same `webhook-id`.

**At least once, not in order.** An event can arrive more than once (a lost acknowledgement, a replay) and events can arrive out of order. Store the `eventId` of each event you process and skip one you have seen; for ramp orders, use `data.version` to discard an older event (see below).

### The event envelope

Every event has the same envelope:

| Field | |
|---|---|
| `schemaVersion` | `1` |
| `eventId` | The event's id, equal to the `webhook-id` header |
| `type` | The event type |
| `occurredAt` | When the event was recorded (ISO 8601) |
| `applicationId` | Your application |
| `data` | The event's content, by `type` |

---

## Events

### `ramp.order.updated`

A [v3 ramp order](https://docs.pollar.xyz/docs/sdk-reference/server-api) was created or changed. Pollar records one each time something the order shows changes:

- the order's `state`;
- a leg's status, including a leg that becomes `HELD` or `FAILED`;
- the `pendingAction` appears, changes (a new `actionId`) or goes away: a `SIGNATURE`, `FIAT_PAYMENT`, `KYC` or `COSIGN_APPROVAL` the order waits for;
- the order reaches `completed`, `failed` or `refunded`.

The event is recorded in the same database transaction as the change, so an order never changes without its event. A change the order does not show (an internal recheck, a retry that has not given up) sends nothing.

```json
{
  "schemaVersion": 1,
  "eventId": "6f1c2a8e-41b7-4d0e-9a51-2f6a3c0e9b14",
  "type": "ramp.order.updated",
  "occurredAt": "2026-11-28T15:04:05.123Z",
  "applicationId": "cm3app…",
  "network": "mainnet",
  "data": {
    "orderId": "cm3ord…",
    "version": 2,
    "direction": "OFFRAMP",
    "state": "created",
    "activeLeg": { "index": 0, "kind": "PROVIDER_OFFRAMP", "status": "AWAITING_ACTION" },
    "pendingAction": { "kind": "SIGNATURE", "actionId": "b27e…", "legIndex": 0 },
    "failure": null,
    "externalUserId": "user-123"
  }
}
```

| Field | |
|---|---|
| `network` | `mainnet` or `testnet`, your application's network |
| `data.orderId` | The order's `id` in the Server API |
| `data.version` | 1 for the order's first event, then one more for each event, with no gaps. Process an event only when its `version` is higher than the last one you processed for that order |
| `data.direction` | `ONRAMP` or `OFFRAMP` |
| `data.state` | The order's `state`, as `GET /v3/ramps/orders/{id}` returns it |
| `data.activeLeg` | `{ index, kind, status }` of the first leg not completed; `null` once every leg is |
| `data.pendingAction` | `{ kind, actionId, legIndex }` of what the order waits for, or `null`. It never carries what to sign or how to pay: read the order for that |
| `data.failure` | `{ legIndex, code, retryable, resolutionOwner, resolutionAction }` when a leg is `HELD` or `FAILED`, or `null` |
| `data.externalUserId` | Your id for the user, on an order created through the Server API; `null` on an order created from the SDK |

The event says what changed, not everything about the order: it carries no amounts, addresses, payment instructions or payee data. On each event, read the order with `GET /v3/ramps/orders/{id}` and act on that response. For example, when `pendingAction.kind` is `SIGNATURE`, the order's `pendingAction.payload` is what to sign, and the signature goes to `POST /v3/ramps/orders/{id}/legs/{index}/signature` with that `actionId`.

```typescript
async function handle(event: { eventId: string; type: string; data: any }) {
  if (event.type !== 'ramp.order.updated') return;
  if (await seen(event.eventId)) return;
  if (event.data.version <= (await lastVersion(event.data.orderId))) return;
  const order = await pollar.get(`/v3/ramps/orders/${event.data.orderId}`); // the full order
  await saveVersion(event.data.orderId, event.data.version, event.eventId);
  if (order.pendingAction?.kind === 'SIGNATURE') await signAndSubmit(order);
}
```

To see an order's events in the dashboard, open **Developers > Webhooks > Events** and filter by the order id.

### `ramp.transaction.updated`

A v1 or v2 ramp transaction changed state. v3 orders send `ramp.order.updated` instead.

```json
{
  "schemaVersion": 1,
  "eventId": "0b9d…",
  "type": "ramp.transaction.updated",
  "occurredAt": "2026-11-28T15:04:05.123Z",
  "applicationId": "cm3app…",
  "data": {
    "txId": "cm3tx…",
    "providerId": "cm3prv…",
    "direction": "onramp",
    "network": "MAINNET",
    "status": "processing",
    "lifecycleState": "processing",
    "transactionVersion": 3,
    "reconciliationRequired": false
  }
}
```

### `webhook.test`

Sent by **Send test** in the dashboard.

```json
{
  "schemaVersion": 1,
  "eventId": "5d3f…",
  "type": "webhook.test",
  "occurredAt": "2026-11-28T15:04:05.123Z",
  "applicationId": "cm3app…",
  "data": { "message": "Test webhook from Pollar" }
}
```

---

## Outbound webhooks

Your backend calls Pollar to trigger actions. Currently:

- `POST /v3/wallets/fund`: see [Server API](https://docs.pollar.xyz/docs/sdk-reference/server-api)
