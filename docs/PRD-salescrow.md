# Salescrow — Competitive Research & Product Requirements Document

**Status:** Draft v1.1 · **Owner:** TBD · **Last updated:** 2026-12-27 (v1.1 adds AI Search Visibility / GEO)

---

## Part 1 — Competitive Research: Best-in-Class Sales Funnel & Single-Product Commerce Platforms

Before scoping Salescrow, we scanned the funnel-builder, checkout, and single-product-commerce category. Findings below are synthesized from current vendor documentation and third-party comparisons (sources listed at the end of this section — treat vendor-authored claims as positioning, not independent verification).

### 1.1 All-in-one funnel builders

| Platform | What it's known for | Where it's weak |
|---|---|---|
| **ClickFunnels 2.0** | The category benchmark. Drag-and-drop funnel editor, per-step analytics (revenue/step, subscription metrics, A/B test results), blogging, team roles. Still the reference point every competitor is measured against. | Expensive ($97–$147/mo depending on source), email/marketing automation is thin, no native AI funnel generation — you still build every step by hand. |
| **GoHighLevel** | Agency-first "do everything" platform (funnels + CRM + SMS + white-label). Most-cited pick for agencies running funnels for multiple clients. | Funnel editor is less polished than ClickFunnels; steep learning curve; built for agencies, not solo single-product sellers. |
| **Systeme.io** | Best-reviewed budget/free entry point. Free plan (up to 2,000 contacts), native order bumps and one-click upsell/downsell pages built into every funnel with no extra plugin, from $17/mo. | Template and design flexibility is limited; not purpose-built for AI content generation or SEO depth. |
| **CartFlows / FunnelKit (WooCommerce)** | Funnel layers on top of WordPress/WooCommerce. One-click upsells that reuse stored payment details, smart order-bump rules based on cart contents, and (FunnelKit) automated **recovery offers** sent by email when a buyer declines a bump or upsell. | Requires a WordPress/WooCommerce stack; no native AI generation; SEO depends on separate WP plugins. |
| **Funnelish** | Named repeatedly for Shopify-style upsell flows. | Narrower scope than the above; mostly an upsell layer, not a full build-and-publish funnel tool. |

### 1.2 Checkout & single-product conversion specialists

| Platform | What it's known for | Where it's weak |
|---|---|---|
| **SamCart** | Positions hardest on checkout *conversion*: Express/embedded one-click checkout, multi-step upsell flows, downsell recovery, buy-now-pay-later. Markets itself as faster-converting than Kajabi's checkout. | Narrower than a full funnel builder — strongest only at the cart/checkout step, not top-of-funnel or SEO. |
| **ThriveCart** | Known for a one-time lifetime-license price (~$495) instead of recurring SaaS fees, and for checkout pages that embed into *any* existing site (WordPress, Squarespace, etc.). Branching yes/no upsell-downsell paths. | Template selection is reportedly thin; it's a cart, not a page/content/SEO system. |
| **Kajabi** | All-in-one for course/content creators: built-in checkout, subscriptions, order bumps, offer management, email marketing, in one system. | Page builder templates are criticized as generic/interchangeable; checkout customization is weaker than dedicated cart tools; built for content/course delivery, not single hard-good products. |

### 1.3 Digital-product storefronts

| Platform | What it's known for | Where it's weak |
|---|---|---|
| **Payhip** | Most-recommended free/low-fee option (free plan at ~5% per sale, or a flat monthly fee at 0% platform fee). Covers ebooks, courses, memberships, **and physical products** in one tool. | Page design and funnel sophistication (upsells, bumps) are more basic than dedicated funnel tools. |
| **Sellfy** | Self-positions as the broadest all-rounder: digital, physical, subscription, and print-on-demand products in one storefront. | Fee structure varies by plan and is inconsistently reported — a diligence item for any buyer. |
| **Gumroad** | Simplicity and its own "Discover" marketplace for organic discovery. | Repeatedly flagged as the most feature-limited of the three — no native upsell, order-bump, or cart-abandonment recovery tools. |

### 1.4 What "best single-product" actually looks like (not a tool, a pattern)

Looking at the highest-converting one-product stores (Death Wish Coffee, BlendJet, Snooz, dryrobe, and others cited across multiple roundups), the pattern is consistent and is the thesis for Salescrow's product design:

