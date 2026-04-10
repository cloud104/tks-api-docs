# Domain Validation

**Problem type:** `tag:tks.sh,2026:tks-api/domain/validation`
**HTTP status:** `400 Bad Request`

## Description

Generic fallback for domain validation errors that don't have a more
specific problem type. These originate from business-rule checks in the
domain layer (`ValidationErrf`), not from HTTP-level parsing issues.

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/domain/validation",
  "title": "Invalid Domain Object",
  "status": 400,
  "detail": "canonical TKS version must be specified",
  "extensions": {
    "validation_error": "pod subnet 10.0.0.0/16 overlaps with service subnet 10.0.0.0/16"
  }
}
```

## Extensions

- **`validation_error`** (string, repeated) — each additional validation
  error beyond the first (which appears in `detail`).

## Client handling

- Show `detail` to the user.
- If extensions contain additional validation errors, show them all.
- Fix the input and retry.

## Related specific problem types

When the domain is sure *which* rule failed, it raises a specific typed
error instead of this generic fallback. See [`../domain/`](.) for the full
list (e.g., `provider-disabled`, `insufficient-role`).
