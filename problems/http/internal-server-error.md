# Internal Server Error

**Problem type:** `tag:tks.sh,2026:tks-api/http/internal-server-error`
**HTTP status:** `500 Internal Server Error`

## Description

An unexpected condition was encountered on the server. This indicates a bug
or infrastructure failure and is not caused by the client request.

See [RFC 9110 §15.6.1](https://datatracker.ietf.org/doc/html/rfc9110#name-500-internal-server-error).

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/http/internal-server-error",
  "title": "Failed to list users",
  "status": 500
}
```

## Client handling

- Retry with exponential backoff (the server may recover).
- If the problem persists, report it — the `detail` field, if present, may
  help diagnose the root cause.
- Do not expose `detail` directly to end users; it may contain internal
  implementation details.
