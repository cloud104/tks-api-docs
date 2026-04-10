# Method Not Allowed

**Problem type:** `tag:tks.sh,2026:tks-api/http/method-not-allowed`
**HTTP status:** `405 Method Not Allowed`

## Description

The HTTP method used is not supported for the target resource. For example,
`POST` to a read-only endpoint.

See [RFC 9110 §15.5.6](https://datatracker.ietf.org/doc/html/rfc9110#name-405-method-not-allowed).

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/http/method-not-allowed",
  "title": "Method Not Allowed",
  "status": 405
}
```

## Client handling

Use one of the allowed methods listed in the response's `Allow` header.
This is usually a client bug — fix the request.
