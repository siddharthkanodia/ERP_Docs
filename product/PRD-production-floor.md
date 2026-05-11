# PRD: Production Floor Module

## Overview
Manages raw material issuance to the production floor and consumption tracking.

## Pages
| Page | Route | Type |
|---|---|---|
| Production Floor Dashboard | `/production-floor` | Server Component |
| Issue to Floor | `/production-floor/issue` | Client Component |
| Consume from Floor | `/production-floor/consume` | Client Component |
| Transactions Log | `/production-floor/transactions` | Server Component |

## Concept
- One global production floor (not per work order)
- Raw materials are issued in bulk to the floor
- Consumption is tracked separately (manual process)
- Floor stock = Total Issued - Total Consumed

## Issue to Floor
- Fields: Raw Material (dropdown), Quantity, Date, Notes (optional)
- Validations:
  - Cannot issue more than available in main stock
  - Quantity > 0
- On submit: reduces raw material stock, increases floor stock, logs to raw material ledger

## Consume from Floor
- Fields: Raw Material (dropdown), Quantity, Date, Notes (optional)
- Warning shown if floor stock is zero (but user can proceed)
- Auto-merges duplicate entries for same material/date
- Edit/Delete allowed

## Transactions Log
- Full history of all issue and consume transactions
- Filterable by date and material

## Key Business Rules
- No auto-reduction of floor stock from work orders
- Duplicate raw material + date entries are auto-merged
- Block consumption if floor stock insufficient (configurable)
- Report available in Reports module (not in this module)
