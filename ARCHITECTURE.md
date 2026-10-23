# Architecture

## Status

The repository is a deterministic React/Vite static prototype. It does not call providers, crawl URLs, authenticate, charge, send alerts, or persist production data.

The current structure is intentionally small:

- `src/domain.ts`: typed fixtures, deterministic metrics, export, and safe paste analysis
- `src/App.tsx`: product workflows and views
- `src/styles.css`: responsive design system
- `openapi.yaml`: planned contract, not implemented

## Production target

```text
Browser -> Next.js on Vercel -> authorization + /api/v1
                              -> Postgres (tenant data and normalized results)
                              -> object storage (immutable raw evidence)
                              -> Redis (limits, locks, short cache)
                              -> Inngest (crawl, provider fan-out, retry, aggregate, alert)
Official AI provider APIs <- capability-aware adapters
Auth and Stripe -> signed idempotent webhooks
Sentry/logs/OpenTelemetry <- web and workflow runtimes
```

Long batches never run in Vercel request handlers.

## Core model

Identity: users, workspaces, members, invitations, API keys, audit events.

Configuration: projects, brands, aliases, competitors, pages, snapshots, query sets, prompts, provider configs, schedules, alert rules, destinations.

Monitoring: batches, items, attempts, answers, citations, brand/competitor mentions, metric snapshots, recommendations, alert events, deliveries.

Commercial: subscriptions, entitlements, usage reservations, ledger, webhook receipts, dead letters, feature flags.

Every tenant-owned record carries `workspace_id`. Evidence is immutable; corrections and new parsers create new versions.

## Provider boundary

A capability-aware `CitationProvider` returns exact provider/model, capture mode, request ID, time, answer, citations with offsets, usage, latency, raw evidence reference, adapter version, and typed errors. Adapters alone understand vendor payloads.

Use official, permitted APIs. Never imply an API response matches every consumer UI.

## Workflow

Authorize and validate; reserve usage transactionally; create deterministic items; fan out with workspace/provider limits; retry transient failures; store raw evidence; normalize answers/citations/mentions; calculate deterministic metrics; aggregate; evaluate alerts; deliver; settle actual usage; reconcile stalled work.

Delivery is at least once, so all job, webhook, billing, and mutation paths are idempotent.

## Metrics

Exact-page citation, domain citation, mention, prominence, share of citations/voice, prompt coverage, persistence, accuracy, freshness, volatility, and comparable-period change. Provider failure is never counted as “not cited.” Denominators and evidence remain visible.

## Deployment

GitHub is the source of truth. CI type-checks, tests, and builds. Vercel builds the private repo with zero variables today. Production adds managed secrets, isolated previews, protected migrations, smoke tests, feature flags, and rollback documentation.