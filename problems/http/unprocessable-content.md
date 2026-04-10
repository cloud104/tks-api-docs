# Unprocessable Content

**Problem type:** `tag:tks.sh,2026:tks-api/http/unprocessable-content`
**HTTP status:** `422 Unprocessable Content`

## Description

The server understood the request's Content-Type and parsed the body
successfully, but the contained instructions could not be processed. This
is typically used for database-level constraint violations that aren't
domain logic errors (e.g., a foreign key check that slipped past validation).

See [RFC 9110 §15.5.21](https://datatracker.ietf.org/doc/html/rfc9110#name-422-unprocessable-content).

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/http/unprocessable-content",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "Key (provider)=(aws) is not present in table \"provider\"."
}
```

## Client handling

Check `detail` to see which constraint was violated. Usually indicates
stale client-side data or a race condition. Re-fetch dependencies and retry.
