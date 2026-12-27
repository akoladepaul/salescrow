# Salescrow Phase 1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A real merchant can sign up, enter one digital product, get an AI-generated funnel draft, edit and approve it, publish it live on a Salescrow subdomain with SEO/GEO built in, and sell it through Stripe with automatic delivery and per-step analytics.

**Architecture:** One Next.js (App Router, TypeScript) monolith. Postgres via Prisma holds merchants, funnels, products, blocks, orders, and events. Server Actions/Route Handlers do auth, AI generation, validation, publish, checkout, and webhooks. Published funnels render via SSR at `{slug}.ROOT_DOMAIN`, resolved by middleware.

**Tech Stack:** Next.js 14 (App Router) + TypeScript, Postgres + Prisma, Auth.js (Credentials provider + Prisma adapter) + bcrypt, Vitest + @testing-library/react, @dnd-kit (drag-reorder), Stripe SDK, Resend SDK, AWS S3 SDK (presigned URLs, S3-compatible), Vercel hosting.

**Spec:** `docs/superpowers/specs/2026-12-27-salescrow-phase1-design.md` (and its parent, `docs/PRD-salescrow.md`, Part 2) — read both; this plan argues from them and does not repeat their reasoning.

## Global Constraints

- Payment rails: Stripe only. No other processor in this slice.
- AI scope: text + layout generation only. No AI-generated/enhanced imagery.
- Product input: manual form only. No URL-scraping import.
- Product type: digital products only (download delivery). No physical-goods shipping/stock logic.
- Tenancy: real per-merchant signup/login with data isolation, built now. One funnel per merchant account in this slice. No team roles, multi-seat, custom domains, or agency workspaces.
- AI draft generation target: under 60 seconds; synchronous request with a retry button, no job queue.
- No invented claims: AI-generated copy must be grounded only in merchant-supplied input, enforced by a deterministic post-generation validator, not prompt instructions alone.
- SEO/GEO (all P0, ship in this slice): title/meta/OG/canonical tags; Product/Offer/FAQ/Review JSON-LD; automated structured-data validation as a pre-publish gate (deterministic, no external API call); answer-first content (one direct-answer block under the H1, at least 3 question-phrased H2/H3 headers); entity-consistency pre-publish check (name/brand/price must match exactly across visible text, schema, and metadata); AI-crawler-aware `robots.txt` (named directives for GPTBot, Google-Extended, PerplexityBot, ClaudeBot, Applebot-Extended, CCBot, Bytespider, Amazonbot; default allow; per-bot merchant toggle); `llms.txt` publication (valid markdown, regenerated on content change, labeled in-product as best-effort/not a confirmed standard).
- Core Web Vitals (LCP < 2.5s, CLS < 0.1, INP < 200ms): designed in via the SSR template for this slice; no automated per-publish CWV check yet.
- Digital delivery: signed, time-limited download link shown on the confirmation page *and* emailed via Resend.
- Out of scope entirely in this slice: order bumps/upsells/downsells, ad pixels, retargeting audiences, abandoned-checkout email, AI Growth Copilot/A-B testing (all later phases per the PRD's own phasing).
- No step in the merchant flow may require docs or support to get through (anti-goal from the design doc).

## Review Focus

1. **Cross-merchant ID access (IDOR):** every funnel/block/product mutation and the publish/checkout endpoints must verify the authenticated merchant owns the resource by ID, not just that *a* valid session exists — a missing check lets merchant A edit or publish merchant B's funnel by guessing an ID. Owned by Task 9.
2. **Duplicate Stripe webhook delivery:** Stripe retries webhooks on timeout; without an idempotency check, a replayed `checkout.session.completed` event double-sends the delivery email and double-counts a PURCHASE event. Owned by Task 17.
3. **Slug collisions with existing funnels or reserved app paths** (`api`, `dashboard`, `f`, `login`, `signup`): an unchecked generated or merchant-chosen slug can break routing for an existing funnel or shadow the app itself. Owned by Task 5.
4. **Vague publish failures:** when entity-consistency, structured-data, or answer-first validation fails, a non-technical merchant needs a specific, actionable error (which field, which block) — a generic "publish failed" leaves them stuck with no path forward. Owned by Task 16.
5. **Missing or placeholder product image:** a merchant can publish with zero images uploaded; the public page, OG tags, and Product schema must degrade gracefully rather than render broken markup or fail structured-data validation in a confusing way. Owned by Task 12.

---

## File Structure

```
prisma/
  schema.prisma
src/
  lib/
    prisma.ts                  # Prisma client singleton
    auth.ts                    # Auth.js config
    ai/
      funnelDraft.ts            # generateFunnelDraft() interface + provider call
      groundingValidator.ts     # no-invented-claims check
    validation/
      entityConsistency.ts
      structuredData.ts         # JSON-LD builder + validator
      answerFirst.ts
    seo/
      robotsTxt.ts
      llmsTxt.ts
    slug.ts                     # slug generation + collision/reserved-word check
    storage.ts                  # S3 presigned upload/download URLs
    stripeClient.ts
    resendClient.ts
    events.ts                   # FunnelEvent recording helper
  middleware.ts                  # subdomain -> /f/[slug] rewrite
  app/
    (auth)/signup/page.tsx
    (auth)/login/page.tsx
    api/
      auth/[...nextauth]/route.ts
      signup/route.ts
      funnels/route.ts                      # POST create funnel+product
      funnels/[funnelId]/draft/route.ts      # POST generate AI draft
      funnels/[funnelId]/blocks/route.ts     # GET list / POST create
      funnels/[funnelId]/blocks/[blockId]/route.ts  # PATCH / DELETE
      funnels/[funnelId]/blocks/reorder/route.ts    # POST reorder
      funnels/[funnelId]/publish/route.ts     # POST publish
      funnels/[funnelId]/analytics/route.ts   # GET event counts
      checkout/route.ts                       # POST create Stripe session
      webhooks/stripe/route.ts
      downloads/[token]/route.ts              # GET signed download
    dashboard/page.tsx
    dashboard/new/page.tsx                    # product entry form
    dashboard/editor/page.tsx                 # block editor
    f/[slug]/page.tsx                         # public funnel landing page
    f/[slug]/thank-you/page.tsx
    f/[slug]/robots.txt/route.ts
    f/[slug]/llms.txt/route.ts
  components/
    editor/BlockList.tsx
    editor/BlockEditorForm.tsx
    editor/PreviewToggle.tsx
    funnel/BlockRenderer.tsx
    funnel/JsonLd.tsx
tests/
  (mirrors src/ paths, see each task)
```

---

### Task 1: Project scaffolding & tooling

**Files:**
- Create: `package.json`, `tsconfig.json`, `.env.example`, `next.config.ts`, `vitest.config.ts`, `src/lib/prisma.ts`
- Test: `tests/lib/prisma.test.ts`

**Interfaces:**
- Produces: `prisma` (singleton `PrismaClient` export from `src/lib/prisma.ts`), used by every later task.

- [ ] **Step 1: Scaffold the Next.js 14 App Router TypeScript project** (`create-next-app` or manual), add Vitest + @testing-library/react, ESLint/Prettier defaults. Add `.env.example` with `DATABASE_URL`, `NEXTAUTH_SECRET`, `ROOT_DOMAIN`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `RESEND_API_KEY`, `S3_BUCKET`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `AI_PROVIDER_API_KEY`.
- [ ] **Step 2: Write the failing test** for the Prisma singleton:
```ts
test("prisma export is a single shared instance across imports", async () => {
  const { prisma: a } = await import("../../src/lib/prisma");
  const { prisma: b } = await import("../../src/lib/prisma");
  expect(a).toBe(b);
});
```
- [ ] **Step 3: Run test to verify it fails** — `npx vitest run tests/lib/prisma.test.ts` — Expected: FAIL, module not found.
- [ ] **Step 4: Implement `prisma: PrismaClient` in `src/lib/prisma.ts`** — module-level singleton, reused via `globalThis` in development to survive hot reload.
- [ ] **Step 5: Run test to verify it passes** — Expected: PASS.
- [ ] **Step 6: Commit** — `git add -A && git commit -m "scaffold Next.js project and Prisma client singleton"`

---

### Task 2: Database schema

**Files:**
- Create/Modify: `prisma/schema.prisma`
- Test: `tests/prisma/schema.test.ts` (runs against a real test Postgres database, e.g. via `DATABASE_URL` pointed at a disposable/test DB)

**Interfaces:**
- Produces: Prisma models `Merchant`, `Funnel`, `Product`, `Block`, `Order`, `FunnelEvent`, and enums `FunnelStatus` (DRAFT, PUBLISHED), `BlockType` (HERO, TEXT, IMAGE, BUTTON, FAQ, TESTIMONIAL, COUNTDOWN), `BlockPage` (LANDING, THANK_YOU), `OrderStatus` (PENDING, PAID, FAILED), `FunnelEventType` (PAGE_VIEW, CHECKOUT_START, PURCHASE). `Funnel.merchantId` and `Funnel.slug` are both unique. `Product.funnelId` is unique (1:1).

- [ ] **Step 1: Write the schema** in `prisma/schema.prisma`:
  - `Merchant { id, email @unique, passwordHash, name, createdAt }`
  - `Funnel { id, merchantId @unique, slug @unique, status, robotsPolicy Json, publishedAt?, createdAt }`
  - `Product { id, funnelId @unique, name, description, priceCents Int, currency String default "usd", imageUrls String[], digitalAssetKey String }`
  - `Block { id, funnelId, page: BlockPage, type: BlockType, order Int, content Json, createdAt }` with index on `(funnelId, page, order)`
  - `Order { id, funnelId, stripeSessionId @unique, buyerEmail, amountCents, status, createdAt }`
  - `FunnelEvent { id, funnelId, type, metadata Json?, createdAt }` with index on `(funnelId, type)`
- [ ] **Step 2: Write the failing test** asserting the constraints:
```ts
test("a second funnel for the same merchant is rejected", async () => {
  const m = await prisma.merchant.create({ data: { email: "a@x.com", passwordHash: "x", name: "A" } });
  await prisma.funnel.create({ data: { merchantId: m.id, slug: "slug-1", status: "DRAFT", robotsPolicy: {} } });
  await expect(
    prisma.funnel.create({ data: { merchantId: m.id, slug: "slug-2", status: "DRAFT", robotsPolicy: {} } })
  ).rejects.toThrow();
});
```
- [ ] **Step 3: Run test to verify it fails** — Expected: FAIL, no such table/model.
- [ ] **Step 4: Run `npx prisma migrate dev --name init`** against the test database to generate and apply the migration.
- [ ] **Step 5: Run test to verify it passes** — Expected: PASS.
- [ ] **Step 6: Commit** — `git add prisma tests && git commit -m "add Prisma schema for merchants, funnels, products, blocks, orders, events"`

---

### Task 3: Auth — signup & login

**Files:**
- Create: `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts`, `src/app/api/signup/route.ts`, `src/app/(auth)/signup/page.tsx`, `src/app/(auth)/login/page.tsx`
- Test: `tests/api/signup.test.ts`, `tests/lib/auth.test.ts`

**Interfaces:**
- Consumes: `prisma` (Task 1).
- Produces: `POST /api/signup` (body `{ email, password, name }` → 201 with merchant id, or 409 if email taken); Auth.js session with `session.user.merchantId` available to every later authenticated route.

- [ ] **Step 1: Write the failing test** for signup:
```ts
test("signup creates a merchant with a hashed password", async () => {
  const res = await POST(new Request("http://x/api/signup", { method: "POST", body: JSON.stringify({ email: "m@x.com", password: "correct horse", name: "M" }) }));
  expect(res.status).toBe(201);
  const merchant = await prisma.merchant.findUnique({ where: { email: "m@x.com" } });
  expect(merchant?.passwordHash).not.toBe("correct horse");
});

test("signup with a taken email returns 409", async () => { /* create once, repeat, expect 409 */ });
```
- [ ] **Step 2: Run test to verify it fails** — Expected: FAIL, route not implemented.
- [ ] **Step 3: Implement `POST` in `src/app/api/signup/route.ts`** — validates input, hashes password with `bcrypt.hash(password, 12)`, creates `Merchant`, returns 201/409.
- [ ] **Step 4: Implement `src/lib/auth.ts`** — Auth.js config with a Credentials provider that looks up `Merchant` by email and verifies via `bcrypt.compare`, Prisma adapter, and a `session` callback that copies `merchantId` onto `session.user`.
- [ ] **Step 5: Write the failing test** for login:
```ts
test("login with correct password succeeds and wrong password fails", async () => { /* exercise the Credentials authorize() function directly */ });
```
- [ ] **Step 6: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 7: Build `signup` and `login` pages** (`src/app/(auth)/signup/page.tsx`, `.../login/page.tsx`) as plain forms posting to the above.
- [ ] **Step 8: Commit** — `git add -A && git commit -m "add merchant signup and login"`

---

### Task 4: Dashboard route protection

**Files:**
- Create: `src/app/dashboard/layout.tsx`
- Test: `tests/app/dashboard-auth.test.ts`

**Interfaces:**
- Consumes: Auth.js session (Task 3).
- Produces: every route under `src/app/dashboard/**` is guaranteed to have a valid `session.user.merchantId` or redirect to `/login`.

- [ ] **Step 1: Write the failing test:**
```ts
test("unauthenticated request to /dashboard redirects to /login", async () => { /* render layout with no session, expect redirect() called with "/login" */ });
test("authenticated request renders children", async () => { /* render layout with a session, expect children rendered */ });
```
- [ ] **Step 2: Run test to verify it fails** — Expected: FAIL.
- [ ] **Step 3: Implement `src/app/dashboard/layout.tsx`** — server component, `const session = await auth(); if (!session?.user?.merchantId) redirect("/login");`.
- [ ] **Step 4: Run test to verify it passes** — Expected: PASS.
- [ ] **Step 5: Commit** — `git add -A && git commit -m "protect dashboard routes behind auth"`

---

### Task 5: Product entry & funnel creation

**Files:**
- Create: `src/app/api/funnels/route.ts`, `src/lib/slug.ts`, `src/app/dashboard/new/page.tsx`
- Test: `tests/lib/slug.test.ts`, `tests/api/funnels.test.ts`

**Interfaces:**
- Consumes: `prisma`, session `merchantId` (Task 3/4).
- Produces: `generateSlug(name: string): string`; `isSlugAvailable(slug: string): Promise<boolean>` (checks DB + a `RESERVED_SLUGS` constant: `["api", "dashboard", "f", "login", "signup"]`); `POST /api/funnels` (body `{ name, description, priceCents, currency }` → 201 with `{ funnelId, slug }`, 409 if the merchant already has a funnel, 422 on validation errors).

- [ ] **Step 1: Write the failing tests** for slug handling:
```ts
test("generateSlug slugifies and appends a short suffix", () => { expect(generateSlug("Cool Course!")).toMatch(/^cool-course-[a-z0-9]{4,}$/); });
test("isSlugAvailable rejects reserved words", async () => { expect(await isSlugAvailable("api")).toBe(false); });
test("isSlugAvailable rejects a slug already taken by another funnel", async () => { /* create a funnel with slug "x", expect isSlugAvailable("x") === false */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `src/lib/slug.ts`** — `generateSlug`, `isSlugAvailable`, `RESERVED_SLUGS`.
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Write the failing test** for funnel creation:
```ts
test("creating a second funnel for the same merchant returns 409", async () => { /* POST twice with the same session, expect 201 then 409 */ });
test("creating a funnel with a negative price returns 422", async () => { /* POST with priceCents: -100, expect 422 */ });
```
- [ ] **Step 6: Run test to verify it fails** — Expected: FAIL.
- [ ] **Step 7: Implement `POST` in `src/app/api/funnels/route.ts`** — reads session, validates input, generates a unique slug via Step 3's helpers (retry on collision), creates `Funnel` + `Product` in one transaction with `status: "DRAFT"` and a default `robotsPolicy` (all named bots allowed).
- [ ] **Step 8: Run test to verify it passes** — Expected: PASS.
- [ ] **Step 9: Build `src/app/dashboard/new/page.tsx`** — form for name/description/price/currency/images, posts to the route above.
- [ ] **Step 10: Commit** — `git add -A && git commit -m "add product entry form and funnel creation with slug safety checks"`

---

### Task 6: AI funnel-draft generation interface

**Files:**
- Create: `src/lib/ai/funnelDraft.ts`
- Test: `tests/lib/ai/funnelDraft.test.ts`

**Interfaces:**
- Produces: `type FunnelDraft = { landing: BlockInput[]; thankYou: BlockInput[] }` where `BlockInput = { type: BlockType; content: Record<string, unknown> }`; `generateFunnelDraft(input: { name: string; description: string; priceCents: number; imageUrls: string[] }, provider?: AiProvider): Promise<FunnelDraft>`; `class AiProviderError extends Error { retryable: boolean }`; `type AiProvider = { complete(prompt: string): Promise<string> }` — the real provider (behind this interface) is an implementation detail left to the builder per the design doc; tests inject a fake `AiProvider`.

- [ ] **Step 1: Write the failing tests:**
```ts
test("generateFunnelDraft returns landing and thankYou block arrays", async () => {
  const fake: AiProvider = { complete: async () => JSON.stringify({ landing: [{ type: "HERO", content: { headline: "x" } }], thankYou: [{ type: "TEXT", content: { body: "Thanks" } }] }) };
  const draft = await generateFunnelDraft({ name: "Course", description: "Learn X", priceCents: 1999, imageUrls: [] }, fake);
  expect(draft.landing.length).toBeGreaterThan(0);
  expect(draft.thankYou.length).toBeGreaterThan(0);
});

test("a provider failure surfaces as a retryable AiProviderError", async () => {
  const fake: AiProvider = { complete: async () => { throw new Error("timeout"); } };
  await expect(generateFunnelDraft({ name: "Course", description: "x", priceCents: 100, imageUrls: [] }, fake)).rejects.toMatchObject({ retryable: true });
});

test("malformed provider output surfaces as a non-retryable AiProviderError", async () => {
  const fake: AiProvider = { complete: async () => "not json" };
  await expect(generateFunnelDraft({ name: "Course", description: "x", priceCents: 100, imageUrls: [] }, fake)).rejects.toMatchObject({ retryable: false });
});
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `generateFunnelDraft`** in `src/lib/ai/funnelDraft.ts` — builds a prompt from the input (including an instruction to answer only from the given facts, and to structure landing copy with a direct-answer opening and question-phrased headers per the Global Constraints), calls `provider.complete`, parses/validates the JSON shape, wraps provider exceptions as `AiProviderError(retryable: true)` and parse failures as `AiProviderError(retryable: false)`. The default `AiProvider` (used when no `provider` argument is passed) wraps the real LLM API call — its exact model/SDK choice is an implementation detail, documented in code.
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Commit** — `git add -A && git commit -m "add AI funnel-draft generation interface with typed retryable errors"`

---

### Task 7: Grounding validator (no invented claims)

**Files:**
- Create: `src/lib/ai/groundingValidator.ts`
- Test: `tests/lib/ai/groundingValidator.test.ts`

**Interfaces:**
- Consumes: `FunnelDraft`, `BlockInput` (Task 6).
- Produces: `validateGrounding(draft: FunnelDraft, source: { name: string; description: string }): { ok: true } | { ok: false; violations: { page: string; blockIndex: number; reason: string }[] }`.

- [ ] **Step 1: Write the failing tests:**
```ts
test("flags a numeric claim not present in the source text", () => {
  const draft = { landing: [{ type: "TEXT", content: { body: "Used by over 10,000 customers" } }], thankYou: [] };
  const result = validateGrounding(draft, { name: "Course", description: "Learn X" });
  expect(result.ok).toBe(false);
});

test("passes copy that only restates the source text", () => {
  const draft = { landing: [{ type: "TEXT", content: { body: "Learn X at your own pace." } }], thankYou: [] };
  const result = validateGrounding(draft, { name: "Course", description: "Learn X" });
  expect(result.ok).toBe(true);
});
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `validateGrounding`** — extracts numbers, award/certification/guarantee-type words (a fixed keyword list: "guarantee", "certified", "award", "patented", "#1", "clinically") from generated text blocks and flags any not also present (as a number or keyword) in `source.name`/`source.description`.
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Commit** — `git add -A && git commit -m "add deterministic grounding validator for AI-generated copy"`

---

### Task 8: Draft generation endpoint

**Files:**
- Create: `src/app/api/funnels/[funnelId]/draft/route.ts`
- Test: `tests/api/draft.test.ts`

**Interfaces:**
- Consumes: `generateFunnelDraft`, `validateGrounding` (Tasks 6–7), `prisma`, session.
- Produces: `POST /api/funnels/:funnelId/draft` → 200 with the persisted blocks on success; 422 with `{ violations }` if grounding fails; 502 with `{ retryable }` if the AI provider fails; replaces (does not append to) existing `Block` rows for that funnel on every call.

- [ ] **Step 1: Write the failing tests:**
```ts
test("generating a draft persists blocks for the funnel", async () => { /* POST, then prisma.block.findMany({ where: { funnelId } }) has landing + thankYou rows */ });
test("calling draft generation twice replaces blocks rather than duplicating them", async () => { /* POST twice, assert block count matches one draft's worth, not two */ });
test("a grounding violation returns 422 and does not persist blocks", async () => { /* stub provider to return an ungrounded claim, expect 422, zero blocks persisted */ });
test("a funnel the session's merchant does not own returns 404, not 200", async () => { /* second merchant's session, same funnelId, expect 404 */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `POST`** — loads the funnel scoped to `where: { id: funnelId, merchantId: session.user.merchantId }` (404 if not found), calls `generateFunnelDraft` with the funnel's product fields, runs `validateGrounding`, on success deletes existing blocks for the funnel and inserts the new ones in a transaction, on `AiProviderError` returns 502 with `{ retryable }`, on grounding failure returns 422 with `{ violations }`.
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Commit** — `git add -A && git commit -m "wire AI draft generation into a scoped, idempotent endpoint"`

---

### Task 9: Block CRUD & reorder (ownership-checked)

**Files:**
- Create: `src/app/api/funnels/[funnelId]/blocks/route.ts`, `.../blocks/[blockId]/route.ts`, `.../blocks/reorder/route.ts`
- Test: `tests/api/blocks.test.ts`

**Interfaces:**
- Consumes: `prisma`, session.
- Produces: `GET /api/funnels/:funnelId/blocks`, `POST .../blocks` (add one), `PATCH .../blocks/:blockId` (update `content`), `DELETE .../blocks/:blockId`, `POST .../blocks/reorder` (body `{ page, orderedBlockIds: string[] }`, rewrites each block's `order`).

- [ ] **Step 1: Write the failing tests, including the Review Focus ownership case:**
```ts
test("PATCH updates a block's content", async () => { /* create block, PATCH content, assert persisted */ });
test("reorder persists the new order for each block id", async () => { /* create 3 blocks, reorder, assert order field matches new sequence */ });
test("a merchant cannot PATCH, DELETE, or reorder another merchant's blocks", async () => {
  // merchant B's session, funnelId/blockId belonging to merchant A
  const patchRes = await PATCH(/* ... */);
  expect(patchRes.status).toBe(404);
  const deleteRes = await DELETE(/* ... */);
  expect(deleteRes.status).toBe(404);
  const reorderRes = await reorderPOST(/* ... */);
  expect(reorderRes.status).toBe(404);
});
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement all four handlers** — every one first loads the parent `Funnel` with `where: { id: funnelId, merchantId: session.user.merchantId }` and 404s before touching any `Block`; `reorder` updates all given ids in one transaction and rejects (400) if any id doesn't belong to the funnel.
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Commit** — `git add -A && git commit -m "add ownership-checked block CRUD and reorder endpoints"`

---

### Task 10: Editor UI

**Files:**
- Create: `src/app/dashboard/editor/page.tsx`, `src/components/editor/BlockList.tsx`, `src/components/editor/BlockEditorForm.tsx`, `src/components/editor/PreviewToggle.tsx`
- Test: `tests/components/editor/BlockList.test.tsx`

**Interfaces:**
- Consumes: Task 9's endpoints.
- Produces: `<BlockList blocks={Block[]} onReorder={(ids: string[]) => void} onEdit={(id: string, content: object) => void} onDelete={(id: string) => void} />`; `<PreviewToggle mode="desktop" | "mobile">`.

- [ ] **Step 1: Write the failing tests:**
```tsx
test("dragging a block to a new position calls onReorder with the new id sequence", () => { /* render BlockList, simulate @dnd-kit drag end, assert onReorder called with reordered ids */ });
test("editing a block's content calls onEdit with the block id and new content", () => { /* render, change a field, assert onEdit called */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `BlockList`** using `@dnd-kit/core` + `@dnd-kit/sortable` for drag-reorder, rendering a `BlockEditorForm` per block (one form variant per `BlockType`), and `PreviewToggle` as a simple state toggle switching a CSS max-width between mobile and desktop.
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Wire `src/app/dashboard/editor/page.tsx`** to fetch blocks, call the Task 9 endpoints from the handlers above, and show a "Publish" button (wired in Task 16).
- [ ] **Step 6: Commit** — `git add -A && git commit -m "add drag-reorder block editor with desktop/mobile preview"`

---

### Task 11: Entity-consistency validator

**Files:**
- Create: `src/lib/validation/entityConsistency.ts`
- Test: `tests/lib/validation/entityConsistency.test.ts`

**Interfaces:**
- Produces: `checkEntityConsistency(product: { name: string; priceCents: number }, blocks: Block[], jsonLd: object): { ok: true } | { ok: false; reason: string }`.

- [ ] **Step 1: Write the failing tests:**
```ts
test("passes when name and price match across blocks and schema", () => { /* construct matching fixtures, expect ok: true */ });
test("fails when the price shown in a block text differs from the product price", () => { /* block content mentions "$9.99" but product.priceCents implies $19.99, expect ok: false */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `checkEntityConsistency`** — extracts any price-shaped substrings (`/\$\d+(\.\d{2})?/`) from block text content and compares them (converted to cents) against `product.priceCents`; compares `product.name` against `jsonLd.name`.
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Commit** — `git add -A && git commit -m "add entity-consistency pre-publish validator"`

---

### Task 12: Structured-data (JSON-LD) builder & validator

**Files:**
- Create: `src/lib/validation/structuredData.ts`, `src/components/funnel/JsonLd.tsx`
- Test: `tests/lib/validation/structuredData.test.ts`

**Interfaces:**
- Produces: `buildJsonLd(funnel: { slug: string }, product: Product, blocks: Block[]): JsonLdGraph` (a `@graph` of `Product`, `Offer`, `FAQPage`, and `AggregateRating`/`Review` nodes built from FAQ/testimonial blocks); `validateStructuredData(graph: JsonLdGraph): { ok: true } | { ok: false; missingFields: string[] }` (checks required fields per PRD §1.7/§1.8: `Product.name`, `Product.offers.price`, `Product.offers.priceCurrency`; `FAQPage` only required if at least one FAQ block exists).

- [ ] **Step 1: Write the failing tests, including the Review Focus missing-image case:**
```ts
test("buildJsonLd produces a Product node with name, price, and currency", () => { /* assert shape */ });
test("buildJsonLd omits the image field entirely when no product images exist, rather than emitting an empty string", () => {
  const graph = buildJsonLd({ slug: "x" }, { ...product, imageUrls: [] }, []);
  const productNode = graph["@graph"].find(n => n["@type"] === "Product");
  expect(productNode).not.toHaveProperty("image");
});
test("validateStructuredData flags a missing required field", () => { /* strip price, expect ok: false, missingFields includes "offers.price" */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `buildJsonLd` and `validateStructuredData`** per the field checks above.
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Implement `<JsonLd graph={JsonLdGraph} />`** — renders a `<script type="application/ld+json">` tag.
- [ ] **Step 6: Commit** — `git add -A && git commit -m "add JSON-LD builder and structured-data validator with graceful no-image handling"`

---

### Task 13: Answer-first content validator

**Files:**
- Create: `src/lib/validation/answerFirst.ts`
- Test: `tests/lib/validation/answerFirst.test.ts`

**Interfaces:**
- Produces: `checkAnswerFirst(landingBlocks: Block[]): { ok: true } | { ok: false; reason: string }` — requires a `HERO`-or-`TEXT` block immediately following the page's H1-equivalent hero block that reads as a direct answer (non-empty, under ~2 sentences), and at least 3 `content.heading` values among the blocks that end in `?` or match a question-word prefix (`what|how|does|is|can|why`).

- [ ] **Step 1: Write the failing tests:**
```ts
test("passes with a direct-answer block and 3 question-phrased headings", () => { /* fixture with 3 "What's included" / "How much..." / "Does it work for..." headings */ });
test("fails with fewer than 3 question-phrased headings", () => { /* only 2, expect ok: false */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `checkAnswerFirst`** per the rule above.
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Commit** — `git add -A && git commit -m "add answer-first content structure validator"`

---

### Task 14: robots.txt / llms.txt generation

**Files:**
- Create: `src/lib/seo/robotsTxt.ts`, `src/lib/seo/llmsTxt.ts`, `src/app/f/[slug]/robots.txt/route.ts`, `src/app/f/[slug]/llms.txt/route.ts`
- Test: `tests/lib/seo/robotsTxt.test.ts`, `tests/lib/seo/llmsTxt.test.ts`

**Interfaces:**
- Produces: `const AI_CRAWLERS = ["GPTBot", "Google-Extended", "PerplexityBot", "ClaudeBot", "Applebot-Extended", "CCBot", "Bytespider", "Amazonbot"]`; `buildRobotsTxt(policy: Record<string, boolean>): string` (default-allow for every bot not explicitly set `false` in `policy`); `buildLlmsTxt(product: Product, funnel: { slug: string }): string` (markdown: name, description, price, FAQ entries pulled from FAQ blocks, and a trailing disclosure line marking the file as best-effort).

- [ ] **Step 1: Write the failing tests:**
```ts
test("buildRobotsTxt allows every named AI crawler by default", () => { const txt = buildRobotsTxt({}); for (const bot of AI_CRAWLERS) expect(txt).toContain(`User-agent: ${bot}\nAllow: /`); });
test("buildRobotsTxt disallows a bot the merchant toggled off", () => { const txt = buildRobotsTxt({ GPTBot: false }); expect(txt).toContain("User-agent: GPTBot\nDisallow: /"); });
test("buildLlmsTxt includes product facts and the best-effort disclosure", () => { const md = buildLlmsTxt(product, funnel); expect(md).toContain(product.name); expect(md.toLowerCase()).toContain("best-effort"); });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement both builders.**
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Implement the two route handlers** — each resolves `slug` from the path, loads the funnel's `robotsPolicy`/product, and returns the built text with the matching `Content-Type` (`text/plain`).
- [ ] **Step 6: Commit** — `git add -A && git commit -m "add AI-crawler-aware robots.txt and llms.txt generation"`

---

### Task 15: Subdomain middleware & public funnel page

**Files:**
- Create: `src/middleware.ts`, `src/app/f/[slug]/page.tsx`, `src/components/funnel/BlockRenderer.tsx`
- Test: `tests/middleware.test.ts`, `tests/app/f-slug-page.test.ts`

**Interfaces:**
- Produces: `resolveSlugFromHost(host: string, rootDomain: string): string | null` (returns the subdomain label if `host` is `{label}.{rootDomain}`, else `null`); the middleware rewrites matching requests to `/f/{slug}{pathname}`.

- [ ] **Step 1: Write the failing tests:**
```ts
test("resolveSlugFromHost extracts the subdomain label", () => { expect(resolveSlugFromHost("cool-course.salescrow.app", "salescrow.app")).toBe("cool-course"); });
test("resolveSlugFromHost returns null for the bare root domain", () => { expect(resolveSlugFromHost("salescrow.app", "salescrow.app")).toBeNull(); });
test("a request for an unpublished or unknown slug renders a 404", async () => { /* render /f/[slug]/page.tsx with a DRAFT or missing funnel, expect notFound() called */ });
test("a published funnel's page renders its landing blocks in order with JSON-LD present", async () => { /* render with PUBLISHED funnel + ordered blocks, assert block order and <script type="application/ld+json"> presence */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `resolveSlugFromHost` and `src/middleware.ts`** — rewrites to `/f/{slug}{pathname}` when the host resolves, passes through otherwise.
- [ ] **Step 4: Implement `BlockRenderer`** — one render branch per `BlockType`.
- [ ] **Step 5: Implement `src/app/f/[slug]/page.tsx`** — loads the funnel by slug, 404s (via `notFound()`) unless `status === "PUBLISHED"`, renders `<head>` meta/OG tags from the product, `<JsonLd>` from Task 12's builder, the landing blocks via `BlockRenderer`, and records a `PAGE_VIEW` event (Task 19).
- [ ] **Step 6: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 7: Commit** — `git add -A && git commit -m "add subdomain routing and public funnel landing page"`

---

### Task 16: Publish endpoint

**Files:**
- Create: `src/app/api/funnels/[funnelId]/publish/route.ts`
- Test: `tests/api/publish.test.ts`

**Interfaces:**
- Consumes: Tasks 11, 12, 13 validators; `prisma`; session.
- Produces: `POST /api/funnels/:funnelId/publish` → 200 `{ published: true, url }` on success; 422 `{ errors: { entityConsistency?: string; structuredData?: string[]; answerFirst?: string } }` naming exactly which check(s) failed (the Review Focus item — no generic failure message); sets `status: "PUBLISHED"`, `publishedAt`.

- [ ] **Step 1: Write the failing tests:**
```ts
test("publish succeeds when all validators pass", async () => { /* assert 200, funnel.status === "PUBLISHED" */ });
test("publish fails with a named reason when entity consistency fails, and the funnel stays DRAFT", async () => {
  const res = await POST(/* funnel with mismatched price block */);
  expect(res.status).toBe(422);
  const body = await res.json();
  expect(body.errors.entityConsistency).toBeTruthy();
  const funnel = await prisma.funnel.findUnique({ where: { id: funnelId } });
  expect(funnel?.status).toBe("DRAFT");
});
test("publish fails with named reasons when structured data is missing required fields", async () => { /* assert body.errors.structuredData is a non-empty array naming the missing fields */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `POST`** — loads the funnel scoped to the session's merchant (404 if not found, reusing Task 9's ownership pattern), builds JSON-LD, runs all three validators, collects failures into the named `errors` shape above and returns 422 if any failed, otherwise updates `status`/`publishedAt` and returns the funnel's public URL (`https://{slug}.{ROOT_DOMAIN}`).
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Wire the editor's "Publish" button (Task 10)** to call this endpoint and display the named errors inline.
- [ ] **Step 6: Commit** — `git add -A && git commit -m "add publish endpoint with named validation failures"`

---

### Task 17: Stripe checkout & webhook (idempotent)

**Files:**
- Create: `src/lib/stripeClient.ts`, `src/app/api/checkout/route.ts`, `src/app/api/webhooks/stripe/route.ts`
- Test: `tests/api/checkout.test.ts`, `tests/api/webhooks-stripe.test.ts`

**Interfaces:**
- Produces: `POST /api/checkout` (public, body `{ slug }` → 200 `{ url }`, the Stripe-hosted checkout URL, amount/currency taken from the funnel's `Product`); creates an `Order` row with `status: "PENDING"` and records a `CHECKOUT_START` event; `POST /api/webhooks/stripe` — verifies the Stripe signature, and on `checkout.session.completed` looks up the `Order` by `stripeSessionId` and only transitions `PENDING → PAID` and only fires delivery/analytics (Tasks 18–19) if the order is still `PENDING` (the Review Focus idempotency case).

- [ ] **Step 1: Write the failing tests:**
```ts
test("checkout creates a Stripe session with the product's price and currency", async () => { /* mock stripe.checkout.sessions.create, assert called with correct unit_amount/currency */ });
test("an invalid webhook signature is rejected with 400 and no order mutation", async () => { /* bad signature, expect 400, order stays PENDING */ });
test("a replayed checkout.session.completed event does not re-trigger delivery or double-count the purchase event", async () => {
  await POST(/* first delivery, valid signature */);
  const firstEventCount = await prisma.funnelEvent.count({ where: { type: "PURCHASE" } });
  await POST(/* identical event, replayed */);
  const secondEventCount = await prisma.funnelEvent.count({ where: { type: "PURCHASE" } });
  expect(secondEventCount).toBe(firstEventCount);
});
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `src/lib/stripeClient.ts`** — a thin `stripe` SDK instance export.
- [ ] **Step 4: Implement `POST /api/checkout`** per the shape above.
- [ ] **Step 5: Implement `POST /api/webhooks/stripe`** — `stripe.webhooks.constructEvent` for signature verification (400 on failure), then a transaction that only proceeds past delivery/analytics if `prisma.order.update({ where: { id, status: "PENDING" }, data: { status: "PAID" } })` actually matched a row (Prisma throws/returns a count of 0 otherwise — treat a no-op update as "already handled, return 200 and stop").
- [ ] **Step 6: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 7: Commit** — `git add -A && git commit -m "add Stripe checkout and idempotent webhook handling"`

---

### Task 18: Digital delivery (signed link + email)

**Files:**
- Create: `src/lib/storage.ts`, `src/lib/resendClient.ts`, `src/app/api/downloads/[token]/route.ts`
- Test: `tests/lib/storage.test.ts`, `tests/api/downloads.test.ts`

**Interfaces:**
- Consumes: `Order` (Task 17).
- Produces: `createDownloadToken(orderId: string): Promise<string>` (a signed, time-limited token, e.g. a JWT embedding `orderId` + expiry); `GET /api/downloads/:token` → 302 redirect to a presigned S3 URL if the token is valid and unexpired, 410 if expired, 404 if the token doesn't match a `PAID` order; `sendDeliveryEmail(order: Order, downloadUrl: string): Promise<void>` via Resend.

- [ ] **Step 1: Write the failing tests:**
```ts
test("a valid, unexpired token redirects to a presigned download URL", async () => { /* assert 302 with a Location header */ });
test("an expired token returns 410", async () => { /* token with past expiry, expect 410 */ });
test("a token for an order that is not PAID returns 404", async () => { /* PENDING order's token, expect 404 */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `createDownloadToken`, the route handler, and `sendDeliveryEmail`.**
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Call both from the webhook handler (Task 17)** on the `PENDING → PAID` transition, and surface the same download URL on the thank-you page (Task 20).
- [ ] **Step 6: Commit** — `git add -A && git commit -m "add signed digital delivery links and delivery email"`

---

### Task 19: Funnel event tracking & analytics endpoint

**Files:**
- Create: `src/lib/events.ts`, `src/app/api/funnels/[funnelId]/analytics/route.ts`
- Test: `tests/lib/events.test.ts`, `tests/api/analytics.test.ts`

**Interfaces:**
- Produces: `recordFunnelEvent(funnelId: string, type: FunnelEventType, metadata?: object): Promise<void>` (called from Task 15's page render, Task 17's checkout/webhook); `GET /api/funnels/:funnelId/analytics` → `{ pageViews: number; checkoutStarts: number; purchases: number }`, scoped to the requesting merchant's own funnel (404 otherwise).

- [ ] **Step 1: Write the failing tests:**
```ts
test("recordFunnelEvent persists a row of the given type", async () => { /* call, assert prisma.funnelEvent.count === 1 */ });
test("analytics endpoint returns correct counts per event type", async () => { /* seed 3 PAGE_VIEW, 2 CHECKOUT_START, 1 PURCHASE, assert exact counts */ });
test("analytics for a funnel owned by another merchant returns 404", async () => { /* reuse Task 9's ownership pattern */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `recordFunnelEvent` and the analytics route.**
- [ ] **Step 4: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 5: Commit** — `git add -A && git commit -m "add funnel event tracking and merchant-scoped analytics endpoint"`

---

### Task 20: Dashboard overview & thank-you page

**Files:**
- Create: `src/app/dashboard/page.tsx`, `src/app/f/[slug]/thank-you/page.tsx`
- Test: `tests/app/dashboard-page.test.ts`, `tests/app/thank-you-page.test.ts`

**Interfaces:**
- Consumes: Task 19's analytics endpoint, Task 18's download URL, Task 16's publish endpoint, Task 10's editor.

- [ ] **Step 1: Write the failing tests:**
```ts
test("dashboard renders funnel status and the three analytics counts", async () => { /* mock analytics response, assert all three numbers rendered */ });
test("thank-you page shows the download link for a completed order", async () => { /* mock a PAID order, assert download link rendered */ });
```
- [ ] **Step 2: Run tests to verify they fail** — Expected: FAIL.
- [ ] **Step 3: Implement `src/app/dashboard/page.tsx`** — shows the merchant's funnel (name, status, public URL once published, a link into the editor, and the three analytics counts) and a "Publish" / "View live" control.
- [ ] **Step 4: Implement `src/app/f/[slug]/thank-you/page.tsx`** — renders the thank-you blocks (Task 10's `BlockRenderer`) plus the signed download link for the buyer's order.
- [ ] **Step 5: Run tests to verify they pass** — Expected: PASS.
- [ ] **Step 6: Commit** — `git add -A && git commit -m "add dashboard overview and buyer thank-you page"`

---

## Self-Review Notes

- **Spec coverage:** every Global Constraint line maps to a task — tenancy/auth (3–4), manual input/digital-only (5), AI text/layout scope and 60s/retry behavior (6, 8), no-invented-claims (7), SEO/GEO P0 set in full — meta/OG/JSON-LD (12, 15), structured-data gate (12, 16), answer-first (13, 16), entity consistency (11, 16), robots.txt/llms.txt (14), Stripe-only checkout (17), signed-link-plus-email delivery (18), analytics (19), one-funnel-per-merchant and slug safety (5). CWV is intentionally not a separate task per the design doc (template-level, not an automated check in this slice).
- **Review Focus:** all 5 items have an owning task and an explicit test (IDOR → Task 9; webhook idempotency → Task 17; slug collision/reserved words → Task 5; named publish failures → Task 16; graceful no-image handling → Task 12).
- **Type consistency checked:** `FunnelDraft`/`BlockInput` (Task 6) match the shape `Block` rows take in Tasks 8–9; `generateFunnelDraft`'s `imageUrls` matches `Product.imageUrls`; every ownership-scoped query uses the same `where: { id, merchantId: session.user.merchantId }` pattern introduced in Task 5.
