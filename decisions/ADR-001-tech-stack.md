# ADR-001: Technology Stack Selection

**Date:** 2026  
**Status:** Accepted

## Context
Building a lightweight manufacturing ERP for a small business. Key constraints:
- Zero infrastructure cost
- Fast development (solo developer + AI)
- Must be maintainable long-term

## Decisions

### Next.js 15 (App Router)
**Chosen over:** Remix, plain React, Vue  
**Reason:** Server Components reduce client bundle, App Router enables clean data fetching patterns, Vercel deployment is seamless.

### Prisma 6 (NOT 7)
**Reason:** Prisma 7 has breaking syntax changes. Locked to 6.x for stability.

### Supabase (PostgreSQL)
**Chosen over:** PlanetScale, Railway, Neon  
**Reason:** Free tier is generous, built-in auth (partially used), familiar PostgreSQL.

### Custom JWT Auth (not Supabase Auth)
**Reason:** More control over session structure (companyId, impersonation). Supabase Auth used only for password reset emails.

### Radix UI + shadcn Vega Preset
**Chosen over:** MUI, Chakra, Ant Design  
**Reason:** Zero cost, full styling control, Vega preset suits business/dashboard aesthetic.

### Vercel (Free Tier)
**Chosen over:** Railway, Render, Fly.io  
**Reason:** Native Next.js support, automatic deployments from GitHub, free SSL.

### Multi-Tenancy: Application-Level (companyId)
**Chosen over:** Schema-per-tenant, DB-per-tenant  
**Reason:** Free tier constraints. Single DB, all models scoped by companyId.

## Trade-offs Accepted
- `xlsx` library has known vulnerabilities (no fix available) — acceptable for internal use
- `postcss` bundled in Next.js has moderate vulnerability — cannot fix without downgrading Next.js
- Free tier limits: 500MB DB, 100GB bandwidth/month on Vercel
