# Securing CipherAI: Architecture Decisions Behind a Production AI Platform

**A security case study by Badathala Jaisurya, Founder, CipherAI**

> **Suggested repo name:** `cipherai-security-case-study`
> **Suggested file name:** `CIPHERAI-SECURITY-CASE-STUDY.md` (repo root, so GitHub renders it as the landing page)
> **Suggested title everywhere (LinkedIn, resume link, GitHub):** *"Architecture Decisions Behind a Production AI Platform: A CipherAI Security Case Study"*

---

## TL;DR

CipherAI (cipherai.in) is a live, multi-product SaaS platform — AI chat, cybersecurity education, developer tools, a job portal, hackathons, and certificate issuance — that I designed, built, and operate as a solo founder-engineer. This case study walks through the real security-relevant architecture decisions in the codebase: multi-layer admin authorization, per-action rate limiting, a credit-based abuse-prevention economy, scoped AI system prompts, and file-storage separation — along with an honest audit of what's still a gap and how I'm closing it. Every control described here is read directly from the running codebase, not written from memory.

---

## 1. System Overview

**Stack:** React 19, Vite, TypeScript, Tailwind CSS, Framer Motion (frontend) · Clerk (auth) · Firebase Firestore + Firebase Storage + Supabase Storage (data) · OpenRouter (LLM routing) · Razorpay (payments)

**Surface area:** the app is organized around distinct trust zones —
- **Public marketing/education routes** (`/home`, `/services`, `/about`) — no auth required
- **Authenticated user routes** (`/chat`, `/dashboard`, `/profile`, `/buy-credits`) — require a logged-in Clerk session
- **Admin routes** (`/admin/*`: users, transactions, enquiries, jobs, applications, hackathons, certificates) — require authenticated *and* explicitly privileged access
- **AI-facing surface** — a scoped support assistant (HelperBot) plus a full multi-model chat product where users select from several OpenRouter-routed LLMs

Reasoning about the platform as these four zones, rather than as one flat app, is what shaped most of the decisions below.

---

## 2. Authorization: Two-Layer Admin Verification

The riskiest part of any admin panel is a broken or spoofable "is this user an admin" check. CipherAI's `AdminLayout` implements this deliberately as two independent layers rather than one:

```ts
function isAdminUser(user): boolean {
  // Layer 1 — Clerk publicMetadata (server-set, cannot be spoofed)
  if (user.publicMetadata?.role === 'admin') return true
  // Layer 2 — env var fallback (dev only)
  const envEmails = (import.meta.env.VITE_ADMIN_EMAILS ?? '')
    .split(',').map(e => e.trim().toLowerCase())
  return envEmails.includes(user.emailAddresses?.[0]?.emailAddress?.toLowerCase())
}
```

**Why this design matters:** the primary check reads `publicMetadata`, which is set server-side through Clerk and cannot be edited by the client — a user cannot grant themselves admin by tampering with local state or a JWT claim they control. The env-var fallback exists purely for local development convenience and is explicitly commented as such, rather than left undocumented (a common source of "wait, why does this work in prod" confusion later).

The layout also handles the three states a check like this actually has — *loading*, *authenticated-but-unauthorized*, and *unauthenticated* — with distinct UI for each, rather than a single blanket redirect. That distinction matters: collapsing "not logged in" and "logged in but not admin" into the same response can leak information about which state caused the denial.

**What I'd still improve:** this check runs client-side, which is correct for UX gating (hiding the panel) but not sufficient on its own — every admin *action* (issuing a certificate, editing a transaction) needs the equivalent check re-verified against Firestore/Supabase rules server-side, so a client-side bypass can't reach real data. This is the single highest-priority hardening item on my list (see §6).

---

## 3. AI Integration: Scoped Prompts and Model-Tier Cost Control

