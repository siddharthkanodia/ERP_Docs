# PRD: Auth & User Management

## Overview
Custom JWT-based authentication with role-based access control. Multi-tenant architecture.

## Authentication Flow
- Login: Email + Password → JWT cookie (`auth_token`)
- Logout: Cookie cleared → redirect to `/login`
- Forgot Password: Email link (Supabase Auth)
- Reset Password: Token-based reset
- Change Password: Authenticated users only
- Auto logout: 30 minutes of inactivity

## Roles & Permissions
| Feature | SUPER_ADMIN | ADMIN | MANAGER | OPERATOR |
|---|---|---|---|---|
| Raw Materials | ✅ | ✅ | ✅ | ✅ |
| Production Floor | ✅ | ✅ | ✅ | ✅ |
| Work Orders | ✅ | ✅ | ✅ | ✅ |
| Finished Goods | ✅ | ✅ | ✅ | ❌ |
| Employees | ✅ | ✅ | ✅ | ❌ |
| Attendance | ✅ | ✅ | ✅ | ✅ |
| Reports | ✅ | ✅ | ❌ | ❌ |
| Settings/Users | ✅ | ✅ | ❌ | ❌ |
| Super Admin Pages | ✅ | ❌ | ❌ | ❌ |

## User Management (Admin)
- Create / Edit / Deactivate users
- Reset passwords
- 1 user = 1 company
- Email must be globally unique across all companies

## Multi-Tenancy
- Every data model scoped by `companyId`
- All server actions enforce `companyId` from session
- Super Admin can impersonate any company

## Super Admin
- Separate dashboard at `/super-admin/dashboard`
- Can create companies
- Can create/manage super admins
- Can impersonate any company (yellow banner shown)
- Exit impersonation → returns to super admin dashboard
- Multiple super admins supported

## JWT Structure
```
{
  userId: string,
  role: "SUPER_ADMIN" | "ADMIN" | "MANAGER" | "OPERATOR",
  companyId: string | null,
  impersonatedCompanyId: string | null
}
```

## Middleware (proxy.ts)
- Runs on all routes except `/login`, `/api`, `/_next`
- Verifies JWT on every request
- Enforces role-based route access
- Redirects unauthorized users to dashboard or login
