# Forbidden

**Problem type:** `tag:tks.sh,2026:tks-api/http/forbidden`
**HTTP status:** `403 Forbidden`

## Description

The server understood the request and the client is authenticated, but the
authenticated user does not have permission to perform the requested action.

See [RFC 9110 §15.5.4](https://datatracker.ietf.org/doc/html/rfc9110#name-403-forbidden).

## When to expect this

This is the **generic** forbidden response used by the authz middleware when
a Casbin policy check fails. For more specific authorization failures that
identify *why* access was denied, see:

- [`tag:tks.sh,2026:tks-api/domain/insufficient-role`](../domain/insufficient-role.md) —
  user's system role is below the required level for the operation

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/http/forbidden",
  "title": "Forbidden",
  "status": 403
}
```

## Client handling

- Do not retry — the same credentials will be rejected again.
- Show the user an explanation that they lack permission.
- If your app has an admin contact, point the user toward it.
