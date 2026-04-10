# Concurrent Modification

**Problem type:** `tag:tks.sh,2026:tks-api/domain/concurrent-modification`
**HTTP status:** `409 Conflict`

## Description

An optimistic lock conflict — the resource was modified by another party
between the time the client fetched it and the time the client submitted an
update. The update was rejected to avoid overwriting the concurrent change.

TKS API uses a `version` field on cluster status (and similar mutable
resources) to implement optimistic locking.

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/domain/concurrent-modification",
  "title": "Concurrent Modification Detected",
  "status": 409,
  "detail": "cluster 'c-abc' was modified concurrently; expected version 5 got 6"
}
```

## Client handling

- Re-fetch the latest resource state.
- Re-apply the user's changes on top of the new version.
- Submit the update again with the new version number.
- Most UIs handle this transparently with a silent refresh+retry.
