# Threat model (draft for owning team review)

## System and entry points

This repository is a Playwright integration test suite for D365 Business Central, not the Business Central service itself (`README.md`, `package.json`). It runs locally against a configured sandbox and in the `test` CI job (`playwright.config.ts`, `.github/workflows/playwright.yml`).

- CI starts on pushes and pull requests to `main` or `master` (`.github/workflows/playwright.yml`). Playwright discovers tests under `tests/`, with `tests/auth.setup.ts` as setup and the Chromium project depending on it (`playwright.config.ts`).
- Web setup logs in, handles a possible code prompt, and saves browser state (`tests/auth.setup.ts`). Web tests read settings and inspect extension links on the landing, sales order, customer, vendor and item pages (`tests/web/my-settings.spec.ts`, `tests/web/system-extensions.spec.ts`, `tests/page-object-models/*.pom.ts`).
- API tests annotate instance and extension versions and create then patch a sales order (`tests/api/versions.spec.ts`, `tests/api/Create-SalesOrder.spec.ts`). Fixtures authenticate before API use (`tests/base.ts`).
- Outbound API calls: token POST and GETs to `spsShipTos`, `spsCarriers`, `spsWMSShipments` (`tests/page-object-models/api.pom.ts`); GETs to `ediItems`, `EDIItemsItemRef` (`tests/page-object-models/items.api.pom.ts`); GETs to `companies` and `companies(id)/extensions` (`tests/page-object-models/ms-automation.api.pom.ts`); POST to `spsSalesOrders` and PATCH to `CusSalesHeader(id)` (`tests/page-object-models/salesorders.api.pom.ts`). These are test-client calls, not routes hosted here.
- No server route, queue consumer, scheduled job, or application CLI entry point is defined in the tracked files (`package.json`, `.github/workflows/playwright.yml`, `tests/`).

## Inputs and trust boundaries

- Local `.env` / process environment supplies the web URL, login name and password, optional OTP seed, API token URL, resource, grant type, client ID, client secret, endpoint and company ID (`README.md`, `playwright.config.ts`, `tests/auth.setup.ts`, `tests/page-object-models/api.pom.ts`). `tests/base.ts` also derives a management API URL from `API_ENDPOINT`. These values cross from the runner into browser navigation or outbound requests.
- The login flow enters `AAD_USERNAME`, `AAD_PASSWORD` and, if prompted, a code derived from `OTP_SECRET`. It writes cookies to `playwright/.auth/user.json`; the Chromium project reads that state (`tests/auth.setup.ts`, `playwright.config.ts`). The auth-state directory and `.env` are ignored by Git (`.gitignore`).
- The API fixture exchanges `API_CLIENT_ID` and `API_CLIENT_SECRET` for a bearer token and attaches it to outbound requests (`tests/page-object-models/api.pom.ts`, `tests/base.ts`). Authorization of those requests is enforced by the remote service, not by this repository. The web tests expect the `EDI Manager` role and `CRONUS USA, Inc.` company (`tests/web/my-settings.spec.ts`).
- Test data supplies sales order fields and an order ID for POST/PATCH (`tests/api/Create-SalesOrder.spec.ts`); helper arguments become OData filters for customer, carrier and shipment lookups (`tests/page-object-models/api.pom.ts`). Remote response bodies supply company IDs, extension versions, sales order IDs and settings used in assertions or follow-up calls (`tests/page-object-models/ms-automation.api.pom.ts`, `tests/page-object-models/salesorders.api.pom.ts`, `tests/page-object-models/my-settings.pom.ts`). Treat remote responses and configuration as untrusted across this boundary.
- Pull-request content can change tests and CI-executed code (`.github/workflows/playwright.yml`). Whether CI provides credentials to these runs is UNKNOWN.

## Assets and known weakness

Assets include the sandbox's customers, items, shipments and sales orders; extension and company metadata; the `EDI Manager` role; the API bearer token; browser auth state; and credentials named `AAD_PASSWORD`, `OTP_SECRET`, `API_CLIENT_ID`, `API_CLIENT_SECRET` (`tests/`, `README.md`, `playwright.config.ts`).

The following is from an assessment and has not all been confirmed live:

- **Medium — Public sandbox and interactive-account identifiers plus automated MFA code handling.** `README.md` (environment example), `tests/auth.setup.ts` (OTP flow): an unauthenticated external reader can learn identifiers for a sandbox and login account; the script can generate a code when an OTP seed is configured. The README contains credential placeholders, not credential values; `.env` and browser auth state are ignored (`README.md`, `.gitignore`).

## Scope and assumptions

- The Business Central service, identity provider, and deployed extension code are outside this repository (`README.md`, `tests/page-object-models/`). Their server-side authorization and data retention are UNKNOWN.
- Whether the documented sandbox and account are still active, whether an OTP seed is ever provisioned, and whether the test runner receives secrets are UNKNOWN.
- There are no assessment attack paths listed for this repository. Whether other weaknesses exist is UNKNOWN.
