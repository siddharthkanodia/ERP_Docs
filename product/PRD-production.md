# PRD: Production Module (Work Orders)

## Overview
Manages work orders for manufacturing. Tracks planned vs actual production.

## Pages
| Page | Route | Type |
|---|---|---|
| Work Orders Dashboard | `/production` | Server Component |
| New Work Order | `/production/new` | Client Component |
| Work Order Detail | `/production/[id]` | Client Component |

## Work Order Dashboard
- Table: Work Order ID, Finished Product, Planned Qty, Produced Qty, Status, Created Date
- Each row clickable → detail page

## Create Work Order
- Fields:
  - Finished Product (dropdown)
  - Planned Quantity
  - Raw Material Types used (multi-select, no quantity — type linkage only)
- Validations: Planned quantity > 0

## Work Order Detail / Ledger
- Header: Finished Product, Planned Qty, Status (editable)
- Production Entries table: Date, Quantity Produced, Notes
- Add new production entry inline
- Edit/Delete existing entries
- Raw material types linked (non-editable labels)

## Status Logic
- `IN_PROGRESS` → default on creation
- `COMPLETED` → auto when produced >= planned OR user manually marks complete
- `CANCELLED` → manual only, no reason required
- Planned quantity cannot be reduced below already produced quantity

## Key Business Rules
- Raw materials are NOT issued per work order
- Raw material consumption tracked at production floor level (separate module)
- Multiple production entries allowed over time
- Finished goods produced → reflected in finished goods ledger

## Database Model
```prisma
model WorkOrder {
  id              String          @id @default(cuid())
  companyId       String
  finishedProductId String
  plannedQuantity Decimal
  producedQuantity Decimal        @default(0)
  status          WorkOrderStatus @default(IN_PROGRESS)
  createdAt       DateTime        @default(now())
  updatedAt       DateTime        @updatedAt
}

enum WorkOrderStatus {
  IN_PROGRESS
  COMPLETED
  CANCELLED
}
```