The AI layer runs through a single abstraction (`lib/ai.ts` → `lib/openrouter.ts`) rather than calling OpenRouter ad hoc from multiple components. That centralization is itself a security decision: one place to add guardrails, one place to change providers, one place to reason about what data leaves the app.

**Scoped system prompts.** The support assistant (HelperBot) is explicitly boundaried:

> *"You help visitors with questions about: AI chat, cybersecurity courses, developer tools, job portal... Never make up pricing or features you're unsure about."*

This is a deliberately narrow instruction surface — the assistant is told what it's *for*, which gives a jailbreak attempt a much smaller "legitimate-looking" space to hide in than an unscoped general assistant would.

**Model-tier cost control doubles as abuse control.** `OPENROUTER_MODELS` exposes both free-tier models (Gemma, Llama 3.3, GPT-OSS) and paid, credit-metered models (GPT-4o, Claude Haiku, Gemini Flash) with an explicit `creditCostPer1k` on each. Gating expensive models behind the credit system isn't just a monetization choice — it's what prevents a single user (or bot) from running unbounded, costly inference against the platform.

**What I'd still improve:** the OpenRouter API key is currently a `VITE_`-prefixed environment variable, which Vite bundles into the client-side JavaScript by design. That's an architectural trade-off inherent to calling a paid LLM API directly from a single-page app rather than through a backend proxy — anyone can extract the key from the built bundle. The fix is a thin serverless function (Firebase Functions or similar) that holds the key server-side and proxies chat requests, so the browser never sees it. This is now my top infrastructure item, ahead of new feature work.

---

## 4. Rate Limiting and Abuse Prevention

Every sensitive action has its own configured rate limit, not a single global one:

| Action | Limit | Window | Block duration |
|---|---|---|---|
| AI chat | 15 requests | 60s | 30s |
| AI tutor | 20 requests | 60s | 20s |
| Form submission | 3 requests | 60s | 120s |
| Tool execution | 30 requests | 60s | 10s |
| Image generation | 10 requests | 60s | 30s |
| Login attempts | 5 requests | 5 min | 5 min |

Per-action tuning like this matters: a login-attempt limit needs a long block window to blunt credential stuffing, while a "run this dev tool" limit can be generous since the cost of abuse is much lower. Blocking on top of throttling (not just slowing requests down, but actively locking out the action for a cooldown) is what makes the limit meaningful rather than just a rate reduction.

An anonymous fingerprint (`getAnonymousId`) extends rate limiting to unauthenticated visitors too, so the limits aren't only enforced after signup — a common gap that lets abuse happen entirely pre-auth.

**What I'd still improve, and I'm flagging this directly:** the current implementation stores rate-limit state in `sessionStorage`/`localStorage` on the client. That's correct for UX (instant feedback, no round trip) but it means the limit is enforced by code the *user's own browser controls* — clearing storage or using a fresh incognito session resets it. It's a legitimate first line of defense against accidental abuse and casual scripting, but it is not a security boundary against a motivated attacker. The credit-balance system (§3, §5) is what actually backstops this for paid-model usage; for free-tier and unauthenticated actions, moving enforcement to a server-side store (Firestore counters or a dedicated edge function) is next on the roadmap.

---

## 5. Economic Abuse Prevention: The Credits System

Rather than a flat "N free messages," CipherAI runs a daily-reset credit economy:

```ts
export const FREE_DAILY = 100   // credits added each midnight IST
export const FREE_MAX   = 1000  // cap on accumulated free credits
// paidBalance has NO cap
```

Free credits top up daily but cap at 1000 — so idle accumulation can't be hoarded and spent in a single burst, while active users aren't punished for using the product daily. Paid balance is uncapped and separate, so a paying customer is never rate-limited by the same ceiling as a free user. Timezone-aware reset (IST) avoids the reset-time ambiguity that causes support tickets on global platforms with a naive UTC cutoff.