- **One conversion path.** Every element on the page points at one action — buy this one thing. No category nav, no "shop all."
- **The homepage *is* the landing page.** There's no separation between "marketing site" and "product page."
- **Social proof sits right at the decision point**, not on a separate testimonials page.
- **The page functions as a full sales brochure** (story, specs, FAQ, reviews) — a job most generic Shopify themes don't do by default, and one every one-product-store teardown explicitly calls out as the differentiator.

### 1.5 AI landing-page / funnel generation (closest existing analogs)

- **Copy-only AI tools** (HubSpot Campaign Assistant, Unbounce Smart Copy) generate landing-page/email/ad copy once trained on a brand voice, but stop at copy — they don't assemble a funnel.
- **Full-page generators** (Landingi Lunar, Jotform AI) build a whole page from a brief, and Jotform adds forms/payments, but none of them chain pages into a sequenced funnel (order bump → upsell → downsell → post-purchase remarketing).
- **No tool found in this scan does all of the following end-to-end from a single product input:** write the funnel copy, assemble the page sequence (landing → order bump → upsell/downsell → thank-you), configure checkout, install SEO structured data, wire up retargeting pixels/audiences, and then keep testing and improving the funnel on its own. **That gap is Salescrow's opening.**

### 1.6 Remarketing & retargeting baseline (what "table stakes" looks like)

- Klaviyo's own benchmark data: abandoned-cart flows average **$3.07 revenue per recipient** and a **2.68% placed-order rate**; best practice is two separate flows (Added-to-Cart and Started-Checkout), first touch at 2–4 hours, with suppression filters for people who already purchased or who were recently in the flow.
- Best-practice retargeting syncs cart/checkout events to Meta and Google ad audiences and excludes converted customers from continued spend — this is standard but almost always requires stitching together 3+ tools (store, ESP, ad platform) by hand today.

### 1.7 SEO baseline for a funnel/product page

- Core Web Vitals thresholds to hit: **LCP < 2.5s, CLS < 0.1, INP < 200ms**.
- Product/Offer/Review/FAQ structured data is recommended (not strictly required to rank, but needed for rich results — star ratings, FAQ accordions, price snippets).
- Single-goal pages with a clear, visible, single CTA out-perform multi-CTA pages in every practitioner guide reviewed.

### 1.8 AI search visibility (GEO) baseline — what's real right now

"AI SEO" / Generative Engine Optimization is the newest and least settled part of this category, so the facts matter more than the hype:

- **`llms.txt` is not a confirmed standard.** It's a proposed file format, not something any major AI platform (OpenAI, Google, Anthropic, Perplexity) has publicly confirmed it uses to decide what to cite. Anthropic publishes its own `llms.txt` but doesn't say its crawlers read others'. Google has stated it does **not** use the file for AI Overviews. Treat it as a free hedge, not a lever.
- **`robots.txt` is the only real access control, and it's weak.** OpenAI's GPTBot honors `robots.txt`. But `robots.txt` is all-or-nothing — it can't say "index this but don't train on it" — and an independent 2025 Duke University study found several categories of AI-related crawlers never request `robots.txt` at all before scraping. Blocking isn't guaranteed, and allowing isn't guaranteed to help either.
- **What actually moves AI-answer citation, per current GEO practice:** structured, factual, extractable content beats narrative marketing prose. AI engines favor pages with Product/FAQ/Review schema, answer-first paragraphs under question-phrased headers, complete per-SKU attributes, and consistent entity naming (same product/brand name and price everywhere, not just in copy). Third-party signals — reviews, "X vs. Y" comparison content, Reddit/Quora-style community mentions — are repeatedly cited as high-weight inputs that no single product page can fully control on its own.
- **Platforms differ.** Google AI Overviews leans more on classic SEO ranking/authority signals; ChatGPT and similar assistants lean more on structured data and entity consistency. Optimizing for one doesn't automatically win the other.
- **Measuring presence is noisy.** A January 2026 SparkToro/Gumshoe.ai study found the same brand list repeats in **under 1%** of identical, repeated AI-assistant queries. A single check of "does the AI mention my product" is not a reliable signal — it has to be sampled repeatedly to mean anything. This is why a dedicated AI-visibility tracking category now exists (Ahrefs Brand Radar, Semrush AI Visibility, Otterly.ai, Brand24, and others), tracking mentions/citations/share-of-voice/sentiment across ChatGPT, Gemini, Perplexity, Copilot, and Google AI Overviews.
- **Bottom line for this PRD:** we can make every funnel *technically* ready to be cited (structured, consistent, crawlable, answer-shaped), but we cannot promise *placement* in any AI engine's answers — nobody honest in this space can. The requirements below reflect that distinction.

