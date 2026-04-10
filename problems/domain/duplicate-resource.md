# Duplicate Resource

**Problem type:** `tag:tks.sh,2026:tks-api/domain/duplicate-resource`
**HTTP status:** `409 Conflict`

## Description

A resource with the same unique identifier already exists. This is a
domain-level uniqueness violation (e.g., team slug, cluster alias, user email).

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/domain/duplicate-resource",
  "title": "Duplicate Resource",
  "status": 409,
  "detail": "a team with slug 'team-red' already exists"
}
```

## Client handling

- Show the `detail` to the user.
- Prompt them to choose a different name/slug/identifier.
- Consider offering to show the existing resource instead (if the user might
  have been trying to reach it).
