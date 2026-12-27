# Salescrow Phase 1 — Technical Design

**Status:** Draft, pending approval · **Last updated:** 2026-12-27
**Parent doc:** `docs/PRD-salescrow.md` (Part 2, Phase 1 of the Timeline Considerations phasing)

## Intent & why

The PRD is approved. This doc exists because the PRD is a product spec, not an engineering one — it doesn't pick a stack, a repo layout, or the exact slice of Phase 1 to build first. The repo is currently empty (a README and the PRD). This is the design for the smallest real thing that proves the PRD's Goal 1: a merchant goes from "I have one product" to a published, checkout-ready, SEO-tagged funnel in under 15 minutes, with AI generating the first draft.

## Goals (for this slice)

1. One merchant can sign up, enter a single product, get an AI-generated funnel draft, edit/approve it, and publish it live — end to end, no manual steps skipped.
2. The published page is server-rendered, passes structured-data validation, and is built to hit the PRD's Core Web Vitals target by default.
3. **The PRD's P0 AI-search-visibility (GEO) requirements ship in this slice, not later** — answer-first content structure, entity-consistency pre-publish check, AI-crawler-aware `robots.txt`, and `llms.txt` publication. These were marked Must-Have in the approved PRD and are static/templated work, not iterative systems — leaving them out would quietly drop an approved P0, not defer a nice-to-have.
4. A real payment goes through Stripe and a digital product is delivered automatically on success, with the buyer getting the download link both on the confirmation page and by email.
5. Per-step numbers (views, checkout starts, purchases) are visible to the merchant.
6. The codebase is a sane place to add Phase 2 (order bumps, pixels, remarketing) without a rewrite.

## Non-goals (for this slice — not forever, see PRD phasing)

- Order bumps, upsells, downsells (Phase 2).
- Ad pixels, retargeting audiences, abandoned-checkout email (Phase 2).
- AI Growth Copilot / A/B testing (Phase 3).
- Physical-product shipping/stock logic (Phase 2 — this slice is digital-product-only to keep the vertical slice small).
- AI-generated imagery, product-URL import, any payment rail beyond Stripe (explicitly deferred — see Decisions below).
- Multi-tenant *polish* — team roles, multi-seat accounts, custom domains, agency/multi-client workspaces. Real per-merchant signup/login/data-isolation is in scope (see Decisions); these extras are not.
- Multiple products per merchant account in this slice — one funnel per merchant is enough to prove the loop; supporting several funnels per account is trivial to add later and isn't worth building now.

## Anti-goals

- Building a general multi-product storefront. If the data model or UI quietly grows a "browse all products" affordance, that's scope drift away from the PRD's entire thesis and should stop.
- Any step in the merchant flow that a non-technical person can't get through without docs or support.

## Constraints

- Solo/small-team build — the stack should minimize moving parts, not maximize "correct" architecture for a team of twenty.
- SEO requirements (SSR, structured data, Core Web Vitals) rule out a client-only SPA for the published funnel page.
- AI generation needs server-side calls to an LLM provider with the key never exposed to the browser.
- Must not block on unresolved PRD legal/compliance questions (AI-copy substantiation, data residency) — this slice avoids them by keeping AI copy grounded only in merchant-supplied text and not handling any regulated product category specially.

## Approaches considered

**A — Single Next.js (TypeScript) app, monolith.** Server-rendered funnel pages and the merchant dashboard in one codebase, one deploy. Postgres + Prisma, S3-compatible storage, Resend for email, Stripe for payments, Vercel for hosting.
*Trade-off:* least infrastructure, fastest to a working vertical slice, SSR solves SEO requirements directly. Weakest at large scale/high AI-compute isolation, but that's a Phase 3+ problem, not now.

**B — Separate API service (Node/Express or Python/FastAPI) + separate frontend SPA.** Backend owns AI calls, payments, data; frontend is a separate deployable.
*Trade-off:* cleaner separation if the team grows, but doubles the deploy/infra surface and loses Next.js's built-in SSR story for the published page — would need a second rendering solution just for that. No benefit at this size.

**C — No-code/low-code builder (e.g., Bubble) as the MVP shell.** Fastest possible UI assembly.
*Trade-off:* fundamentally caps the "AI generates and keeps optimizing your funnel" story, which is the product's whole differentiator — not just slower to extend, actively wrong for what Salescrow needs to become.

**Chosen: A.** Rationale above; also matches what the user handed over as "make the call" rather than a stack preference they stated.

## Decisions (from the brainstorming conversation)

- **Payment rails:** Stripe only for v1 (user's explicit choice — global cards first, local rails deferred).
- **AI scope:** text + layout generation only; no AI-generated/enhanced imagery in this slice. Merchant uploads their own product photos.
- **Product input:** manual form only. No URL-scraping import in this slice (sidesteps the PRD's open ToS/legal question entirely for now).
- **AI provider:** called behind a small internal interface (`generateFunnelDraft(input): FunnelDraft`) so the underlying model/provider can change without touching callers. Model choice itself (e.g., which Claude model) is an implementation detail, not a product decision — builder's call, documented in code.
- **Hosting:** Vercel.
- **Product type covered in this slice:** digital products only (download link delivery). Physical-product shipping/stock logic is explicitly Phase 2 per the PRD's own phasing — including it here would roughly double this slice's scope for a secondary path.
- **Auth/tenancy (user's explicit choice):** real merchant signup and login with per-merchant data isolation, built now — not a seeded demo account. This is the real product from day one. Team roles, multi-seat accounts, and agency workspaces still wait for later phases (see Non-goals); basic account creation and login do not.

## Builder-check settlements (my calls, flagged per the brainstorming process)

- **SEO/CWV verification in this slice:** automate structured-data (JSON-LD) validation as a pre-publish gate — it's cheap, deterministic, and needs no external API. Treat Core Web Vitals as "designed in via the SSR template, spot-checked manually for this slice"; full automated CWV monitoring on every publish (e.g., a PageSpeed Insights call) is Phase 2 polish, not blocking.
- **AI draft generation flow:** synchronous request with a loading state and a retry-on-failure button — not a background job queue. At one-generation-at-a-time, low-concurrency scale, a queue is infra this slice doesn't need; revisit if generation latency or volume makes it necessary.
- **Digital delivery:** confirmation-page signed download link *and* an emailed copy (Resend is already in the stack) — covers the buyer losing the confirmation page, at near-zero added scope.

## What's left to the builder

- Exact Postgres schema (tables for merchants, funnels, products, orders, funnel-step events).
- Exact AI prompt design for the funnel-draft generator, and where the "no invented claims" grounding check (PRD requirement) is enforced — recommend a deterministic post-generation validator, not just prompt instructions.
- Specific UI component approach (e.g., Tailwind + a headless component set) for the dashboard/editor — no strong product requirement either way.
- Structured-data (JSON-LD) template details for Product/Offer/FAQ/Review schema, and the `robots.txt`/`llms.txt` generation templates.
- Exact routing/slug scheme for published funnels on the Salescrow subdomain.
- Test strategy and CI setup.

## Open items carried forward (not blocking this slice, but real)

- Everything else still listed in the PRD's own Open Questions section (monetization model, AI cost ceiling, default AI-crawler access policy, build-vs-partner on AI visibility tracking) applies to later phases, not this one, and doesn't need an answer to start building Phase 1.
