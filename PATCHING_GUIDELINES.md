# Patching guidelines

## Build and test baseline

| Command | Source | Status | Baseline / reason |
| --- | --- | --- | --- |
| `npm install` | `README.md` | read from repository (not run) | Needs package downloads. |
| `npm ci` | `.github/workflows/playwright.yml` | read from repository (not run) | CI installs dependencies; needs package downloads. |
| `npx playwright install --with-deps` | `.github/workflows/playwright.yml` | read from repository (not run) | CI installs browsers and system dependencies; needs downloads. |
| `npx playwright test` | `.github/workflows/playwright.yml` | read from repository (not run) | Requires dependencies, a browser and a configured remote environment. |

No build, lint, type-check or isolated unit-test command is defined (`package.json`: empty `scripts`; `.github/workflows/playwright.yml`). No test command can run offline in this checkout without installed dependencies. A clean integration run means the Playwright specs in `tests/api/` and `tests/web/` pass, with the setup project providing web authentication (`playwright.config.ts`, `tests/auth.setup.ts`). This has not been verified here. The CI job publishes a Playwright report even on failure (`.github/workflows/playwright.yml`).

A benign control is the existing `user settings are correct` test: with authorized sandbox access, it should still see `EDI Manager`, `CRONUS USA, Inc.` and teaching tips off (`tests/web/my-settings.spec.ts`). Do not put credentials or auth state in test reports or patches.

## Reproduce and fix

For a documentation exposure, reproduce by reading the tracked README and checking whether it discloses sandbox, account or endpoint identifiers; check `.gitignore` for `.env` and browser state exclusions (`README.md`, `.gitignore`). For a runtime issue, use a failing Playwright spec and its API response assertion or UI check, with non-sensitive data and an approved sandbox (`tests/api/`, `tests/web/`). A passing run against a remote sandbox is not proof that published identifiers are safe.

Make the smallest change in the affected README, setup, fixture or page object. Follow the existing Playwright fixture and page-object style (`README.md`, `tests/base.ts`, `tests/page-object-models/`). Add regression coverage beside the affected spec in `tests/api/` or `tests/web/` when behavior changes; avoid unrelated refactoring. Preserve fixture names, page-object method signatures and the request/response shapes in `tests/models/`. Preserve the existing API path and HTTP method contracts unless an approved fix requires a change (`tests/page-object-models/`). Keep the Chromium setup dependency and CI triggers intact (`playwright.config.ts`, `.github/workflows/playwright.yml`). No performance target is stated in the repository; one is UNKNOWN.

## Review boundary

A pull request should show the before/after reproduction without real credentials, the benign control, affected file references, test results or an explicit reason tests could not run, and any changes to CI artifacts or data written by tests (`tests/api/Create-SalesOrder.spec.ts`, `.github/workflows/playwright.yml`). Changes to authentication, authorization, data stores, deployment or secrets require owning-team review. Never include or request a real secret, including an OTP seed, token or browser state (`tests/auth.setup.ts`, `tests/page-object-models/api.pom.ts`, `.gitignore`).
