# Deployment Guide

## Production Environment
- **URL:** https://erp.kanodiapackaging.com
- **Platform:** Vercel (Free Tier)
- **Database:** Supabase (Free Tier, ap-northeast-2 region)
- **Code Repo:** https://github.com/siddharthkanodia/ERP

## DNS Configuration
- Domain registrar: Wix
- CNAME record: `erp` → `de30b5eaa095d026.vercel-dns-017.com`
- SSL: Auto-provisioned by Vercel (Let's Encrypt)

## Vercel Environment Variables
| Variable | Description |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key |
| `DATABASE_URL` | PostgreSQL URL with pgbouncer=true (port 6543) |
| `DIRECT_URL` | PostgreSQL direct URL (port 5432) |
| `JWT_SECRET` | Secret for signing JWT tokens |

## Deployment Process
1. Push to `main` branch on GitHub
2. Vercel auto-deploys on every push
3. Build command: `npm run build` (Next.js build)
4. After env var changes: manual redeploy required

## Database Migrations
```bash
# Generate Prisma client
npx prisma generate

# Push schema changes to Supabase
npx prisma db push

# Run seed (super admin setup)
npx ts-node --compiler-options '{"module":"CommonJS"}' prisma/seed.ts
```

## Known Issues & Resolutions
| Issue | Resolution |
|---|---|
| Next.js vulnerability warning | Upgraded to 15.5.16 |
| `reactCompiler` config error | Removed from next.config.ts |
| 403 on custom domain | DNS CNAME misconfigured → fixed |
| Middleware not running | Renamed to proxy.ts (Next.js 15 compat) |
| JWT env var mismatch | Renamed JWT_token → JWT_SECRET on Vercel |
| Prisma Decimal serialization error | Converted Decimal to Number before passing to client |
