# CiteRight Product Plan

## Vision

CiteRight is the observability and accuracy layer for AI-assisted SaaS buying. It answers: Are buyer-facing answers accurate? Is the official pricing page cited? Which competitors and third-party sources shape the answer? What changed, and what evidence-backed action should a team take?

The durable wedge is factual pricing accuracy with inspectable evidence, not a vague promise of “AI ranking optimization.”

## Users and jobs

Primary users are growth/SEO leaders, product marketers, pricing teams, content leads, founders, and agencies. Their core jobs are detecting stale prices and plans, measuring citation visibility, preserving evidence, comparing competitors, separating signal from model randomness, prioritizing remediation, and producing executive reports.

## Product principles

- Evidence before scores: every metric reaches a prompt, answer, citation, canonical fact, and version.
- Separate observed, derived, customer-supplied, overridden, projected, and simulated data.
- Label exact provider, model, capture mode, locale, time, and limitations.
- Repeated samples and confidence bands are required for production alerts.
- Recommendations state evidence, impact, confidence, effort, and uncertainty.
- Human approval gates canonical facts and external content changes.
- Correlation is not causation.

## Complete feature map

### Foundation
Organizations, workspaces, brands, aliases, domains, pricing pages, competitors, locales, currencies, roles, invitations, audit logs, retention, export, and deletion.

### Canonical pricing fact graph
Plans, monthly/annual prices, seats, usage, credits, minimums, trials, free tiers, limits, entitlements, add-ons, discounts, regions, effective dates, source snippets, approval, confidence, snapshots, and diffs.

### Prompt intelligence
Buyer-intent templates; category, comparison, price, feature, security, objection, persona, region, language, and company-size variants; generation, import, tags, clustering, deduplication, priority, scheduling, and versioned control sets.

### Monitoring
Official provider adapters, exact capture metadata, repeated samples, schedules, manual runs, retries, provider throttles, costs, quotas, raw evidence, normalized citations, mentions, claims, and parser versions.

### Metrics
Exact-page and domain citation rate, mention rate, share of answer, first mention, prominence, competitive share, accuracy, freshness lag, unsupported claims, source diversity, consistency, volatility, coverage, and anomaly detection. Composite formulas remain visible.

### Evidence and workflows
Search, filters, side-by-side answers, highlighted claims, canonical diffs, source graphs, annotations, assignment, false-positive feedback, remediation status, share links, CSV/JSON/PDF, alerts, digests, Slack/Teams/webhooks, Jira/Linear/GitHub, and scheduled reports.

### Growth and platform
Pricing 100 methodology and correction flow, public report cards, REST API, scoped keys, outbound webhooks, CLI, read-only MCP, agency portfolios, white-labeling, SSO/SCIM, and privacy-safe benchmarks.

## Golden product journey

1. Enter a domain and confirm the detected pricing page.
2. Review extracted canonical facts.
3. Confirm competitors, markets, and generated prompts.
4. Run a repeated-sample baseline.
5. See a concrete mismatch with the source behind it.
6. Accept an evidence-linked fix, ship it, re-crawl, and re-run.
7. Compare before/after with uncertainty and an inconclusive state when appropriate.
8. Configure a digest or invite a teammate.

## Current prototype

The shipped prototype uses a fictional Northstar workspace and deterministic fixtures. It demonstrates overview, audit configuration, evidence, competition, remediation, Pricing 100, reports, developer specifications, preferences, and browser-only readiness analysis. It performs no network probe and collects no personal data.

## Phases

### Phase 0 — prototype (shipped)
Validate comprehension, workflow, provenance language, and visual design.

### Phase 1 — concierge validation
Interview 15–25 leaders; monitor fixed prompts for 10–15 design partners; hand-label roughly 200 answers; measure base error rate, judge precision/recall, run variance, actual cost, actions taken, and willingness to pay.

### Phase 2 — production wedge
Authentication, tenancy, approved canonical facts, safe crawler, two official grounded providers, durable jobs, repeated samples, accuracy/citation metrics, evidence explorer, weekly runs, email alerts, credits, hard caps, export, and deletion.

### Phase 3 — retention and teams
Remediation loop, model-change annotations, competitors, three roles, scoped REST API, Slack, share links, agency workspaces, and source intelligence.

### Phase 4 — experiments and distribution
Change annotations, holdouts, confidence intervals, recommendation outcomes, Pricing 100 with real methodology/legal review/opt-in corrections, CLI, MCP, and category benchmarks.

### Phase 5 — governance
SSO/SCIM, custom retention, residency, enterprise reporting, buyer simulations, and privacy-safe outcome learning.

## Monetization hypothesis

Free diagnostic; Starter $49–99/month; Growth $249–499; Agency $799–1,499; Enterprise custom. Meter monitored brands, prompts, providers, frequency, locales, samples, and retained history. Show costs and hard caps clearly.

## Defensibility

Longitudinal normalized evidence, a SaaS pricing ontology, buyer-intent/source graphs, experiment outcomes, privacy-safe category benchmarks, provenance reliability, and embedded remediation workflows.

## Risks

API/consumer mismatch, stochastic answers, unvalidated judges, pricing ambiguity, inference costs, provider terms, crawler SSRF, prompt injection, tenant leakage, duplicate billable work, alert fatigue, weak causal claims, privacy, and leaderboard disputes. Mitigations are explicit capture labels, repeated samples, gold sets, human review, quotas, official APIs, isolated fetch, schemas, RLS, idempotency, severity controls, retention, and correction processes.

## Success measures

Time to first useful finding, canonical facts approved, baseline completion, weekly reviewed findings, alert-to-evidence rate, actions and resolution time, 30/90-day retention, paid conversion, expansion, gross margin per probe, false-positive rate, and evidence completeness.

## Prototype acceptance

Zero secrets, responsive, accessible, 100 synthetic leaderboard entries, stable deterministic score, reserved fictional domains, visible simulation banner, watermarked exports, client-only paste analysis, no fake auth/billing/forms, and production interfaces marked “specified, not implemented.”