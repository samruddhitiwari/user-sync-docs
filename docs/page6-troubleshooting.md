# **PAGE 6 — Troubleshooting & Best Practices (Markdown)**

```md
# Troubleshooting and best practices

This section helps you diagnose common issues quickly.

---

## Sync not triggering

Check:

- API key validity
- Correct endpoint
- Required fields included

---

## Webhooks not received

Check:

- Webhook URL reachable publicly
- SSL certificates valid
- Signature validation correct
- Server responds within 5 seconds

---

## Duplicate users created

Possible causes:

- Sync called repeatedly with different IDs
- No deduplication logic

Solution:

- Use a consistent user_id
- Validate duplication before sending

---

## Best practices

- Rotate API keys every 90 days
- Use HTTPS for all calls
- Log every failed sync event
- Never return 200 before webhook processing completes
- Use retry logic instead of infinite polling
````

---

