# NEXT CHANGELOG

## Release v3.4.0

### Major Changes

### New Features and Improvements

- `DefaultTokenFactory::get_token_with_expiry` returns the table-scoped OAuth token
  the SDK uses for its streams, with its expiry, to authenticate Zerobus' other [API
  protocols](https://docs.databricks.com/aws/en/ingestion/zerobus-api-protocols)
  (REST, OpenTelemetry, MQTT, Kafka). Every call mints a new token. Like
  `schema::fetch_uc_read_token`, it takes a `SchemaFetchOptions` (a 30-second
  timeout by default), requires an `https` workspace URL, doesn't follow redirects,
  and rejects invalid input before sending anything.

### Bug Fixes

- `DefaultTokenFactory::get_token` now fails with a retryable `TokenFetchError` if the
  token endpoint doesn't respond within 30 seconds; it could previously wait forever.
  Stream creation is unaffected, since its recovery timeout already bounds the mint.
- `schema::fetch_uc_read_token` now fails with a retryable `TokenFetchError` when its
  timeout expires while the token response is being read. It previously failed with a
  non-retryable `InvalidUCTokenError`.

### Documentation

### Internal Changes

### Breaking Changes

### Deprecations

### API Changes

- Add `DefaultTokenFactory::get_token_with_expiry(workspace_url, table_name,
  client_id, client_secret, workspace_id, options: &SchemaFetchOptions)` and the
  `OAuthToken` struct (`access_token`, `expires_at`), whose `Debug` output redacts
  the access token.
