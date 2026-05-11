# System Architecture

## Overview
Single-tenant-per-company SaaS ERP with multi-tenant data isolation enforced at the application layer.

## Request Flow
```
User Browser
    ↓
erp.kanodiapackaging.com (CNAME → Vercel)
    ↓
Vercel Edge Network
    ↓
proxy.ts (Middleware) — JWT verification + role check
    ↓
Next.js App Router (Server Components / Client Components)
    ↓
Server Actions (actions/*.ts) — companyId scoped
    ↓
Prisma Client → Supabase PostgreSQL
```

## Folder Structure
```
manufacturing-erp/
├── app/
│   ├── (dashboard)/          # All authenticated app routes
│   │   ├── raw-materials/
│   │   ├── finished-products/
│   │   ├── production/
│   │   ├── production-floor/
│   │   ├── employees/
│   │   ├── attendance/
│   │   ├── reports/
│   │   ├── settings/
│   │   └── dashboard/
│   ├── (super-admin)/        # Super admin routes
│   │   └── super-admin/
│   ├── auth/                 # Auth routes (callback, logout)
│   ├── login/
│   └── page.tsx              # Root → redirects to /login
├── actions/                  # Server Actions (all companyId scoped)
├── components/               # Shared UI components
│   ├── ui/                   # Radix/shadcn primitives
│   ├── sidebar.tsx
│   └── reports/
├── lib/
│   ├── prisma.ts             # Prisma client singleton
│   ├── auth.ts               # JWT sign/verify
│   └── edge-auth.ts          # Edge-compatible JWT verify
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── docs/                     # Feature specs
├── proxy.ts                  # Next.js middleware (renamed)
└── next.config.ts
```

## Multi-Tenancy Model
- Every model has `companyId` field
- `getAuthSession()` extracts `companyId` from JWT
- All server actions pass `companyId` to every Prisma query
- Super Admin uses `impersonatedCompanyId` to act as any company

## Rendering Strategy
- Server Components: All data-fetching pages (dashboards, ledgers, reports)
- Client Components: All forms with interactivity (new, edit, receive, dispatch)
- `'use client'` only when hooks or browser events are needed
