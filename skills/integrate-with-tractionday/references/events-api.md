# The events API

The product's server reports each real signup and purchase to traction.day. The owner's public docs are https://traction.day/docs/api.

## Contents

- The request
- A test event
- When to send each event
- The answers
- Retries

## The request

`POST https://traction.day/api/v1/events` from the product's server, with the key as a bearer token, `Authorization: Bearer $TRACTIONDAY_API_KEY`:

```sh
curl https://traction.day/api/v1/events \
  -H "Authorization: Bearer $TRACTIONDAY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"type": "signup", "eventId": "user_8412"}'
```

The body is a JSON object of at most 8 KiB, encoded as UTF-8, with two fields. Other fields are ignored.

- `type`: `"signup"`, `"purchase"`, or `"test"` to test the connection.
- `eventId`: your own id for this signup or purchase, 1 to 128 printable ASCII characters (space included), unique within the product across both types. Prefix it with the kind of id, as in `user_8412` and `order_1093`: a repeat is spotted by `eventId` alone, so a user and an order with the same number would otherwise collide. traction.day keeps only a keyed hash of it.

Call it only from the server. It sends no CORS headers, so browsers can't call it anyway.

## A test event

Send one first. It is free and needs no credits: it is never recorded, never charged and never reaches the board.

```sh
curl -X POST https://traction.day/api/v1/events \
  -H "Authorization: Bearer $TRACTIONDAY_API_KEY" \
  -d '{"type":"test","eventId":"test_1"}'
```

It answers `200` with `test_received`, echoing what was read, and the owner's credit balance:

```json
{
  "status": "test_received",
  "received": { "type": "test", "eventId": "test_1" },
  "balance": 500
}
```

A `401` `invalid_api_key` means the key is missing, wrong or revoked, or the listing isn't active.

## When to send each event

- **A signup** once the new account exists: after the user's record is saved on the server, once per account, with the user's id, such as `user_8412`.
- **A purchase** once the payment is confirmed on the server, such as in the payment provider's webhook for a completed payment, never when checkout starts or from the browser. Once per purchase, with the order's or payment's id, such as `order_1093`.
- **Only real ones:** no events that didn't happen, and never the same signup or purchase again under another id (`tractionday_get_rules` gives the fair-play rules). An event counts on the UTC day traction.day records it.
- **Never let it break the product's own flow.** Send it after the account or payment is saved, with a short timeout, off the user's request where you can (a background job or a queue), and log failures without the key or the request body.

## The answers

Every answer is JSON with a `status`. A failed one also has `error`, a message for people. Branch on `status`. A missing or malformed key answers `401` first. After that, the body is checked before the key is looked up, so a bad body answers `400` even when the key is unknown or revoked.

| HTTP | Status                 | What it means, and what to do                                                                                                                                                                                                         |
| ---- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 201  | `recorded`             | Charged and scored: done. It also gives `eventId` (traction.day's id for it), `balance` (the owner's credits left) and `score` (the product's score today).                                                                           |
| 200  | `duplicate`            | This `eventId` was already recorded with the same type, and nothing was charged: done.                                                                                                                                                |
| 200  | `test_received`        | A test event arrived. Nothing was recorded or charged.                                                                                                                                                                                |
| 400  | `invalid_request`      | The body isn't a JSON object, `type` is unknown, or `eventId` is missing or malformed. Fix the request.                                                                                                                               |
| 401  | `invalid_api_key`      | No key, an unknown or revoked key, or a listing that isn't active. Fix the key or the listing; resending doesn't help.                                                                                                                |
| 402  | `insufficient_credits` | The owner's wallet can't cover the event. Nothing was recorded: keep the event, tell the owner to top up, then send the same request again.                                                                                           |
| 403  | `wallet_frozen`        | The owner's wallet is frozen. Nothing was recorded. Tell the owner.                                                                                                                                                                   |
| 409  | `type_conflict`        | This `eventId` was already recorded with the other type. Prefix your ids (`user_8412`, `order_1093`) and send this event again under its prefixed id. Never send an event already recorded under a new id: it would be charged again. |
| 500  | `internal_error`       | Something failed on traction.day's side. Retry with the same `eventId`: it is never charged twice.                                                                                                                                    |
| 503  | `day_closed`           | The board closed for the day mid-request, and nothing was recorded. Wait `Retry-After` seconds (1) and send the same request: it lands on the new day.                                                                                |

## Retries

**Retries are safe.** An `eventId` is recorded once per product. After a network error, a `500` or a `503`, send the same request again: if the first one was recorded, the retry answers `duplicate`. A `400`, `401`, `403` or `409` fails the same way until something changes.
