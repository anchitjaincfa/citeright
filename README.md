# CiteRight

CiteRight is an evidence-first product prototype for understanding how AI answer engines describe, cite, compare, and price SaaS products.

> **Prototype status:** every company, engine profile, response, and metric in the deployed app is fictional and simulated. The app makes no live provider calls, collects no user data, and requires no secrets.

## What is shipped

- A responsive product dashboard with visibility, accuracy, and competitive metrics
- A deterministic audit configurator
- An evidence explorer with answer, citation, confidence, and verdict drill-down
- Competitive share-of-answer and prompt-gap views
- Evidence-linked recommendations and an explicitly labelled model illustration
- A 100-entry synthetic Pricing 100 leaderboard
- Watermarked CSV and JSON exports
- A browser-only HTML / robots.txt readiness analyzer
- REST, CLI, and MCP product specifications clearly marked not implemented
- Dark/light themes, mobile navigation, loading and empty states
- CI, tests, security headers, noindex, and zero-secret Vercel deployment

## Run

Node 20+:

```bash
npm install
npm run dev
npm test
npm run build
```

No environment variables are used.

## Product rules

1. Every metric is derived from the typed fixture dataset.
2. Simulated data stays visibly labelled in UI and exports.
3. API observations must never be presented as identical to consumer AI app results.
4. Every recommendation links to evidence and carries uncertainty.
5. No ranking, citation, or causal improvement is guaranteed.
6. Pasted content is analyzed only in the browser and is never persisted or shared.

Read [PRODUCT_PLAN.md](./PRODUCT_PLAN.md), [ARCHITECTURE.md](./ARCHITECTURE.md), [SECURITY.md](./SECURITY.md), and [docs/PHASE2.md](./docs/PHASE2.md).

## Deployment

The private GitHub repository is the source of truth. GitHub Actions type-checks, tests, and builds every push. Vercel builds from GitHub with no secrets.

Private and proprietary.