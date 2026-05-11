# PRD: Raw Materials Module

## Overview
The Raw Materials module tracks all raw material inventory for the manufacturing business.

## Pages
| Page | Route | Type |
|---|---|---|
| Dashboard | `/raw-materials` | Server Component |
| Add New Material | `/raw-materials/new` | Client Component |
| Receive Stock | `/raw-materials/receive` | Client Component |
| Edit Material | `/raw-materials/[id]/edit` | Client Component |
| Ledger | `/raw-materials/[id]/ledger` | Server Component |

## Dashboard Table Columns
- Name (clickable → ledger)
- Quantity in Stock (Kg)
- Last Received (date + quantity received)
- Edit (action)

## Add New Raw Material
- Fields: Name, Initial Quantity (Kg)
- Validations:
  - Name must be unique
  - Quantity must be non-negative
  - Decimal values allowed

## Receive Stock
- Fields: Raw Material (dropdown), Quantity Received (Kg)
- Validations:
  - Quantity must be > 0
  - Decimal values allowed
- On submit: updates quantity in stock + logs to ledger

## Edit Raw Material
- Editable: Name
- Non-editable: Current Quantity in Stock
- Validations: Name must remain unique

## Ledger
- Columns: Date, Opening Balance, Quantity Received, Quantity Given for Production, Closing Balance
- Ordered by date descending

## Navigation
- Exit button on Add/Receive pages → returns to dashboard without saving

## Database Model
```prisma
model RawMaterial {
  id              String   @id @default(cuid())
  companyId       String
  name            String
  quantityInStock Decimal  @default(0)
  lastReceivedAt  DateTime?
  isDeleted       Boolean  @default(false)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
}

model RawMaterialLedger {
  id              String   @id @default(cuid())
  companyId       String
  rawMaterialId   String
  date            DateTime @db.Date
  openingBalance  Decimal
  quantityIn      Decimal  @default(0)
  quantityOut     Decimal  @default(0)
  closingBalance  Decimal
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
}
```
