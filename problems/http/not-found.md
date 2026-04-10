# Not Found

**Problem type:** `tag:tks.sh,2026:tks-api/http/not-found`
**HTTP status:** `404 Not Found`

## Description

The requested resource could not be found, or the URL path does not match
any registered route.

See [RFC 9110 §15.5.5](https://datatracker.ietf.org/doc/html/rfc9110#name-404-not-found).

## Common causes

- Resource ID doesn't exist (e.g., cluster ID unknown)
- Resource was deleted
- Route is misspelled or unsupported
- Permissions mask the resource's existence (some endpoints return 404 instead
  of 403 to avoid leaking existence)

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/http/not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "cluster with id 'foo-bar' not found"
}
```

## Client handling

- Check the `detail` field to confirm which resource wasn't found.
- Do not retry with the same ID.
- If the resource was expected to exist, it may have been deleted or the
  user may not have access.
