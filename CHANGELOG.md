# Changelog

## [2.1.1](https://github.com/Mifiel/java-api-client/compare/v2.1.0...v2.1.1) (2026-12-03)


### Bug Fixes

* PATCH document updates and drop listing ([#26](https://github.com/Mifiel/java-api-client/issues/26)) ([97d2bdc](https://github.com/Mifiel/java-api-client/commit/97d2bdc5f8afce4d9c89c8c9f193c9a63fbba4b8))
* update documents with PATCH ([97d2bdc](https://github.com/Mifiel/java-api-client/commit/97d2bdc5f8afce4d9c89c8c9f193c9a63fbba4b8))


### Documentation

* correct tag signing note in RELEASING ([#36](https://github.com/Mifiel/java-api-client/issues/36)) ([915869e](https://github.com/Mifiel/java-api-client/commit/915869e9c9309513a3736a98969497e41e014e7f))

## v2.1.0 - 2026-10-11

- Add account-level webhook subscriptions, including queued or instant triggering.
- Slim the README to installation and client setup. The API reference stays at docs.mifiel.com.

## v2.0.0 - 2026-08-21

### Breaking changes

- Default API host changed from `https://www.mifiel.com` to `https://app.mifiel.com`.
- Sandbox documentation and examples now use `https://app-sandbox.mifiel.com` instead of `https://sandbox.mifiel.com`.

### Features

- Send a standardized `User-Agent` on API requests, e.g. `JAVA/17.0.9 mifiel-api-client/2.0.0 httpclient/4.5.2 (Linux/6.8.0)`.

### Migration

```java
import com.mifiel.api.ApiClient;

ApiClient apiClient = new ApiClient(appId, appSecret);
// Production requests now go to https://app.mifiel.com/api/v1/...

// Sandbox
apiClient.setUrl("https://app-sandbox.mifiel.com");
```

If you previously set a legacy host explicitly, update it or remove the override to use the new default.
