# PRD: Employees & Attendance Module

## Overview
Manages employee records, daily attendance, and leave tracking.

## Pages
| Page | Route | Type |
|---|---|---|
| Employees List | `/employees` | Server Component |
| Add Employee | `/employees/new` | Client Component |
| Edit Employee | `/employees/[id]/edit` | Client Component |
| Employee Attendance | `/employees/[id]/attendance` | Client Component |
| Employee Leaves | `/employees/[id]/leaves` | Client Component |
| Attendance Dashboard | `/attendance` | Server Component |

## Employee Fields
- Name, Email, Phone
- Department
- Employment Type: PERMANENT / DAILY
- Status: ACTIVE / INACTIVE
- Deactivation retains data for audit

## Attendance
- Statuses: PRESENT, ABSENT, HALF_DAY, LEAVE
- Logged per employee per day
- Accessible from employee detail page

## Leave Management
- Leave Types tracked
- Fields: Start Date, End Date, Total Days, Reason (optional), Notes (optional)

## Database Models
```prisma
enum EmploymentType {
  PERMANENT
  DAILY
}

enum EmployeeStatus {
  ACTIVE
  INACTIVE
}

enum AttendanceStatus {
  PRESENT
  ABSENT
  HALF_DAY
  LEAVE
}
```