### Sources

- [10 Best ClickFunnels Alternatives for 2026](https://cartflows.com/blog/clickfunnels-alternatives/)
- [Best Sales Funnel Software 2026: Top 6 Platforms Compared](https://thesmartfunnel.com/2026/05/20/best-sales-funnel-software/)
- [Best Sales Funnel Builders in 2026: Complete Comparison](https://thesmartfunnel.com/2026/04/25/best-sales-funnel-builder/)
- [ClickFunnels Software Pricing, Alternatives & More 2026 — Capterra](https://www.capterra.com/p/156583/ClickFunnels/reviews/6057296/)
- [ClickFunnels 2.0 Review & Pricing Plan](https://websiterating.com/funnel-builders/clickfunnels-review)
- [SamCart Converts 2x More Than the Competition](https://www.samcart.com/compare)
- [ThriveCart vs SamCart Comparison](https://thrivecart.com/blog/thrivecart-vs-samcart-comparison-guide/)
- [SamCart vs. Kajabi](https://www.samcart.com/compare/kajabi)
- [Gumroad vs. Payhip (+ dealbreakers)](https://sellfy.com/blog/gumroad-vs-payhip/)
- [Payhip vs Gumroad: Which Is Better For You In 2026?](https://payhip.com/payhip-vs-gumroad)
- [8 Best Gumroad Alternatives For 2026](https://ecommercebonsai.com/gumroad-alternatives/)
- [22 Best One Product Shopify Store Examples in 2026](https://gempages.net/ja/blogs/shopify/one-product-shopify-store)
- [Best One Product Shopify Store Examples in 2025](https://ecomm.design/best-one-product-shopify-store-examples/)
- [One Product Shopify Store: How to Build a High-Converting Store & 9 Real Examples](https://pagefly.io/blogs/shopify/one-product-shopify-store)
- [Top 10 Best AI Funnel Builders to Grow Your Sales in 2026](https://gempages.net/de/blogs/shopify/best-ai-funnel-builders)
- [AI landing page builders: 10 best tools — HubSpot](https://blog.hubspot.com/website/ai-landing-page-builder)
- [CartFlows Review](https://systeme.io/blog/cartflows-review)
- [FunnelKit — Bump/Upsell Offer Recovery](https://funnelkit.com/bump-upsell-offer-recovery/)
- [Systeme.io — Upsells and Order Bumps](https://systeme.io/learn/upsells-and-order-bumps/)
- [Klaviyo — 15 Abandoned Cart Best Practices](https://www.klaviyo.com/blog/15-abandoned-cart-best-practices)
- [Klaviyo — Create an Abandoned Cart Flow](https://help.klaviyo.com/hc/en-us/articles/115002779411-Create-an-Abandoned-Cart-Flow)
- [Search Engine Journal — Landing Page SEO Checklist](https://www.searchenginejournal.com/make-the-right-landing-page-rank-seo-checklist/253639/)
- [Loopex Digital — Landing Page SEO Checklist](https://www.loopexdigital.com/checklist/landing-page-seo-checklist)
- [Search Engine Land — Meet llms.txt, a proposed standard for AI website content crawling](https://searchengineland.com/llms-txt-proposed-standard-453676)
- [Ahrefs — What is llms.txt](https://ahrefs.com/blog/what-is-llms-txt)
- [BigCommerce — Ecommerce GEO: How to Optimize for AI-Powered Search Experiences](https://www.bigcommerce.com/blog/ecommerce-geo/)
- [GoFish Digital — Retrieval-Ready Content for Ecommerce Generative Engine Optimization](https://gofishdigital.com/blog/retrieval-ready-content-for-ecommerce-generative-engine-optimization/)
- [Nudge — Generative Engine Optimization for Commerce Brands](https://www.nudgenow.com/blogs/generative-engine-optimization-commerce-brands)
- [HubSpot — AI Search Analytics Tools](https://blog.hubspot.com/marketing/ai-search-analytics-tools)
- [Brand24 — AI Brand Visibility Tracking Tools](https://brand24.com/blog/ai-brand-visibility-tracking-tools/)
- [Ahrefs — Best AI Visibility Tools](https://ahrefs.com/blog/best-ai-visibility-tools)

---

## Part 2 — Product Requirements Document: Salescrow AI Funnel

### Problem Statement

Anyone selling **one product** — a course, an ebook, a piece of software, a single hero physical SKU — is stuck choosing between two bad options today. General storefront builders (Shopify, WooCommerce) are built for catalog browsing and dilute the one thing that makes single-product pages convert: total focus on a single buying decision. Dedicated funnel and cart tools (ClickFunnels, SamCart, ThriveCart, Systeme.io, CartFlows) fix the focus problem but hand the seller a blank canvas — they still have to write the sales copy, design the page sequence, configure order bumps and upsells, wire up SEO structured data, and connect retargeting pixels across 3–4 separate tools, by hand, with no built-in way to know if any of it is working. Our research found no existing platform that takes a single product (its name, description, price, images) and autonomously assembles a complete, SEO-indexed, pixel-instrumented, remarketing-ready funnel — then keeps testing and improving it. Every seller currently pays this one-time cost in time (days to weeks) and an ongoing cost in missed revenue (an un-optimized, un-remarketed, un-indexed page).

### Goals

1. **Time to live funnel:** A new user goes from "I have one product" to a published, checkout-ready, SEO-tagged, pixel-instrumented funnel in **under 15 minutes**, with AI generating the first draft and the human only approving/editing.
2. **Conversion lift over a baseline product page:** Funnels published on Salescrow convert at least **20% better** (checkout-start → purchase) than a single generic ecommerce product page for the same product, measured via the built-in experimentation engine, within 90 days of a funnel's launch.
3. **Tool consolidation:** **80%** of funnel owners run page, checkout, upsell/order-bump, SEO, and remarketing entirely inside Salescrow for v1-covered use cases, without needing to wire in Zapier, a separate ESP, or manual ad-pixel setup.
4. **Organic visibility, out of the box:** **50%** of published funnels are indexed with valid Product/Offer/FAQ structured data and a "Good" Core Web Vitals rating within 7 days of publish — with zero code touched by the merchant.
5. **Remarketing capture:** **90%** of visitors who reach checkout but don't convert are automatically enrolled in a remarketing sequence (email/SMS and/or synced ad audience) with zero manual flow-building.
6. **AI answer-engine readiness (directional, not committed):** every published funnel is technically citation-ready by default — structured, entity-consistent, answer-first content with AI-crawler access configured. Actual *presence* in ChatGPT/Google AI Overviews/Perplexity answers is tracked from Phase 2 onward as a leading indicator, not promised as a launch goal — this channel is too new and too volatile to commit a hard number to yet (see Part 1, §1.8, and Success Metrics).

### Non-Goals (v1)

1. **General multi-product storefronts/catalogs** — Salescrow is deliberately single-product-per-funnel (one hero SKU, plus its own bumps/upsells), not a store builder. Sellers who need a full catalog keep using Shopify/WooCommerce; Salescrow funnels can link out or embed as a landing page in front of an existing store. *(Rationale: this is the entire point of differentiation — diluting it into a general store builder re-creates the problem we're solving.)*
2. **Ad spend management / autonomous bidding** — v1 wires up pixels, events, and audience sync to Meta/Google/TikTok; it does not manage budgets or bid strategy. *(Rationale: a different product with different risk — managing someone's ad spend autonomously needs its own trust bar and is a separate roadmap item.)*
3. **Native iOS/Android apps** — v1 is a responsive web app for both the builder and the published funnel. *(Rationale: mobile-responsive web covers the buyer experience; a native merchant app is a retention feature, not a v1 requirement.)*
4. **Course/community/LMS infrastructure** (cohorts, drip content, community feeds) — digital products are delivered as downloads/license keys/access links, not as a full learning platform. *(Rationale: that's Kajabi's and Thinkific's business; building it would roughly double scope for a segment we're not targeting first.)*
5. **Public marketplace or built-in affiliate network** — no product discovery marketplace, no affiliate recruiting/management in v1. *(Rationale: needs its own trust, fraud, and payout infrastructure; premature before the core funnel loop is proven.)*
6. **Full warehouse/3PL/multi-location inventory** — v1 ships simple per-SKU stock count and "sold out" logic for physical goods, not multi-warehouse allocation or carrier-rate shopping. *(Rationale: most single-product sellers fulfill from one location; deeper logistics is a fast-follow once physical-goods demand is proven.)*
7. **Guaranteed placement or ranking inside AI-generated answers** (ChatGPT, Google AI Overviews, Perplexity, etc.) — Salescrow makes funnels technically citation-ready; it does not and cannot promise that any AI engine will surface or cite a given funnel, since that's controlled by third-party model providers, not us. *(Rationale: no honest vendor in the GEO/AI-visibility space can promise placement — this mirrors the same posture we take on classic SEO rankings.)*

### User Stories

**Persona A — Solo Product Creator / Merchant (primary)**

- As a merchant with one product and a product photo/description, I want to generate a complete funnel (landing page, order bump, upsell, checkout, thank-you page) by pasting in my product info, so that I don't have to write copy or design pages from scratch.
- As a merchant, I want the AI to suggest an order bump and a post-purchase upsell based on my product category, so that I capture extra revenue per order without researching what to offer.
- As a merchant selling a physical product, I want to set stock quantity and shipping options so that my funnel automatically shows "sold out" and stops taking orders I can't fulfill.
- As a merchant selling a digital product, I want secure, automatic delivery of a download link or license key immediately after payment, so that I don't have to fulfill orders manually.
- As a merchant, I want my funnel to publish with SEO metadata, structured data, and a sitemap entry automatically, so that I don't need to hire an SEO specialist or touch code.
- As a merchant, I want my funnel's content written so AI assistants like ChatGPT, Gemini, and Perplexity can read and cite it accurately, so that I show up when someone asks an AI for a recommendation, not just when they type into Google.
- As a merchant, I want to know whether my product gets mentioned when someone asks an AI assistant about products like mine, so that I know if that channel is working at all.
- As a merchant, I want visitors who abandon checkout to automatically receive a follow-up email/SMS sequence and be added to a retargeting audience on my connected ad accounts, so that I recover lost sales without building the flow myself.
- As a merchant, I want to see which funnel step is losing the most visitors, so that I know what to fix first.
- As a merchant, I want the AI to propose and run a specific A/B test on my underperforming step and tell me the result in plain language, so that I can improve conversion without knowing what a p-value is.
- As a merchant, I want to connect my own payment processor and ad accounts (Meta, Google, TikTok) in a few clicks, so that money and data flow to accounts I already own.

**Persona B — Growth/Marketing Operator at a Small Brand**

- As a growth operator, I want to launch a dedicated funnel for a single hero SKU (a launch, a drop, a limited run) separate from our main store, so that I can run a focused campaign without rebuilding our whole site.
- As a growth operator, I want UTM-level and ad-platform-level attribution on every funnel step, so that I know which channel is actually driving purchases.
- As a growth operator, I want to duplicate a winning funnel as a template for the next product launch, so that I don't start from zero every time.

**Persona C — Buyer (secondary, but the funnel exists for them)**

- As a buyer, I want the checkout to load fast and work on my phone without errors, so that I don't abandon my purchase out of frustration.
- As a buyer, I want a clear, honest answer to "will this actually solve my problem," via real reviews, specs, and FAQs on the page, so that I can decide with confidence.
- As a buyer who didn't finish checking out, I want to be able to opt out of follow-up emails/texts easily, so that I'm not harassed into a purchase I don't want.

**Persona D — Agency / Freelancer building funnels for clients (P1/P2 persona)**

- As an agency operator, I want to build and manage funnels for multiple client accounts from one workspace, so that I can serve several clients without juggling separate logins.

### Requirements

#### Must-Have (P0)

**AI Funnel Generation**
- Merchant provides a product name, description, price, and 1+ images (or a product URL to scrape from, where legally permitted) and receives a generated draft funnel: landing page, checkout page, thank-you page.
  - *Acceptance:* Draft is generated within 60 seconds; merchant can edit any generated text, image, or layout block before publishing; nothing publishes without explicit merchant approval.
- AI-generated copy must be factually grounded in the merchant-provided inputs only — no invented claims, certifications, or statistics not present in the source material.
  - *Acceptance:* Generated copy contains no numeric claims, awards, or guarantees absent from merchant input; a visible "review before publishing" step is mandatory and cannot be skipped.

**Funnel Builder / Editor**
- Visual editor for generated pages: text, image, button, FAQ, testimonial, and countdown-timer blocks; drag-reorder; mobile and desktop preview.
  - *Acceptance:* Edits save automatically; mobile preview accurately reflects the published mobile layout; page is usable without a tutorial for a non-technical user (validated via moderated usability test, target: 90% task completion).
- Custom domain or Salescrow subdomain support for the published funnel.

**Checkout & Payments**
- Native checkout supporting at minimum one payment processor at launch (e.g., Stripe), card payments, and order confirmation.
  - *Acceptance:* Checkout completes in a single page/flow with no redirect to a third-party domain where avoidable; failed payments show a clear, specific error and allow retry without losing cart contents.
- Digital product delivery: automatic, secure download link or license key issued on successful payment.
- Physical product basics: shipping address capture, flat or simple rate-based shipping cost, per-SKU stock count with automatic "sold out" state.

**SEO & AI Search Visibility (GEO)**
- Automatic generation of title tag, meta description, Open Graph tags, canonical URL, and Product/Offer/FAQ/Review schema markup for every published funnel.
  - *Acceptance:* Published page passes Google's Rich Results structured-data validation with zero errors.
- Automatic sitemap entry and robots directives on publish.
- Core Web Vitals target: published pages score "Good" (LCP < 2.5s, CLS < 0.1, INP < 200ms) on PageSpeed Insights for mobile, by default, with no manual optimization required.
- **Answer-first content structure:** generated page copy leads with a direct one- to two-sentence answer to "what is this" and "who is it for" immediately under the H1, with question-phrased H2/H3 headers (e.g., "What's included," "How much does it cost," "Does it work for [use case]") — the structure GEO practitioner research consistently says AI engines extract from most reliably.
  - *Acceptance:* Every generated page has a direct-answer block under the H1 and at least 3 question-phrased subheadings before publish.
- **Entity consistency check:** product name, brand, and price must match exactly across visible page text, schema markup, and metadata.
  - *Acceptance:* Automated pre-publish check blocks publishing if name/price/brand in schema don't match the visible page text.
- **AI-crawler access control:** auto-published `robots.txt` with explicit, named directives for AI crawlers (GPTBot, Google-Extended, PerplexityBot, ClaudeBot, Applebot-Extended, CCBot, Bytespider, Amazonbot, and others as they emerge), with a merchant-facing toggle to allow/block per bot. Default policy is an open question (see Open Questions).
  - *Acceptance:* Toggle state is reflected in the published `robots.txt` within 5 minutes of a change; in-product copy clearly discloses that `robots.txt` is honor-system only — some AI crawlers ignore it, and it can't distinguish "cite this" from "train on this."
- **`llms.txt` publication:** auto-generate and publish a markdown `llms.txt` summarizing product name, description, price, policies, and FAQs, regenerated on every content change.
  - *Acceptance:* File is valid markdown and labeled in-product as "best-effort / not a confirmed standard" — as of this writing no major AI platform has confirmed it uses this file to decide citations, so it ships as a free hedge, never marketed as a guaranteed visibility lever.

**Remarketing (baseline)**
- One-click install of Meta Pixel, TikTok Pixel, and Google Ads tag on every published funnel, firing standard events (PageView, ViewContent, AddToCart/InitiateCheckout, Purchase).
  - *Acceptance:* Events verified in each platform's event-testing tool before go-live; merchant does not need to touch pixel code.
- Automatic abandoned-checkout email sequence (minimum: 2-email flow at configurable delay, default 1 hour and 24 hours) with suppression logic for completed purchases.
  - *Acceptance:* Matches or exceeds the category benchmark of ~2.5–3% placed-order rate from the flow, measured 60 days post-launch.

**Analytics**
- Per-step funnel analytics: visitors, step-to-step drop-off, conversion rate, revenue, and revenue-per-visitor.
  - *Acceptance:* Dashboard reflects data with no more than 5-minute lag; numbers reconcile with payment-processor records within 1%.

#### Nice-to-Have (P1)

- AI-suggested order bump and post-purchase one-click upsell, generated from the product's category and price point, with one-click accept to add to the funnel.
- AI Growth Copilot: automatically proposes and (with merchant approval) launches A/B tests on underperforming funnel steps (headline, hero image, price presentation, CTA copy), and reports results in plain language with a statistical-confidence indicator.
- SMS remarketing channel alongside email, with consent/opt-in management built in.
- Retargeting audience sync: automatically push checkout-abandoners and purchasers as custom/lookalike audiences to connected Meta, Google, and TikTok ad accounts (sync only — not bid management; see Non-Goals).
- Funnel templates library, including "duplicate this funnel" for launching a new product from a proven structure.
- Multi-currency and localized checkout for priority markets (see Open Questions — which markets).
- Downsell path (secondary offer shown on upsell decline), matching the branching pattern seen in ThriveCart/CartFlows research.
- Team roles/permissions and multi-client workspaces for agency use (Persona D).
- AI-generated FAQ and review-solicitation content drawn from real post-purchase buyer responses (not fabricated), to build the "page as full sales brochure" pattern identified in research.
- **AI answer-engine visibility tracking:** periodically query major AI assistants (ChatGPT, Google AI Overviews/Gemini, Perplexity, Copilot, where API/terms of use allow) with category- and comparison-style prompts relevant to the merchant's product, and report whether, where, and how accurately the product is mentioned. Each check must run a prompt multiple times, not once — independent research found the same brand list repeats in under 1% of identical repeated runs — and results should be reported as a trend/range, not a single score.
- **Third-party structured-data syndication:** push the same product facts that power on-page schema (name, price, specs, review snippet) to review/comparison surfaces AI engines are documented to weight heavily, where a partner integration exists — scoped to available partnerships, not guaranteed for every merchant.

#### Future Considerations (P2)

- Ad spend/bid management (graduating from pixel/audience sync to actually running campaigns).
- Native mobile app for merchants (funnel monitoring, order notifications on the go).
- Public marketplace / built-in affiliate recruitment and payout.
- Multi-warehouse/3PL inventory and carrier-rate shopping for physical goods at scale.
- White-label/reseller mode for agencies.
- LMS-style content delivery (drip modules, cohorts) if digital-product demand pushes that direction.
- Full AI share-of-voice tracking (merchant vs. named competitors, sentiment trend over time) — the fuller version of the P1 visibility-tracking feature, once the lighter version is validated.
- Automated competitor-comparison page generation ("[Product] vs. [Competitor]") — a high-signal GEO content type per research, held back from v1 pending the legal/compliance answer on AI-authored claims about competitors (see Open Questions).

### Success Metrics

**Leading indicators (days–weeks)**
- **Activation:** % of signups who publish a live funnel within 24 hours — target 50%, stretch 70%.
- **Time to publish:** median minutes from signup to first published funnel — target under 15 minutes.
- **AI draft acceptance rate:** % of AI-generated copy/blocks kept without edit — target 60%+ (signals draft quality; tracked from week 1, reviewed monthly).
- **Checkout completion rate:** % of checkout-starts that complete payment — target 55%+, benchmarked against category checkout-conversion claims (SamCart/ThriveCart positioning).
- **SEO technical pass rate:** % of published funnels with zero structured-data errors and a "Good" Core Web Vitals score — target 90%+ at publish time.
- **AI answer-engine presence (experimental):** % of tracked funnels mentioned accurately in at least one AI-assistant response to a category-relevant prompt, sampled across repeated prompt runs — no committed target at launch; tracked from Phase 2 onward purely to establish a baseline before any target is set.

**Lagging indicators (weeks–months)**
- **Revenue per funnel:** median 90-day revenue per published funnel, segmented by digital vs. physical product.
- **Abandoned-checkout recovery rate:** % of recovered revenue from the automated remarketing sequence — target to meet or beat the ~2.5–3% category benchmark within 60 days, stretch 4%+.
- **Retention:** % of merchants still active (published funnel, non-zero traffic) at day 30 / day 90.
- **Conversion lift vs. baseline:** A/B-measured lift of Salescrow funnels vs. a control single-product page, for merchants who ran the comparison — target 20%+ at 90 days (Goal 2).
- **NPS / qualitative satisfaction**, collected at day 14 and day 60.

Measurement method: in-product analytics (funnel steps, revenue) cross-checked against payment-processor data monthly; SEO/CWV measured via automated PageSpeed Insights and structured-data validation checks run on every publish and weekly thereafter; remarketing performance pulled from ESP/SMS provider and ad-platform event data.

### Open Questions

- **(Stakeholder)** What is the monetization model — flat SaaS subscription, revenue share/transaction fee (as Payhip/Sellfy/Gumroad use), or a hybrid? This materially changes pricing-page design and which processor features (e.g., Stripe Connect) are required.
- **(Stakeholder/Finance)** Which payment processors and markets are v1 priority? The research scan didn't resolve this — if the primary market includes emerging markets (e.g., local bank transfer / mobile-money rails) alongside global card payments, processor selection and checkout UX need to account for that from day one rather than bolted on later.
- **(Legal)** What compliance review applies to AI-generated marketing copy (FTC-style substantiation requirements, regulated product categories like supplements/financial products)? Does Salescrow need a restricted-category list at launch?
- **(Legal/Privacy)** What's the data-residency and consent posture for pixel/remarketing data (GDPR, CCPA) across the markets we launch in, and who owns breach/complaint handling if a merchant misuses buyer data?
- **(Engineering)** Can product-URL scraping (to auto-populate the AI generator from an existing listing) be done within each source platform's terms of service, or should v1 require direct manual input only?
- **(Design/Engineering)** Does v1 AI generation include product imagery/video (AI-generated or enhanced), or is it copy- and layout-only with merchant-supplied media? This is a meaningful scope driver.
- **(Engineering)** What's the acceptable cost-per-funnel-generation ceiling for the underlying AI model calls, and does that change if usage scales past early adopters?
- **(Stakeholder/Engineering)** Should AI answer-engine visibility tracking (P1) be built in-house, or integrated/white-labeled from an existing AI-visibility vendor (e.g., Ahrefs Brand Radar, Semrush AI Visibility, Otterly.ai, Brand24)? This is a crowded, fast-moving category — building it ourselves may not be worth the opportunity cost against Phase 1/2 priorities.
- **(Legal/Stakeholder)** What should the *default* AI-crawler access policy be for merchant funnels — opt-in (safer on data-use consent, but zero AI visibility unless the merchant acts) or opt-out (better default visibility, but exposes merchant product data to AI training/retrieval unless they notice and change it)? This needs a documented decision, not a silent default.
- **(Stakeholder)** Is there a near-term relationship to other products in the portfolio (if any) that Salescrow should share infrastructure, payments, or customer base with, or is this a clean-sheet build?

### Timeline Considerations

- **Dependencies:** Payment-processor account approval and go-live timelines (Stripe/PayPal and any region-specific processor) are outside our control and should be started in parallel with engineering, not after. Meta/Google/TikTok developer app review for pixel and Conversions API access also has external lead time and should start early.
- **No known hard external deadline** at this stage (no contractual or seasonal commitment identified) — phasing is based on dependency order and risk reduction, not a fixed date.
- **Suggested phasing:**
  - **Phase 1 (foundation):** AI funnel generation (copy + layout from product input), checkout with one payment processor, digital delivery, basic SEO (meta/schema/CWV), per-step analytics. This alone must prove Goal 1 (time-to-publish) and give us real data to validate Goal 2 (conversion lift).
  - **Phase 2 (revenue capture):** Order bumps/upsells, physical-product shipping and stock logic, pixel install across Meta/Google/TikTok, abandoned-checkout email sequence. This phase is what proves Goals 3–5.
  - **Phase 3 (optimization loop):** AI Growth Copilot (test proposal + plain-language reporting), SMS channel, retargeting audience sync, funnel templates/duplication.
  - **Phase 4 (scale/expand):** Multi-currency/localized checkout, agency/team workspaces, downsell paths, deeper fulfillment — scoped based on what Phase 1–3 usage data says is actually needed.
- Each phase should ship to a small cohort of real merchants before the next phase starts — this PRD's goals are hypotheses, not committed numbers, until Phase 1 data exists.

---

*This PRD is a draft for review. Open questions above are genuinely unresolved and should be answered — or explicitly deferred with a named owner — before Phase 1 engineering scoping begins.*
