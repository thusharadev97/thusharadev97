# Thushara Sanjeewa Ekanayake — TrafficWork

**Founder @ TrafficWork & CoreLead Media** · Senior full-stack systems architect · Sri Lanka (remote-first for US / UK / EU teams)

I fix production boundaries in AI-built SaaS — **Supabase RLS and PostgreSQL 42501 rescues**, **Stripe webhook idempotency**, **AI agent guardrails**, and **SaaS handover / ownership audits** — with reproducible evidence, not promises.

[traffiwork.online](https://traffiwork.online) · [LinkedIn](https://www.linkedin.com/in/thusharadev) · [Contra](https://contra.com/thusharadev) · [Medium](https://medium.com/@thush97) · [info@coreleadmedia.com](mailto:info@coreleadmedia.com)

---

## What I do — TrafficWork (fixed-scope SaaS audits & rescues)

- **Supabase RLS / PostgreSQL 42501 rescue** — tenant isolation, table grants, row-level security policies, narrow-grants migration
- **Stripe webhook idempotency & payment reconciliation** — duplicate charge prevention, deterministic idempotency keys, UNKNOWN ledger state
- **AI agent guardrails & permissions** — tool boundaries, approval gates, model-call spending limits
- **Handover & ownership audits** — GitHub repo, Supabase org, Vercel/domain, Stripe Account Owner, API keys and recovery paths
- **Day-1 architecture & security review** — multi-tenant boundaries, data access, integrations before scale
- **Technical SEO & GEO** — crawlability, Core Web Vitals, JSON-LD schema, AI-search readiness (ChatGPT, Perplexity citations)

**CoreLead Media** — US/UK performance marketing and lead-gen infrastructure on Everflow (auto insurance, personal loans, debt, solar, roofing, home services).

Starting prices for fixed-scope work: **$99** diagnostic · **$149** SEO/GEO snapshot · **$199** RLS/42501 rescue · **$299** Day-1 architecture review.

## Evidence, not adjectives

- **10+ production-focused technical teardowns** with evidence labels (Verified / Vendor-reported / Reported / Hypothetical / Pattern)
- **48-hour turnaround** on narrowly scoped Supabase RLS / PostgreSQL 42501 rescue audits
- [The 42501 Trap — Supabase RLS / grant failure](https://medium.com/@thush97/the-42501-trap-how-a-one-line-ai-fix-turns-a-safe-by-default-supabase-table-back-into-a-public-one-116c4e403516)
- [The Day-1 Architecture for AI SaaS](https://medium.com/@thush97/the-day-1-architecture-for-ai-saas-the-boundaries-that-prevent-a-month-6-rescue-aaf98fa76e87)
- Feature: [The Startup — The Sri Lankan Founder Who Tests AI-Built Apps as if They Will Fail](https://thestartup.ge/articles/the-sri-lankan-founder-who-tests-ai-built-apps-as-if-they-will-fail)

## Open-source & public work

- Architectural feedback credited in [capi-dedup-gateway](https://github.com/paulistar/capi-dedup-gateway) (MIT, TypeScript/Hono) — two-state `PROCESSING → SENT` lease deduplication, PostgreSQL `UNIQUE (pixel_id, event_name, event_id)` + transactional outbox backing, and fail-loud single-replica guards for in-memory stores.
- [rls-42501-test](https://github.com/thusharadev97/rls-42501-test) — fresh-project reproduction of the Supabase PostgreSQL 42501 grant/RLS failure (anon + two-tenant JWT tests, safe narrow-grants migration).
- [rls-callcheck](https://github.com/thusharadev97/rls-callcheck) — finds supabase-js calls that Postgres RLS policies and grants will reject (42501) or silently turn into no-ops.

## Working principles

- Prompts are never a security boundary.
- Evidence before claims; labels on every finding.
- Fixed quote after scope; milestones before work.
- You own your code, domain and keys.

## Specializations

Supabase RLS · PostgreSQL 42501 · row-level security · multi-tenant isolation · Next.js 15 security audit · TypeScript / Prisma · Stripe webhook idempotency · Stripe double charge fix · payment reconciliation · AI agent guardrails · LLM tool permissions · SaaS handover audit · GitHub / Supabase / Vercel / Stripe ownership transfer · Day-1 architecture review · technical SEO · GEO (Generative Engine Optimization) · Everflow · US lead generation · remote Sri Lanka developer · TrafficWork · CoreLead Media

## Contact

For a fixed-scope audit or rescue: **info@coreleadmedia.com** · [traffiwork.online](https://traffiwork.online) — reply within 24h, fixed quote after scope, milestones before work.
