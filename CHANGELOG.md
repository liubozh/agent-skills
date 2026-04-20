# Changelog

All notable changes to this repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] — 2026-04-20

Initial public release.

### Added

- `skills/volcengine-tos/` — Volcengine TOS object storage skill (S3-compatible,
  language-neutral). Covers upload/download, presigned URLs, object key schema,
  server-side image processing (`x-tos-process`), and 5 deployment scenarios
  (public/private bucket × CDN). Includes a Python `StorageService` reference
  implementation and FastAPI integration examples.
- `skills/volcengine-dcdn/` — Volcengine DCDN/CDN skill. Type-A URL auth
  signature algorithm (MD5-based, language-neutral) with Python reference,
  origin configuration for private TOS buckets and HTTPS origins, cache-key
  guidance, and anti-hotlinking notes.
- Repository scaffolding: `README.md`, `AGENTS.md`, MIT `LICENSE`,
  `SECURITY.md`, this `CHANGELOG.md`, and a CI workflow that validates every
  skill with `skills-ref validate` on push and pull request.

[0.1.0]: https://github.com/liubozh/agent-skills/releases/tag/v0.1.0
