# Conflict

**Problem type:** `tag:tks.sh,2026:tks-api/http/conflict`
**HTTP status:** `409 Conflict`

## Description

The request could not be completed due to a conflict with the current state
of the target resource. Generic conflict — for specific conflict conditions,
see the related domain problem types below.

See [RFC 9110 §15.5.10](https://datatracker.ietf.org/doc/html/rfc9110#name-409-conflict).

## Related specific problem types

- [`tag:tks.sh,2026:tks-api/domain/concurrent-modification`](../domain/concurrent-modification.md) —
  optimistic lock conflict (someone else modified the resource first)
- [`tag:tks.sh,2026:tks-api/domain/duplicate-resource`](../domain/duplicate-resource.md) —
  a resource with the same unique key already exists
- [`tag:tks.sh,2026:tks-api/domain/last-owner-constraint`](../domain/last-owner-constraint.md) —
  cannot remove the last owner of a team

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/http/conflict",
  "title": "Conflict",
  "status": 409
}
```

## Client handling

Check `detail` and any extension fields for specifics. The fix depends on
the exact cause — generally, re-fetch the latest state and retry.
