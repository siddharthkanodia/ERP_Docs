# PRD: Reports Module

## Overview
Provides business intelligence reports across all modules.

## Available Reports
| Report | Route |
|---|---|
| Inventory Report | `/reports/inventory` |
| Raw Materials Report | `/reports/raw-materials` |
| Production Report | `/reports/production` |
| Production Efficiency | `/reports/production-efficiency` |
| Production Floor Report | `/reports/production-floor` |
| Waste Report | `/reports/waste` |

## Access Control
- ADMIN: All reports
- MANAGER: No access to reports
- OPERATOR: No access to reports

## Export
- XLSX export available (via xlsx library)
- Finished Goods Inventory exportable

## Key Metrics Tracked
- Raw material consumption over time
- Finished goods production vs dispatch
- Work order completion rates
- Production floor issuance vs consumption
- Waste quantities
