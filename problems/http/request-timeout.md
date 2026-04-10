# Request Timeout

**Problem type:** `tag:tks.sh,2026:tks-api/http/request-timeout`
**HTTP status:** `408 Request Timeout`

## Description

The server gave up waiting for the request to complete. Typically raised
when a request handler exceeds its configured deadline (context deadline
exceeded in Go).

See [RFC 9110 §15.5.9](https://datatracker.ietf.org/doc/html/rfc9110#name-408-request-timeout).

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/http/request-timeout",
  "title": "Request Timeout",
  "status": 408
}
```

## Client handling

- Retry with exponential backoff.
- If the problem persists, the operation may be too slow under current load.
- For long-running operations (cluster provisioning, etc.), use async patterns
  instead of blocking on a single HTTP request.
