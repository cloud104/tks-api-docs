# Bad Request

**Problem type:** `tag:tks.sh,2026:tks-api/http/bad-request`
**HTTP status:** `400 Bad Request`

## Description

The request could not be understood or processed by the server because it
contains syntactically invalid data. Common causes include:

- Malformed JSON in the request body
- Invalid query parameter format (e.g., `page_size=abc` when an integer is expected)
- Invalid path parameter format (e.g., a malformed cluster ID)
- Required fields missing from the request body

See [RFC 9110 §15.5.1](https://datatracker.ietf.org/doc/html/rfc9110#name-400-bad-request)
for the generic definition.

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/http/bad-request",
  "title": "Invalid Request Body",
  "status": 400,
  "detail": "json: cannot unmarshal string into Go struct field",
  "help_url": "https://github.com/cloud104/tks-api-docs/blob/main/problems/http/bad-request.md"
}
```

## Client handling

- Show the `detail` field to the user — it usually identifies the specific
  field that failed parsing.
- Fix the request and retry.
- This is a client error; retrying without changes will produce the same result.

## Related problem types

- [`tag:tks.sh,2026:tks-api/domain/validation`](../domain/validation.md) —
  for domain-level validation failures (business rules, not JSON format).
- [`tag:tks.sh,2026:tks-api/http/unprocessable-content`](./unprocessable-content.md) —
  for semantically invalid payloads that parsed but failed validation.
