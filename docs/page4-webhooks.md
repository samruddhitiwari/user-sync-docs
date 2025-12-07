# **PAGE 4 — Webhooks Event Handling (Markdown)**

```md
# Webhooks and event handling

User Sync notifies your backend when a synchronization completes.

## Bottom line up front

Use webhooks to receive sync results without polling the API.

---

## Configuring webhooks

In the dashboard:

1. Navigate to **Developer Settings**
2. Enter your webhook URL
3. Choose subscribed events (e.g. `sync.completed`, `sync.failed`)

---

## Signature verification

Every webhook request includes:

````

X-Signature: <HMAC signature>

````

Validate it using your secret signing key.

If the signature is invalid, reject the request with `401`.

---

## Sample webhook payload

```json
{
  "event": "sync.completed",
  "sync_id": "ab42e81",
  "user_id": "9876",
  "status": "success",
  "updated_at": "2025-01-08T09:23:12Z"
}
````

---

## Response requirements

Return an HTTP 200 only after processing completes.

If processing fails, return a non-2xx code so User Sync retries.

---

## Retries

Retry pattern:

* 5 attempts
* exponential backoff (1s, 2s, 4s, 8s, 16s)

---

## Security best practices

* Only accept HTTPS requests
* Validate signature before processing
* Log webhook failures

````

---


