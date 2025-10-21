## Simple — Website Technical Specification (EN)

Status: draft for development handoff (single source of truth)

### 1) Context & Mission
- Slogan (H1 style): Making life simple, beyond borders.
- Explainer (SpaceX‑style): We founded Simple to make finance a borderless infrastructure for people, businesses, and AI — where money flows as easily as messages, and growth is limited only by imagination.

### 2) Brand Pillars (what must be visible in UX/copy)
- Ownership & choice: Personal Wallets or the Simple Account, no jargon.
- Simplicity & clarity: fee and ETA shown upfront; one screen — one job.
- Shared money & budgets: shared access, limits, reimbursements; corporate cards.
- Transparency & trust: status in real time; trust docs; clear availability by country.
- Programmable with control (AI): policies/limits, approvals, dry‑run, audit trail.
- Learn by doing (Academy): short tasks, Simple Points, useful habits.

### 3) Audiences & Primary Outcomes
- Consumers (Simple App): live/send/spend without borders; budgets and shared access.
- SMB/CFO (Simple Business): payments/acceptance, budgets/cards, ledger/reports.
- Developers (Simple for AI): MCP access; policies/limits; dry‑run; webhooks; SDK.

### 4) Tone & Copy Rules (enforced)
- Minimal, friendly‑professional, non‑technical. Avoid custody/self‑custody/DeFi/smart contracts.
- Use: Personal Wallets / Simple Account; “confirm in the app” instead of “keys/signatures”.
- H1 ≤ 10 words; subhead ≤ 18 words; bullets ≤ 10 words; keep verbs first.
- Always show price/time before confirmation: “Fee and ETA shown upfront”.

### 5) Information Architecture (pages)
- Home (global positioning)
- Simple Business (CFO/finance teams)
- Simple for AI (developers/integrators)
- Pricing (overview + calculator CTA)
- Updates / Releases (public cadence)
- Docs / Trust (Getting started, SLAs, Security, Status)
- Academy (Points/learning path)
- About / Careers / Contact

### 6) Page Specifications (content + components)

#### 6.1 Home
- H1: Making life simple, beyond borders.
- Subhead: Borderless finance for people, businesses, and AI — money flows like messages.
- Primary CTA: Get started (consumer) | Talk to sales (business).
- Counters: uptime %, releases/week, integrations, supported countries (auto‑updated).
- Demo: 20–30 s silent loop (intent→payment flow; budgets; shared access).
- Problem → Solution (3 cards): cross‑border delays/fees; messy budgets; automation gaps.
- How it works (3–5 steps): choose account, add funds, pay/send, share budgets, track.
- Features (6 cards): Personal Wallets; Simple Account; Card with auto‑conversion; Budgets; Shared access; Payments & Settlements.
- Business preview: invoices/acceptance, settlements, ledger/reports.
- AI preview: policies/limits, dry‑run, audit timeline, SDK.
- Social proof: logos/quotes/metrics; link to Trust.
- Pricing teaser: simple, transparent; calculator CTA.
- FAQ: availability by country, fees/FX, security, cards, refunds.
- Final CTA: Download app / Book a demo.

Copy constraints (Home):
- No technical terms; explain outcomes (“pay faster”, “share budgets”).
- Always include “Fee and ETA shown upfront”.

#### 6.2 Simple Business
- H1: Payments and accounting — in one place.
- Subhead: Invoices and acceptance, budgets and cards, ledger and reports — settle in stablecoins or EUR.
- Value blocks (with icons):
  - Invoices & Acceptance: widgets/links/hosted checkout; stablecoin/EUR settlement.
  - Budgets & Cost centers: team/project limits; rules; approvals; reimbursements with OCR.
  - Corporate cards: per‑budget cards; instant limits; freezes; MCC rules.
  - Ledger & Reports: postings; reconciliation; exports (CSV/accounting).
  - Roles & Access: shared accounts; delegated payments; audit trail.
- Proof/Trust: SLAs; security summary; availability matrix by country (link to Docs/Trust).
- CTA: Book a demo | Talk to sales.

