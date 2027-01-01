# Changelog

All notable changes to this project are documented in this file.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning: [SemVer](https://semver.org/).

## [Unreleased]

### Security
- Lock file only: nesbot/carbon 3.17.0, monolog 3.14.0 and guzzle 8.8.1, after published advisories.

### Changed
- Dependency updates (Dependabot): phpstan.

## [0.9.9-beta] — 2026-11-24

### Changed
- Dependency updates (Dependabot): guzzle, phpstan, ramsey/uuid.

## [0.9.8-beta] — 2026-11-13

### Changed
- Dated headings for 0.9.5, 0.9.6 and 0.9.7-beta in this file.
- Dependency updates (Dependabot): phpstan.

## [0.9.7-beta] — 2026-10-29

### Added
- **Container image on ghcr.io** — `Dockerfile` (php:8.3-cli-alpine, no-dev vendor from the
  lockfile, unprivileged, healthchecked) runs the reference server
  `examples/complete_a2a_server.php`; `.github/workflows/publish-image.yml` builds it, smoke-tests
  the agent card + JSON-RPC `ping`, and pushes `ghcr.io/andreibesleaga/a2a-php` on `v*` tags, on
  `main` pushes touching the image inputs, or by manual dispatch. Packagist remains the canonical
  distribution of the library (GitHub Packages has no Composer registry).

### Fixed
- `tasks/resubscribe` no longer sends a JSON body after the SSE close event
  (`TaskResubscribeHandler`); tests added.

### Changed
- Docs: audit of 29 Oct 2026 corrected the install command, API reference and HTTPS notes, and added library usage, diagrams, CI/releases notes and `AGENTS.md`;
  root documents moved under `docs/`, the HTTPS summary merged into the HTTPS guide, the Pages
  landing page replaced; an unverifiable contact line and a "first in PHP" claim removed;
  `coverage/` ignored.
- Official A2A TCK pin moved from `0.3.0.beta5` to `0.3.0.beta6` (`docs/tck-upgrade.md`).
- Dependency updates (Dependabot): guzzle, phpstan, monolog, ramsey/uuid, docker actions.

## [0.9.6-beta] — 2026-09-10

### Added
- `llms.txt` (llmstxt.org) for AI-agent consumers.

### Changed
- Dependency updates (Dependabot): guzzle, phpstan, monolog, ramsey/uuid, php_codesniffer,
  actions/checkout.

## [0.9.5-beta] — 2026-06-10

### Added
- Push notification webhook **delivery** (A2A v0.3.0 §9.5): task snapshots
  are POSTed to the configured webhook with `X-A2A-Notification-Token` and
  `Authorization` headers on task state changes.
- Opt-in `A2A_WEBHOOK_ALLOWLIST` env var (comma-separated hostnames) as an
  SSRF guard for stored webhook configs; unset preserves prior behavior.
- `A2A\Notifications\PushNotifier` service and
  `A2A\Utils\HttpClient::postNotification()`.
- `src/Handlers/v030/` request-handler architecture with `HandlerRegistry`
  (public `A2AProtocol_v030` API unchanged).
- CI (GitHub Actions): PHP 8.2/8.3/8.4 matrix running lint, PSR-12,
  PHPStan level 8, `composer audit`, PHPUnit, plus the official A2A TCK
  pinned at `0.3.0.beta5`.
- Release workflow attaching a CycloneDX SBOM to GitHub releases.
- 58 new tests: webhook delivery (unit, protocol, e2e), JSON-RPC
  negative-envelope corpus, A2A §5.1 message-field validation, handler
  registry, and an end-to-end suite that boots the real reference server
  plus a webhook receiver.
- Governance: `SECURITY.md`, `CONTRIBUTING.md`, `CHANGELOG.md`,
  Dependabot config, ADRs (`docs/adr/`), `docs/tck-upgrade.md`,
  `docs/UPGRADE-1.0.md`.
- `roave/security-advisories` (require-dev) to fail installs with
  known-CVE dependencies.

### Fixed
- Messages missing required fields (`messageId`, `role`, `parts`) are now
  rejected with JSON-RPC `-32602` and never leak PHP warnings into the
  HTTP response body (TCK `test_missing_required_message_fields`).
- `A2A\Exceptions\{TaskNotCancelable,PushNotificationNotSupported,
  UnsupportedOperation,ContentTypeNotSupported,InvalidAgentResponse}Exception`
  could never be autoloaded (all five classes lived in one
  `A2ASpecificErrors.php` file that PSR-4 cannot map); each class now has
  its own file.
- `examples/compliant_server.php` referenced a non-existent
  `examples/vendor/autoload.php`.
- Example servers no longer emit PHP warnings into protocol output
  (`display_errors=0`).

### Changed
- `composer.json`: `php` constraint corrected from `^8.0` to `^8.2`
  (the `illuminate/* ^12` dependencies already required PHP 8.2+, so
  8.0/8.1 installs could never resolve).
- `grpc/grpc` moved from `require` to `suggest`: `A2A\Client\GrpcClient`
  is an explicit stub and the package forced an unused PECL-extension
  dependency on every consumer.
- Codebase formatted to PSR-12 (`phpcs.xml.dist`); PHPStan level 8
  enforced with a ratchet baseline.

### Compliance
- Official `a2a-tck@0.3.0.beta5`: **all categories pass** (mandatory 32,
  capability 39, quality 14, features 15; capability honesty "excellent").
  Note: the previously advertised 66/66 figure was measured against an
  older TCK snapshot; the kit has since grown (e.g. webhook delivery
  tests), and this release passes the enlarged suite in full.

Earlier tags (v0.1.0-beta, 2025-07-10 … v0.9.0-beta, 2025-10-07) predate this file; see the
GitHub releases.

[Unreleased]: https://github.com/andreibesleaga/a2a-php/compare/v0.9.9-beta...HEAD
[0.9.9-beta]: https://github.com/andreibesleaga/a2a-php/compare/v0.9.8-beta...v0.9.9-beta
[0.9.8-beta]: https://github.com/andreibesleaga/a2a-php/compare/v0.9.7-beta...v0.9.8-beta
[0.9.7-beta]: https://github.com/andreibesleaga/a2a-php/compare/v0.9.6-beta...v0.9.7-beta
[0.9.6-beta]: https://github.com/andreibesleaga/a2a-php/compare/v0.9.5-beta...v0.9.6-beta
[0.9.5-beta]: https://github.com/andreibesleaga/a2a-php/compare/v0.9.0-beta...v0.9.5-beta