**What I'd still improve:** like the rate limiter, current balance state is read from `localStorage` with a versioned key (`cipher_credits_v3_${uid}`) — the versioning shows this has already been iterated on for correctness, but the same client-trust caveat applies. Paid balance in particular should be the source of truth in Firestore, with the client treated as a read cache, not the ledger of record.

---

## 6. Data & File Storage

Small files (resumes under 700KB) fall back to base64 storage directly inside a Firestore document when Firebase Storage isn't configured — a pragmatic degrade-gracefully choice for early-stage deployments, with the size ceiling explicitly enforced in code (`if (file.size > 700 * 1024) return null`) rather than left to fail silently against Firestore's 1MB document limit. Larger files and general uploads route to Supabase Storage instead, keeping binary data out of the primary document database.

**What I'd still improve:** I don't currently maintain a `firestore.rules` file in the repository, meaning access rules live in the Firebase console rather than in version control. For a platform handling resumes, certificates, and admin-only collections, rules-as-code (checked into the repo, reviewed like any other change) is a meaningful integrity improvement over console-managed rules that can drift silently — this is the second item on my hardening roadmap alongside the backend AI proxy.

---

## 7. Threat Model Summary

| Threat | Primary control today | Planned improvement |
|---|---|---|
| Unauthorized admin access | Clerk `publicMetadata` role check | Server-side re-verification on every admin write |
| AI credential exposure | N/A (client-bundled key) | Backend proxy for OpenRouter calls |
| Rate-limit / credit bypass | Client-side throttling + capped free tier | Server-side counters as source of truth |
| Unscoped AI misuse | Narrow, purpose-bound system prompts | Add prompt-injection pattern detection layer |
| Data access drift | Manual Firebase console rules | `firestore.rules` checked into version control |

---

## 8. Lessons Learned

1. **A security case study is more credible when it names real trade-offs, not just controls that worked.** Every one of the "what I'd improve" notes above came from re-reading my own code with an auditor's eye rather than a builder's eye — the two produce very different assessments of the same codebase.
2. **Client-side enforcement (rate limits, credits, admin gating) is a UX layer, not a security boundary, unless backed by a server-side source of truth.** CipherAI gets this partially right (Clerk's server-set metadata for admin) and partially incomplete (localStorage-based rate limits and credits) — and knowing exactly where that line sits is the actual skill.
3. **Writing this case study surfaced a real, actionable finding** (a credential committed to `.env.example` instead of a placeholder) that a casual glance at a running app would never reveal — which is itself the argument for doing security self-audits as a habit, not just when something breaks.
4. **Scoping the AI's system prompt narrowly is cheap and effective.** It cost nothing to write a bounded prompt instead of an open-ended one, and it meaningfully shrinks the space a prompt-injection attempt has to work with.

---

## 9. Roadmap

1. Move the OpenRouter API key behind a backend proxy so it's never shipped to the client
2. Check `firestore.rules` and Supabase RLS policies into version control, matched to the access model already enforced in the UI
3. Migrate rate-limit and credit-balance enforcement to a server-side source of truth, keeping localStorage purely as a UX cache
4. Add a lightweight prompt-injection detection layer in front of the AI chat surface (the seed of the standalone `llm-prompt-guard` project)
5. Add structured logging for blocked/rate-limited requests to move abuse handling from reactive to data-driven

---

## About the Author

Badathala Jaisurya is the founder of CipherAI, a live SaaS platform for AI and cybersecurity education, registered in both the UK and India. He holds the Certified Ethical Hacker (CEH) credential from EC-Council and has completed DeepLearning.AI's *Red Teaming LLM Applications*. He is currently focused on AI security engineering — building tools for prompt injection defense and LLM agent red-teaming — and is open to remote AI Security Engineer opportunities.

[LinkedIn](https://www.linkedin.com/in/badathala-jaisurya-7b985a224/) · [GitHub](https://github.com/jaisurya93945) · [cipherai.in](https://cipherai.in)
