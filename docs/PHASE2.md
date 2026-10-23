# Phase 2: Production Foundation

Objective: replace simulated boundaries with one secure end-to-end monitoring path while keeping fixture mode for visual tests.

1. Add typed environments, preview isolation, telemetry, and feature flags.
2. Introduce Next.js, Postgres migrations, tenant-scoped repositories, backups, and restore guidance.
3. Implement authentication, workspaces, invitations, roles, and cross-tenant tests.
4. Add project, brand, competitor, page, prompt, run, evidence, citation, usage, and audit models.
5. Build an isolated SSRF-resistant page snapshot pipeline with immutable hashes and diffs.
6. Add versioned prompt management and one official provider behind a normalized contract.
7. Orchestrate idempotent durable runs with quotas, fan-out, retry, cancellation, dead letters, and reconciliation.
8. Replace selected fixtures with production-backed evidence and metrics whose denominators remain visible.
9. Implement the required /api/v1 subset with bearer auth, cursor paging, schemas, rate limits, trace IDs, and mutation idempotency.
10. Add repeated samples, a hand-labelled grading set, accuracy evaluation, alerts, export, and deletion.

Acceptance requires: role isolation, safe snapshots, one normalized official adapter, duplicate-safe billable work, durable completion, every metric linked to evidence, truthful partial/provider error states, clean security gates, operational preview/deploy/rollback, and implemented OpenAPI operations updated from `not-implemented` only after contract tests pass.