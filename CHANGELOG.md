## [1.0.3](https://github.com/WYRE-AI/node-unitrends/compare/v1.0.2...v1.0.3) (2026-08-25)


### Bug Fixes

* migrate to WYRE-AI org (npm scope, ghcr namespace, registry) ([#48](https://github.com/WYRE-AI/node-unitrends/issues/48)) ([17ea5d5](https://github.com/WYRE-AI/node-unitrends/commit/17ea5d511669d424509d4503ff475626d1c733a1))

## [1.0.2](https://github.com/WYRE-AI/node-unitrends/compare/v1.0.1...v1.0.2) (2026-06-22)


### Bug Fixes

* **tsconfig:** restore include/exclude globs ([#32](https://github.com/WYRE-AI/node-unitrends/issues/32)) ([662d015](https://github.com/WYRE-AI/node-unitrends/commit/662d015bc3598719b828d12ac322d652c03569d8))

## [1.0.1](https://github.com/WYRE-AI/node-unitrends/compare/v1.0.0...v1.0.1) (2026-05-20)


### Bug Fixes

* correct packaging exports so .cjs/.d.cts resolve ([#2](https://github.com/WYRE-AI/node-unitrends/issues/2)) ([c8adae9](https://github.com/WYRE-AI/node-unitrends/commit/c8adae9dd3ba71f790f0c0268364bc55a6ea2974))

# 1.0.0 (2026-05-01)


### Features

* initial SDK scaffold for Unitrends Backup REST API ([c45d0e3](https://github.com/WYRE-AI/node-unitrends/commit/c45d0e32be1f731f5c68485f6373a3659ba79175))

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Fixed

- Added `"type": "module"` so `tsup` emits files matching the `exports` map.

### Changed

- **Release workflow no longer persists a write-scoped git credential across `npm ci`.** The release job declares `contents: write`, which overrides this repo's read-only default workflow permission, so `actions/checkout`'s default persisted credential was write-scoped and lived in `.git/config` through dependency install, build and test — readable by any compromised dependency lifecycle script. `persist-credentials: false` is semantic-release's own documented GitHub Actions recipe; it authenticates its pushes from `GITHUB_TOKEN` directly and never needed the persisted credential. (CWE-250)

- Build target raised to `node22`; `@types/node` bumped to `^22`.

### Added

- CI workflow (`.github/workflows/ci.yml`) running lint, typecheck, build, and tests on pull requests and pushes (Node 22).
- `CODE_OF_CONDUCT.md` (Contributor Covenant).

## [0.1.0] - 2026-05-20

### Added

- Initial SDK scaffold for the Unitrends Backup REST API.
- Resources: appliances (MSP Console), assets, jobs (backups + history), recovery points, restores, replication queue, alerts, reports (success rate).
- Session-token auth with single-flight re-auth on 401.
- Self-signed TLS support (`verifyTls: false`).
- Page-based pagination with async iterator `listAll()`.
- Typed error hierarchy (`UnitrendsError`, `UnitrendsAuthenticationError`, `UnitrendsForbiddenError`, `UnitrendsNotFoundError`, `UnitrendsRateLimitError`, `UnitrendsServerError`).
- MSP Console safety: enforces `applianceId` on asset operations to prevent cross-appliance ID collisions.
