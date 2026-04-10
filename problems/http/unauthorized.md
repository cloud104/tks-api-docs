# Unauthorized

**Problem type:** `tag:tks.sh,2026:tks-api/http/unauthorized`
**HTTP status:** `401 Unauthorized`

## Description

The request lacks valid authentication credentials. The client must
authenticate before retrying.

See [RFC 9110 §15.5.2](https://datatracker.ietf.org/doc/html/rfc9110#name-401-unauthorized).

## Common causes

- Missing `Authorization` header
- Expired bearer token
- Invalid or malformed JWT
- Token signature verification failed

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/http/unauthorized",
  "title": "Missing authentication",
  "status": 401
}
```

## Client handling

Refresh the access token (if using OAuth2) and retry the request. If
refresh fails, prompt the user to re-authenticate.
