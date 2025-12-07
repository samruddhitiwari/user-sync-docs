# **PAGE 3 — Endpoint Reference (Markdown)**

```md
# Endpoint reference documentation

This section describes the core User Sync API endpoints with real request and response examples you can run.

---

## List users

### Endpoint

````

GET /v1/users

````

### Description

Returns a paginated list of synchronized users.

### Example

```bash
curl https://api.usersync.dev/v1/users \
  -H "Authorization: Bearer YOUR_API_KEY"
````

### Response

```json
{
  "page": 1,
  "data": [
    {
      "user_id": "9876",
      "email": "alice@example.com",
      "status": "active"
    }
  ]
}
```

---

## Sync a user

### Endpoint

```
POST /v1/users/sync
```

### Description

Creates or updates a user record and queues a synchronization job.

### Python example

```python
requests.post(
    URL,
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={
        "user_id": "3456",
        "email": "sam@example.com",
        "status": "active"
    }
)
```

---

## Delete a user

### Endpoint

```
DELETE /v1/users/{user_id}
```

### Example

```bash
curl -X DELETE https://api.usersync.dev/v1/users/3456 \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Response

```json
{
  "success": true,
  "deleted": "3456"
}
```

Use this for GDPR compliance or permanent account removal.

````

---

