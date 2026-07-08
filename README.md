# Chaitanya Innamuri — Project Portfolio

Two solo-built, full-stack AI products — each taken from idea to a deployed, working app. Case studies below cover the product thinking and engineering decisions in depth without exposing the underlying source code.

---

## LifeOps — AI Family Health Agent

Upload a lab report — over WhatsApp or the web — and get an AI-read, trend-aware, plain-English health summary for any member of your family.

**Highlights:** multi-step AI reasoning agent (not a single LLM call) that factors in trend history and medications before responding · ~90% LLM cost reduction via prompt caching and payload trimming · Postgres Row Level Security for real multi-tenant data isolation · WhatsApp as the primary interface via Twilio.

**Stack:** Next.js 16 · React 19 · TypeScript · Supabase (Postgres + RLS) · Anthropic Claude · Twilio WhatsApp API · Tailwind CSS

| Health Timeline | Lab Report Upload & AI Analysis |
|---|---|
| ![LifeOps Health Timeline](images/lifeops-health-timeline.png) | ![LifeOps Lab Reports](images/lifeops-lab-reports.png) |

**[Full case study →](https://github.com/cinnamuri9-dev/lifeops-case-study)**

---

## DealmindAI — AI Copilot for Venture Analysts

Upload a pitch deck, get an IC-ready investment memo back in under 5 minutes — startup profile, team/market/traction scoring, risk flags, diligence questions, and a full memo, generated automatically.

**Highlights:** schema-constrained LLM extraction turning messy deck text into structured, storable, scoreable data · a real relational deal-pipeline data model (deals → documents → analyses) with full-text search, not a single-call demo · async background analysis with frontend polling so uploads don't block the UI · shipped as a live deployed app (Vercel + Railway) with production hardening.

**Stack:** Next.js 15 · TypeScript · Tailwind CSS · FastAPI · Python · Supabase (Postgres + RLS) · Anthropic Claude · PyMuPDF · Clerk

![DealmindAI Landing Page](images/dealmindai-landing.png)

**[Full case study →](https://github.com/cinnamuri9-dev/dealmindai-case-study)**
