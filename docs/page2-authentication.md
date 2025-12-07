# **PAGE 2 — Authentication & API Key Management (Markdown)**

````md
# Authentication and API key management

Your app communicates with the User Sync API using an API key. Treat this key as a confidential credential.

## Bottom line up front

You authenticate every call by passing your API key in the `Authorization` header using the Bearer format.

### Request example (cURL)

```bash
curl -X GET https://api.usersync.dev/v1/users \
  -H "Authorization: Bearer YOUR_API_KEY"
````

---

## Generating API keys

API keys are issued in your dashboard under **Developer Settings → API Keys**.

Keys are long-lived by default, but you should rotate them every 90 days.

---

## Rotating keys safely

When updating keys:

1. Generate a new key
2. Add it to your environment configuration
3. Deploy your app with the new key
4. Remove the old key after confirming new calls succeed

Do not hardcode keys in source files.

Use `.env`, environment variables, or a secrets manager.

---

## Securing API keys

To prevent unauthorized access:

* Never commit keys to Git repositories
* Store keys using a server-side secret vault or environment configuration
* Avoid exposing keys in frontend JavaScript
* Use HTTPS for all API communication
* Limit the IP range if supported

---

## Invalid key example

```json
{
  "error": "unauthorized",
  "message": "Invalid API key"
}
```

To resolve: verify header format and key validity.

````

---

