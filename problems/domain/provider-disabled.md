# Provider Disabled

**Problem type:** `tag:tks.sh,2026:tks-api/domain/provider-disabled`
**HTTP status:** `400 Bad Request`

## Description

The request attempted to use a provider (AWS, GCP, Docker, etc.) that
exists in the TKS catalog but is currently **disabled** for new cluster
creation. Disabled providers are shown in the providers admin page for
visibility but cannot be used to create new clusters.

A provider may be disabled because:

- Its CAPI provider implementation isn't ready yet
- It's been deprecated
- An operator has intentionally taken it offline

## Example response

```json
{
  "type": "tag:tks.sh,2026:tks-api/domain/provider-disabled",
  "title": "Provider Disabled",
  "status": 400,
  "detail": "provider 'aws' is disabled and cannot be used for new clusters",
  "extensions": {
    "provider": "aws"
  }
}
```

## Extensions

- **`provider`** (string) — the name of the disabled provider that was requested.

## Client handling

- Read the `provider` extension to identify which provider was rejected.
- Show the user a message that this provider isn't available.
- Offer the list of currently enabled providers as alternatives. The
  providers list endpoint (`GET /v1/providers`) returns only enabled
  providers by default.
