# Last Owner Constraint

**Problem type:** `tag:tks.sh,2026:tks-api/domain/last-owner-constraint`
**HTTP status:** `409 Conflict`

## Description

The request would leave a team with zero owners. Every team must have at
least one member with the `owner` role — this is a hard domain invariant.

Typically raised when:

- Removing the only owner from a team
- Demoting the only owner to writer/reader

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/domain/last-owner-constraint",
  "title": "Last Owner Constraint",
  "status": 409,
  "detail": "cannot remove the last owner of team 'team-red'",
  "extensions": {
    "reason": "last_owner"
  }
}
```

## Extensions

- **`reason`** (string) — always `"last_owner"` for this type. Distinguishes
  from other 409 Conflict causes when pattern-matching on `extensions`.

## Client handling

- Show the user a clear error message explaining they must assign another
  owner before removing this one.
- Offer to promote another team member to owner as part of the same flow.
