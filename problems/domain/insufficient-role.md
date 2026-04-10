# Insufficient Role

**Problem type:** `tag:tks.sh,2026:tks-api/domain/insufficient-role`
**HTTP status:** `403 Forbidden`

## Description

The authenticated user lacks the required system role to perform the
requested action. This is a more specific version of the generic
[`http/forbidden`](../http/forbidden.md) response — it's raised from the
service layer when an operation requires a specific role tier that the
user does not have.

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/domain/insufficient-role",
  "title": "Insufficient Role",
  "status": 403,
  "detail": "operation requires role:root, user has role:user"
}
```

## Client handling

- This is a hard denial — do not retry with the same credentials.
- Show the user a clear message explaining the role requirement.
- If your app has an admin, offer a way to request an upgrade.
