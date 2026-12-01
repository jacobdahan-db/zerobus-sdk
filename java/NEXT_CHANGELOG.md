# NEXT CHANGELOG

## Release v1.10.0

### Major Changes

- This version requires a `libzerobus_jni` built from the same release, even if
  you don't use `getToken()`. If you load the library from `java.library.path`,
  rebuild it before upgrading: the SDK tries that path first and fails to load an
  older library instead of falling back to the bundled one.

### New Features and Improvements

- `ZerobusSdk.getToken()` returns the table-scoped OAuth token the SDK uses for its
  streams, with its expiry, to authenticate Zerobus' other [API
  protocols](https://docs.databricks.com/aws/en/ingestion/zerobus-api-protocols)
  (REST, OpenTelemetry, MQTT, Kafka). Every call mints a new token.

### Bug Fixes

### Documentation

### Internal Changes

- Bumped the native JNI ABI version to 4 for the new `nativeGetToken` method.
  Release a `jni/v*` build from this source before the Java release, and rebuild
  any laptop-built macOS dylibs that `release-java.yml` imports through
  `macos-binaries-release`.

### Breaking Changes

### Deprecations

### API Changes

- Add static `ZerobusSdk.getToken(String workspaceUrl, String tableName, String clientId,
  String clientSecret, String workspaceId)` and the `OAuthToken` class
  (`getAccessToken()`, `getExpiresAt()`), whose `toString()` redacts the access token.
