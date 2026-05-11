# PRD: Finished Products Module

## Overview
Tracks all finished goods inventory including production, dispatch, and waste.

## Pages
| Page | Route | Type |
|---|---|---|
| Dashboard | `/finished-products` | Server Component |
| Add New Product | `/finished-products/new` | Client Component |
| Dispatch Stock | `/finished-products/dispatch` | Client Component |
| Edit Product | `/finished-products/[id]/edit` | Client Component |
| Ledger | `/finished-products/[id]/ledger` | Server Component |
| Waste Dashboard | `/finished-products/waste` | Server Component |
| Add Waste | `/finished-products/waste/new` | Client Component |
| Dispatch Waste | `/finished-products/waste/dispatch` | Client Component |
| Manage Waste Types | `/finished-products/waste/manage` | Client Component |

## Dashboard Table Columns
- Name (clickable → ledger)
- Unit (Kg or Pieces)
- Quantity in Stock
- Last Dispatched (date + quantity)
- Edit (action)

## Add New Finished Product
- Fields: Name, Unit (toggle: Kg / Pcs), Initial Quantity
- Unit toggle is irreversible once saved
- If unit = Pieces: weight per piece required
- Validations: Name unique, quantity non-negative, decimal allowed for Kg

## Dispatch Stock
- Fields: Finished Product (dropdown), Quantity to Dispatch
- If product is in Pieces: only positive whole numbers allowed
- Shows current stock below input
- Validations: Cannot dispatch more than available stock

## Edit Finished Product
- Editable: Name
- Non-editable: Unit, Current Stock

## Waste Sub-Module
- Waste products are a variant of finished products (isWaste = true)
- Separate dashboard, add, and dispatch flows
- Waste types managed separately

## Ledger
- Columns: Date, Opening Balance, Quantity Produced, Quantity Dispatched, Closing Balance

## Database Model
```prisma
model FinishedProduct {
  id                String   @id @default(cuid())
  companyId         String
  name              String
  unit              ProductUnit  // KG or PIECE
  quantityInStock   Decimal  @default(0)
  weightPerPiece    Decimal?
  lastDispatchedAt  DateTime?
  isWaste           Boolean  @default(false)
  isDeleted         Boolean  @default(false)
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
}
```
