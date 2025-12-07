# **PAGE 5 — Error Handling & Rate Limits (Markdown)**

```md
# Error handling and rate limits

## Bottom line up front

Plan for errors proactively by using retries, validation, and exponential backoff.

---

## Rate limits

Every account supports:

- 100 requests per minute
- Requests beyond the limit return `rate_limited`

### Example response

```json
{
  "error": "rate_limited",
  "retry_after": 60
}
````

Use `retry_after` value for backoff.

---

## Validation errors (400)

Occurs when:

* Missing required fields
* Wrong datatype
* Invalid user status

Solution:

* Validate payload before sending

---

## Authentication errors (401)

Occurs when:

* Missing API key
* Wrong format
* Expired key

Solution:

* Verify `Authorization: Bearer YOUR_API_KEY`

---

## Server errors (500)

Occurs rarely due to platform issues.

Solution:

* Retry with exponential backoff
* Log the incident

````

---

