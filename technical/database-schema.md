# Database Schema Summary

## Core Models

### Company
Multi-tenant root. Every business entity belongs to a company.
- `id`, `name`, `isActive`, `createdAt`, `updatedAt`

### User
- `id`, `companyId` (nullable for super admins), `name`, `email` (globally unique), `password` (hashed), `role`, `isActive`
- Roles: `SUPER_ADMIN`, `ADMIN`, `MANAGER`, `OPERATOR`

### RawMaterial
- `id`, `companyId`, `name`, `quantityInStock` (Decimal), `lastReceivedAt`, `isDeleted`

### RawMaterialLedger
- Daily log: `openingBalance`, `quantityIn`, `quantityOut`, `closingBalance`
- Linked to `RawMaterial`

### ProductionFloorStock
- Tracks raw material stock on the production floor
- `rawMaterialId`, `companyId`, `quantity`

### ProductionFloorTransaction
- Log of all issue/consume events on the floor
- `type` (ISSUE/CONSUME), `materialId`, `quantity`, `date`, `notes`

### FinishedProduct
- `id`, `companyId`, `name`, `unit` (KG/PIECE), `quantityInStock`, `weightPerPiece`, `isWaste`, `isDeleted`

### FinishedProductLedger
- Daily log: `openingBalance`, `quantityProduced`, `quantityDispatched`, `closingBalance`

### WorkOrder
- `id`, `companyId`, `finishedProductId`, `plannedQuantity`, `producedQuantity`, `status`
- Status: `IN_PROGRESS`, `COMPLETED`, `CANCELLED`

### WorkOrderProductionEntry
- Individual production log entries per work order
- `date`, `quantity`, `notes`

### WorkOrderRawMaterial
- Links raw material types to work orders (type only, no quantity)

### Employee
- `id`, `companyId`, `name`, `email`, `phone`, `departmentId`, `employmentType`, `status`

### AttendanceRecord
- `employeeId`, `companyId`, `date`, `status` (PRESENT/ABSENT/HALF_DAY/LEAVE)

### LeaveRecord
- `employeeId`, `companyId`, `leaveType`, `startDate`, `endDate`, `totalDays`, `reason`

## Enums
```
GlobalRole: SUPER_ADMIN, USER
CompanyRole / UserRole: ADMIN, MANAGER, OPERATOR
WorkOrderStatus: IN_PROGRESS, COMPLETED, CANCELLED
ProductUnit: KG, PIECE
EmploymentType: PERMANENT, DAILY
EmployeeStatus: ACTIVE, INACTIVE
AttendanceStatus: PRESENT, ABSENT, HALF_DAY, LEAVE
```
