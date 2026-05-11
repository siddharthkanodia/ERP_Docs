# ADR-002: Authentication Strategy

**Date:** 2026  
**Status:** Accepted

## Context
Need role-based auth with multi-tenant isolation and super admin impersonation.

## Decision
Custom JWT authentication using `jose` library.

## JWT Payload
```json
{
  "userId": "string",
  "role": "ADMIN | MANAGER | OPERATOR | SUPER_ADMIN",
  "companyId": "string | null",
  "impersonatedCompanyId": "string | null"
}
```

## Middleware
- File: `proxy.ts` (renamed from `middleware.ts` for Next.js 15 compatibility)
- Runs on all routes except public paths
- Verifies JWT using `edge-auth.ts` (Edge Runtime compatible)
- Enforces role-based route restrictions

## Password Reset
- Uses Supabase Auth email for reset link delivery
- Custom reset password page in app

## Session
- Stored in HTTP-only cookie: `auth_token`
- Auto-logout after 30 minutes inactivity
- One session per user (desktop-first)
