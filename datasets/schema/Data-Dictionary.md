# Data Dictionary

## 1. identity/employees.csv
- **EmpID**: Primary Key. Globally unique identifier (format: `EMP-XXX`).
- **Name**: String. First and last name.
- **DepartmentID**: Foreign Key mapping to `company/departments.csv`.
- **Role**: String. Title description.
- **Status**: String. Employment status (Active, Inactive).
- **OfficeID**: Foreign Key mapping to `company/office-locations.csv`.

## 2. cloud/azure-subscriptions.csv
- **SubscriptionID**: Primary Key. Globally unique identifier (format: `SUB-XXX`).
- **SubscriptionName**: String. Friendly name.
- **OwnerEmpID**: Foreign Key mapping to `identity/employees.csv`.
- **Environment**: String. Lifecycle stage (Production, Non-Production).
