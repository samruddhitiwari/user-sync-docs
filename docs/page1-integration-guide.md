
# **PAGE 1 —User Sync API — Integration Guide**

## **Authentication — API key**

Your requests must include your API key in the `Authorization` header.

> **BLUF:** Add your API key as a Bearer token to authenticate every call.

```bash
curl -X GET https://api.usersync.dev/v1/users \
  -H "Authorization: Bearer YOUR_API_KEY"
```

If your key is missing or invalid, you receive:

```json
{
  "error": "unauthorized",
  "message": "Invalid or missing API key."
}
```

---

## **Syncing users**

Use this endpoint to push user records into User Sync.

> **BLUF:** Send a `POST` request with a valid user object to start synchronization.

### **Endpoint**

```
POST /v1/users/sync
```

### **Request**

```json
{
  "user_id": "9876",
  "email": "alice@example.com",
  "name": "Alice Parker",
  "status": "active"
}
```

### **Python example**

```python
import requests

API_KEY = "YOUR_API_KEY"
URL = "https://api.usersync.dev/v1/users/sync"

data = {
    "user_id": "9876",
    "email": "alice@example.com",
    "name": "Alice Parker",
    "status": "active"
}

headers = {
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json"
}

res = requests.post(URL, json=data, headers=headers)
print(res.json())
```

### **Node.js example**

```js
import fetch from "node-fetch";

const res = await fetch("https://api.usersync.dev/v1/users/sync", {
  method: "POST",
  headers: {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    user_id: "9876",
    email: "alice@example.com",
    name: "Alice Parker",
    status: "active"
  })
});

console.log(await res.json());
```

### **Successful response**

```json
{
  "success": true,
  "sync_id": "ab42e81",
  "status": "queued"
}
```

---

## **Webhook events**

User Sync sends a webhook after each synchronization is completed.

> **BLUF:** Webhooks allow you to receive real-time sync results.

### **Sample webhook payload**

```json
{
  "event": "sync.completed",
  "sync_id": "ab42e81",
  "user_id": "9876",
  "status": "success",
  "updated_at": "2025-01-08T09:23:12Z"
}
```

To validate authenticity, check the `X-Signature` header.

---

## **Rate limiting**

You can send **up to 100 requests per minute**.

> **BLUF:** Exceeding this limit pauses incoming requests for 60 seconds.

When throttled, you receive:

```json
{
  "error": "rate_limited",
  "retry_after": 60
}
```

Use exponential backoff or retry after the `retry_after` value.

---

## **Common troubleshooting**

### **401 — API key issues**

* Key missing
* Wrong header format
* Key expired

Solution:

> Confirm `Authorization: Bearer YOUR_API_KEY` is correct for every request.

### **400 — Payload validation**

* Missing required fields
* Invalid status or datatype

Solution:

> Validate payload structure before sending.

### **Webhook failures**

* Your server is unreachable
* Invalid SSL certificates
* Timeouts over 5 seconds

Solution:

> Retry webhooks or return a `200 OK` response only after successful processing.

---


