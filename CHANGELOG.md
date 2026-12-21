# Changelog

All notable changes to this project are documented here.

## 2.2.0

### Added
- New endpoints across messenger services (facebook, instagram, telegram, tiktok,
  viber-chatbot, whatsapp, live-chat): **flow builder** (`createFlow`, `getFlow`,
  `updateFlow`, `getFlowSchema`, `getFlowBlockSchema`, `createVariable`) and
  **campaign** methods (`getCampaigns`, `filterCampaigns`, `estimateCampaign`).
- **sms**: `sendSmsTransactional`, `checkSmsBalanceForCampaign`,
  `getSmsBlacklistByNumbers`, `getSmsCampaignsByPhone`.
- **viber**: `getViberTemplates` and A/B-test methods (`getViberAbTest`,
  `getViberAbTestByCampaign`, `setViberAbTestWinner`).
- **bulk-email**: `getUserInfo`.
- The operation map now covers **876 operations** across all 20 services.

## 2.1.0

### Added
- **`webhook` service** — manage SendPulse webhooks:
  `client.webhook.webhooks.getWebhooks()`, `getWebhookById({"webhook": ID})`,
  `createWebhook({...})`, `updateWebhook`, `deleteWebhook`, plus `testWebhook`,
  `getWebhookLogs`, `retryWebhookDelivery`, secret/status/event helpers.

### Changed
- Regenerated `a360` and `bulk-email` operation maps from the latest OpenAPI specs.

## 2.0.1

### Added
- `HttpxClient` now accepts a `proxy` argument for use behind forward proxies /
  firewalls: `Client(..., http_client=HttpxClient(proxy="http://proxy:8080"))`.

### Fixed
- Regression test covering body preservation on the 401 retry.

## 2.0.0

Complete rewrite as a **thin client**. This is a breaking change.

### Changed
- **Import name is now `sendpulse`** (was `pysendpulse`). The PyPI distribution
  stays `pysendpulse` (`pip install pysendpulse`).
- New calling convention — a **chained surface** backed by a generated operation
  map: `client.crm.deals.getDeal({"dealId": 5})`. One dict argument per call;
  path/query params routed automatically, everything else sent as the JSON body.
- Raw HTTP verbs available for any endpoint: `client.get/post/put/patch/delete`,
  `client.request(...)`, `client.send(Request(...))`.
- Responses are returned as decoded JSON (`dict` or `list`).
- Typed exception hierarchy under `sendpulse.SendPulseError`: `AuthException`
  (401/403), `RateLimitException` (429), `ApiException` (other 4xx/5xx),
  `NetworkException`, `ProtocolException`.
- OAuth 2.0 with automatic token caching and one-shot refresh on `401`; API-key
  auth; swappable HTTP client (`httpx` by default) and token storage.
- Requires Python ≥ 3.11. Single runtime dependency: `httpx`.

### Added
- IDE autocomplete via generated `sendpulse/stubs.pyi` (chain + method names, with
  each operation's route and parameters in its docstring).
- `llms.txt` — machine-readable endpoint catalog for AI coding assistants.
- mypy strict, ruff, and a full pytest suite.

### Removed
- The old `pysendpulse` single-module client and its API.
