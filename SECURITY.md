# Security

## Current status

This is a zero-secret static prototype. It has no accounts, database, crawler, provider connection, billing, analytics, or forms. Do not paste confidential or regulated data into it.

## Implemented prototype controls

- Strict CSP and standard anti-sniffing/framing/referrer/permissions headers
- Noindex plus robots disallow
- No external data requests
- Pasted content remains in browser memory, is size-capped, and is never inserted into live HTML
- Exports are watermarked and CSV formula prefixes are neutralized
- Fixtures use reserved `.example` domains
- Simulation labels persist across views and exports

## Production baseline

- Server-enforced RBAC and workspace-scoped repositories; RLS as defense in depth
- Hashed scoped API keys, secure sessions, CSRF protection, rate limits, and audit logging
- Signed raw-body webhooks with replay protection and idempotent receipts
- SSRF-resistant fetch boundary: HTTP(S) only, DNS validation, private/reserved ranges blocked, every redirect rechecked, rebind defense, size/time/type/redirect caps, isolated egress, no cookies or internal credentials
- Treat pages and provider answers as hostile; strict schemas, prompt-injection boundaries, sanitized text rendering, no model-authorized tools
- Managed secrets, encryption, TLS, rotation, telemetry redaction, and least privilege
- Transactional usage reservation/settlement and duplicate-work prevention
- Minimal collection, documented subprocessors, configurable evidence retention, cascade deletion, encrypted backups, and tested restore
- Lockfile installs, pinned actions, secret/dependency scans, protected environments, and incident response

Production launch is blocked until tenant isolation, SSRF, webhook replay, billing idempotency, retention/deletion, and restore tests pass. Report suspected vulnerabilities privately to the repository owner.