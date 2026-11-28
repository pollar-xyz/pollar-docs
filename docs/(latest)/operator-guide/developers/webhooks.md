---
title: "Webhooks"
---

**Dashboard > Developers > Webhooks** · Chains: All

Pollar sends a signed `POST` to your endpoints when something changes in your app, such as a ramp order that waits for a signature or reaches its end. The page has three tabs: **Endpoints**, **Events** and **Deliveries**. The [Webhooks reference](https://docs.pollar.xyz/docs/sdk-reference/webhooks) has the signature, the retry policy and every event's format.

---

## Endpoints

Where Pollar delivers, and which events it sends.

1. Click **Add endpoint**
2. Enter your URL: `https://`, a public host and the default port
3. Copy the **signing secret** (`whsec_…`). It is shown only now; store it in your backend, which uses it to verify each request

The application owner or an app admin can add, edit and test endpoints and rotate their secrets. After a rotation the previous secret stays valid for 24 hours, so your backend can switch without missing a delivery.

**Send test** delivers a `webhook.test` event to the endpoint, to check that your backend receives and verifies it.

Every endpoint receives every event type; the tab lists them:

| Event | When |
|---|---|
| `ramp.order.updated` | A v3 ramp order was created or changed: its state, a leg, the action it waits for, a failure |
| `ramp.transaction.updated` | A v1 or v2 ramp transaction changed state |
| `webhook.test` | **Send test** on this page |

---

## Events

Each `ramp.order.updated` event of your v3 ramp orders, newest first: the order, its `version`, its state, what it waits for, its failure, and how many of its deliveries arrived. Filter by an order id (or click one) to see that order's events in sequence.

**View event** shows the signed payload and each endpoint it went to. A delivery opens from there, with its attempts and the replay.

---

## Deliveries

Every delivery to every endpoint, with its status (`Pending`, `Sending`, `Retry scheduled`, `Delivered`, `Exhausted`, `Cancelled`) and attempts. Filter by status or by the order or transaction id.

**View delivery** shows the signed payload and each attempt's result and duration. The owner or an app admin can **replay** a delivered or exhausted delivery: it sends the same body under the same `webhook-id`, so a receiver that deduplicates on it handles it once.

Answer each delivery with a `2xx` within 10 seconds. A timeout, a connection error, `408`, `425`, `429` or a `5xx` is retried for up to 24 hours; any other status stops the delivery.