#### 6.3 Simple for AI
- H1: The bank for people and AI agents.
- Subhead: Program payments under policies and limits — with dry‑run and a full audit trail.
- Value blocks:
  - MCP access: program payments & invoices inside policies; sandbox.
  - Safety by default: two‑step approvals; daily/amount limits; dry‑run.
  - Observability: event webhooks; audit timeline; alerts.
  - SDK & Docs: quickstart in minutes; examples.
- CTA: Get API access | Start in sandbox.

#### 6.4 Pricing
- Model principles: bank‑like % on transfers/acceptance; transparent before confirmation; tiers for business; discounts via Simple Points.
- Components: plan table (Consumer/Business), calculator CTA, FAQ on fees/limits.

#### 6.5 Updates / Releases
- Short posts (1–2/week) with artifact (screenshot/video), tags, archive.
- Public counters: releases/week; last downtime; major integrations.

#### 6.6 Docs / Trust
- Getting started (N‑minute quickstart), SLAs (PDF), Security (overview), Status page.
- Availability matrix by country: features/limits (plain language; no jargon).

#### 6.7 Academy
- Points: earn by practical tasks; spend on discounts/early access.
- Modules: short lessons; weekly “simplicity marathons”.

#### 6.8 About / Careers / Contact
- About: mission/explainer; brand pillars; press kit.
- Careers: roles; values; hiring process.
- Contact: lead form (sales), support, partnerships.

### 7) Component Library (must‑haves)
- Hero: H1, subhead, primary/secondary CTAs, counters, background video.
- Feature card: icon, title, 2‑line description, deep‑link.
- Testimonial: quote, name/title/logo, metric.
- Pricing tile: name, value bullets, “what’s included”, CTA.
- FAQ accordion.
- Country availability matrix (searchable).

### 8) SEO & Metadata
- Keyword clusters: borderless payments; shared budgets; business payments; finance automation; AI finance agents; stablecoin settlement; corporate cards.
- Title pattern: [Value] — [Unique proof] | Simple.
- Meta pattern: [Outcome in one sentence]. [Specific proof/metric]. [CTA].
- Schema.org: Organization, Product, FAQ, BreadcrumbList; OpenGraph/Twitter cards.

### 9) Analytics & Events
- Tools: GA4, GTM.
- Events: view_hero, click_cta_[home|business|ai], video_play_hero, calc_open, calc_submit, faq_open, doc_start, signup_start, lead_submit, demo_request.

### 10) Forms
- B2B lead: company, role, email, country, use‑case, volume, message.
- Demo request: name, email, company, timezone; optional agenda.
- Contact: name, email, topic, message.
- Spam protection: hCaptcha/reCAPTCHA; server validation; webhook to CRM.

### 11) Technical Requirements
- Stack: modern SSR/SSG (Next.js recommended), responsive (desktop/tablet/mobile).
- Performance: LCP < 2.5s, CLS < 0.1, Lighthouse > 90; lazy video; prefetch critical routes; optimized images (AVIF/WebP).
- Accessibility: WCAG 2.1 AA; semantic HTML; keyboard navigation.
- Internationalization: EN first; RU later (i18n‑ready architecture).
- Hosting/CDN: global CDN; caching; status page if possible.

### 12) Acceptance Criteria (done =)
- Pages delivered per specs with copy in EN; no jargon.
- Home includes counters, demo video, and pricing teaser.
- Business and AI pages include specified value blocks and CTAs.
- Docs/Trust includes quickstart, security, SLAs, and availability matrix.
- Analytics events firing; forms integrated with spam protection and webhooks.
- Performance and accessibility budgets met on key templates.

### 13) Deliverables
- Wireframes (Home, Business, AI, Pricing, Docs/Trust) + component library.
- Copy deck (EN) for all pages/blocks (H1, subheads, bullets, CTAs, FAQs).
- UI kit (colors, type, icons), asset list, demo video storyboard.
- SEO plan (clusters/titles/meta), analytics tracking plan.

### 14) Risks & Notes
- Naming conflicts for “Simple” (TM/SEO) — legal review required.
- Availability varies by country; show plain‑language matrix; avoid promises we can’t meet.
- Card program constraints (BIN/limits/MCC) — disclose clearly in FAQ/Docs.


