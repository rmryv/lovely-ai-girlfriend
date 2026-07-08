# AI Companion App — Product & Technical Plan

A paid Android app offering an AI companion ("AI girlfriend") with long-term memory,
built and run by a solo developer.

## Stack (decided)

| Layer | Choice | Why |
|---|---|---|
| Mobile app | Flutter | One codebase for Android now + iOS later; great for chat UIs |
| Backend | Supabase (Postgres + Auth + pgvector + Edge Functions) | Auth, database, vector search, and serverless functions in one service |
| LLM | OpenRouter (proxied through backend) | One API, many models; permissive models suitable for romantic roleplay; pay-as-you-go |
| Embeddings | Gemini embedding API | OpenRouter doesn't cover embeddings; Gemini has a generous free tier |
| Payments | Google Play Billing via RevenueCat | Play Billing is mandatory for in-app digital subscriptions; RevenueCat removes the pain |
| Distribution | Google Play Store | $25 one-time developer account |
| Voice (later) | ElevenLabs | Premium upsell, not v1 |

**Security rule:** the OpenRouter API key lives only in Supabase Edge Functions.
The app never talks to OpenRouter directly.

## v1 Screens

1. **Onboarding** — 18+ age gate, Google sign-in, companion creation (name, avatar, personality).
2. **Chat** — the core product. Streaming responses, typing indicator.
3. **Companion profile** — avatar/bio + "what she remembers about you" (memory viewer).
4. **Paywall** — free tier (~10–20 messages/day); subscription = unlimited + better model + deeper memory.
5. **Settings** — manage subscription, privacy policy, delete account + all data.

## Long-term memory design (three layers)

The retention feature. All of it fits in Supabase.

1. **Working memory** — last ~20–50 turns passed verbatim in the prompt.
2. **Semantic memory (profile)** — small structured table of durable facts
   (name, job, family, pets, preferences, relationship milestones). Always injected
   into the system prompt (~a few hundred tokens). Fact extraction runs as a
   background LLM call after each session and **upserts** — contradictions supersede
   old facts (kept with timestamps) rather than duplicating them.
3. **Episodic memory (diary)** — per-session third-person summaries with embeddings
   in pgvector. Retrieved top-k by relevance (score = recency × importance × relevance)
   and injected only when above a similarity threshold.

Maintenance: importance scoring at write time ("mom has cancer" never decays,
"had pasta for lunch" does), periodic consolidation of duplicate episodes,
relative timestamps in prompts ("about two months ago you mentioned…").

Prompting note: instruct the model to use memories naturally — reciting facts
reads creepy, not caring.

v1 ships layers 1–2 plus rolling session summaries; vector retrieval is v2.

## Payments

- Google Play Billing is **required** for in-app digital subscriptions — no Stripe
  in-app; violating this gets the app removed.
- Google's cut: 15% (up to $1M/year).
- Integrate via RevenueCat (free until ~$2.5K/mo tracked revenue): receipt
  validation, subscription state, one-call entitlement checks; makes iOS/web trivial later.

## Compliance & safety (Play reviewers check these)

- **Content policy**: Play prohibits sexually explicit apps. Position as romantic
  companion (conversation, romance, emotional connection); enforce a boundary in
  the system prompt; keep listing/screenshots clean.
- **Crisis handling**: on self-harm signals, respond caringly and surface a helpline.
- **Privacy**: privacy policy (required), working delete-everything button, no
  analytics SDKs touching message content. Chat logs here are highly sensitive.
- **Age gate**: 18+.
- New personal Play accounts require 12+ testers for 2 weeks of closed testing
  before public release — start recruiting early.

## Running costs

| Item | Cost |
|---|---|
| Play developer account | $25 one-time |
| Supabase | $0 (build) → $25/mo (Pro at launch) |
| OpenRouter | ~$0.01–0.05 per active user per day |
| RevenueCat | free until ~$2.5K/mo revenue |
| Google Play fee | 15% of revenue |

## Build order

1. Flutter chat UI ↔ Supabase Edge Function ↔ OpenRouter (streaming). Working companion.
2. Auth, message persistence, v1 memory (profile facts + session summaries).
3. RevenueCat paywall + free-tier daily limit enforced server-side.
4. Closed testing on Play (12 testers / 2 weeks).
5. Public launch.
6. v2: vector-retrieval memory, voice messages (ElevenLabs), avatar images — premium upsells.
