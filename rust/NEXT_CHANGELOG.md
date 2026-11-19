# NEXT CHANGELOG

## Release v3.4.0

### Major Changes

### New Features and Improvements

- Added `UnaryClientBuilder::personal_access_token(token)` (Private Preview,
  `pat-auth` feature), the unary counterpart of
  `StreamBuilder::personal_access_token`. It is a shortcut for passing a
  `PatHeadersProvider` to `.headers_provider()`.

### Bug Fixes

### Documentation

### Internal Changes

- Added integration tests for the unary client against the mock server, which
  now scripts `InsertRecords` replies and records each call. They cover the
  request body and headers, client-side validation, retries and their backoff,
  authentication and headers provider failures, timeouts, connection sharing,
  reconnects, HTTP/2 keepalive through a black-holing proxy, and concurrent
  calls from many tasks and OS threads.
- Added live tests for the unary client against a real Zerobus server. Like
  the Java and TypeScript integration tests, they run only when the
  connection environment variables are set, including under `make test`.

### Breaking Changes

### Deprecations

### API Changes

- Added `UnaryClientBuilder::personal_access_token` (behind `pat-auth`). A rejected token
  fails the call without a retry (Private Preview).
- Added `ZerobusSdkBuilder::unary_keepalive()` behind the `testing` feature, for
  tests that need a dead unary connection detected quickly. Production unary
  clients always use a 30 s keepalive interval and a 10 s timeout.
