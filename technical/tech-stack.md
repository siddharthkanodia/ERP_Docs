# Tech Stack

## Core Framework
| Layer | Technology | Version |
|---|---|---|
| Framework | Next.js (App Router) | 15.5.16 |
| Language | TypeScript | Latest |
| Build Tool | Turbopack | Bundled with Next.js |

## Database & ORM
| Layer | Technology | Notes |
|---|---|---|
| Database | PostgreSQL (Supabase) | Free tier |
| ORM | Prisma | 6.x (NOT 7) |
| Connection | PgBouncer (Transaction Mode) | Port 6543 for Vercel |
| Direct Connection | Session Mode | Port 5432 for migrations |

## UI & Styling
| Layer | Technology | Notes |
|---|---|---|
| Component Library | Radix UI Primitives | Base components |
| Preset | shadcn/ui (Vega preset) | Business/dashboard aesthetic |
| Styling | Tailwind CSS | Utility-first |
| Icons | Lucide React | Consistent icon set |
| Charts | Recharts | Report visualizations |
| Date Handling | date-fns | Formatting and manipulation |

## Auth
| Layer | Technology |
|---|---|
| Auth Strategy | Custom JWT (jose library) |
| Token Storage | HTTP-only cookie (`auth_token`) |
| Edge Verification | `lib/edge-auth.ts` via `jwtVerify` |
| Password Hashing | bcrypt |

## Infrastructure
| Layer | Technology | Cost |
|---|---|---|
| Hosting | Vercel | Free tier |
| Database | Supabase | Free tier |
| Domain | Wix (kanodiapackaging.com) | Existing |
| Subdomain | erp.kanodiapackaging.com | CNAME → Vercel |

## Key Environment Variables
```
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
DATABASE_URL          # pgbouncer=true, port 6543
DIRECT_URL            # port 5432, no pgbouncer
JWT_SECRET
```
