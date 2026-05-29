# Building NotToday as Solo PM/PO Using AI-Assisted Development

*A short case study: what end-to-end ownership of an AI product looks like when there's no engineer to delegate to.*

**Live demo:** [t.me/easy_workout_plan_bot](https://t.me/easy_workout_plan_bot) — open in Telegram and try the onboarding flow.

---

## The product

NotToday is a Telegram Mini App for adaptive run-training plans. A user enters their goal (race, distance, target time), the app generates a personalized training plan using Gemini, and the plan adapts as the user logs workouts.

I built it as solo PM/PO using AI-assisted development tools. I owned scope, monetization, and analytics. AI architecture patterns (the diff format, predefined session types) were Claude-surfaced and I accepted them as PM — they weren't my technical inventions. Engineering — the actual TypeScript, React, Supabase schema work — was driven by Claude and Codex with me in the loop for scope, review, and acceptance.

## What I owned end-to-end

### Scope

- **The "today-first" UX principle.** Most run-training apps make users navigate to a calendar, find today, and tap through. I decided the home screen should show today's workout, period. Everything else lives behind navigation. This decision shaped the schema, the routes, and the AI plan-generation interface.

- **The AI "diff" architecture.** When the model adjusts a plan based on user feedback, it doesn't rewrite the whole plan — it proposes structured diffs (this session moved, this session intensity reduced) that the app applies. This is a product decision masquerading as an architecture decision: the diff format constrains what the model can do, which constrains how bad an adaptation can be.

- **Predefined session types.** Ten session templates (easy run, tempo, intervals, etc.) instead of free-form prompts. This constrains the model output to a known vocabulary and gives the UX a stable surface to render against.

### Monetization

- **Telegram Stars** for in-app payment integration. Live in the product.
- **Researched payment-provider options** for premium-tier flows beyond Telegram Stars — QR-based and bank-card flows (Stripe + RU acquiring), scoped trade-offs around contract setup and fee structures.
- **Pricing model thinking** around what's premium vs. free — active discussion, not a solved question.

### Analytics

- **Google Analytics** for acquisition tracking
- **PostHog** for product funnels and retention cohorts
- The decision to use both: GA is what marketing-channel partners expect; PostHog is what I needed for product decisions.

### AI architecture decisions

- **Gemini for plan generation** (chosen for cost + speed at small scale)
- **Structured JSON output** from the model, enforced server-side before the diff is applied
- **No demo / no fallback** — every plan goes through the real model. Faster to iterate on prompt quality when the experience is never "fake."

## What I delegated to AI-assisted development

- All TypeScript and React component code
- Supabase Edge Function implementation (Hono + Deno runtime)
- Database schema implementation (9 tables, designed by me at the conceptual level, expressed in SQL via Claude)
- Test scaffolding
- Telegram Web App SDK integration code

I read every PR's worth of changes. I made acceptance calls. I did not write the code from scratch.

## What this case study is evidence of

For an AI Product Manager role specifically:

- **"You've gone past ChatGPT in the browser"** — yes, this is the AI-assisted development workflow as the engineering loop, not a feature
- **"Comfortable with LLM APIs"** — Gemini API integration is the product, not a side feature
- **"Prompt engineering, structured outputs"** — the structured-JSON diff format is the core of the product architecture
- **"Strong product instincts — opinionated about UX"** — the today-first principle, the diff architecture, the predefined session types are all opinionated calls I'd defend in a product review

## What I'd do differently

1. **Faster public launch.** I optimized polish before getting the product into more hands. The right move was to ship the rough version sooner and let user feedback drive the polish priorities.

2. **Eval rubric for AI plan quality.** I have rough sense of "good plan" vs. "bad plan" but no formalized rubric. Same lesson as case study #02: the eval framework is the delivery framework. I should have built one for myself.

3. **Stronger initial monetization hypothesis.** I integrated payments fast, but the question "what specifically converts free→paid in this product" wasn't sharp enough at integration time. Pricing thinking should have come before payment integration, not after.

## Honest caveat

This product is shipped but not yet at meaningful scale. The case study is evidence of end-to-end ownership as solo PM/PO, not evidence of product-market fit. Those are different things and I won't conflate them.