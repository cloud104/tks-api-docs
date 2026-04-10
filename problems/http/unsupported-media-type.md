# Unsupported Media Type

**Problem type:** `tag:tks.sh,2026:tks-api/http/unsupported-media-type`
**HTTP status:** `415 Unsupported Media Type`

## Description

The request's `Content-Type` header is not supported by the target endpoint.
TKS API expects `application/json` for request bodies and
`application/merge-patch+json` for PATCH operations.

See [RFC 9110 §15.5.16](https://datatracker.ietf.org/doc/html/rfc9110#name-415-unsupported-media-type).

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/http/unsupported-media-type",
  "title": "Unsupported Media Type",
  "status": 415
}
```

## Client handling

Set the correct `Content-Type` header and retry.
