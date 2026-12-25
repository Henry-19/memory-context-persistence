# Multi-Conversation Shared Log Schema (`.agent/SHARED_LOG.md`)

Use `.agent/SHARED_LOG.md` as the single cross-conversation coordination ledger whenever multiple conversations work on the same repository concurrently or sequentially.

```markdown
# Project Shared Log

> Read at conversation start and before editing shared files. Update surgically—never overwrite another active conversation's `IN_PROGRESS` claim.

## 1. Active Conversation Claims

| Conv ID | Scope / Files Owned | Started | Status |
| :--- | :--- | :--- | :--- |
| `Conv-a1b2` | `src/app/api/billing/*`, `prisma/schema.prisma` | `2026-12-25 23:10` | `IN_PROGRESS` |
| `Conv-c3d4` | `src/components/landing/*` | `2026-12-25 23:12` | `DONE` |

- **Collision Rule:** Never edit a file currently marked `IN_PROGRESS` by another active `Conv ID`. Work on disjoint modules or ask the user to confirm handoff first.

## 2. Cross-Conversation Change & Test Timeline

- `[2026-12-25 23:15] [Conv-c3d4]` **Changed:** `src/components/landing/Hero.tsx` | **Contracts/Env:** none | **Tests:** `npm run build` PASS, `375px` mobile PASS | **Next:** `Conv-a1b2` to wire `/api/checkout` CTA.
- `[2026-12-25 23:25] [Conv-a1b2]` **Changed:** `prisma/schema.prisma`, `src/app/api/billing/route.ts` | **Contracts/Env:** Added `STRIPE_WEBHOOK_SECRET` to `.env.example`, port `3000` | **Tests:** `vitest` 14/14 PASS.

## 3. Creative Product & UX Improvement Backlog

| ID | Tier | Idea & Expected Lift | Effort | Source Conv | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `IDEA-01` | `Quick-Win` | Add instant price calculator preview in Hero to boost above-the-fold clarity | `Low (1h)` | `Conv-c3d4` | `PROPOSED` |
| `IDEA-02` | `Multiplier` | Save user cart/draft across login via anonymous session token | `Med (3h)` | `Conv-a1b2` | `APPROVED` |
| `IDEA-03` | `Strategic` | Export teacher 5512 lesson plans directly to editable 16:9 `.pptx` | `High (1d)` | `Conv-c3d4` | `IMPLEMENTED` |
```
