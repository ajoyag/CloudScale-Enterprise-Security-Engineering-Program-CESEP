# Datasets Relationship Model

This document outlines the relational links across the simulated enterprise datasets:

```
[company/departments.csv]
          â”‚
          â–¼ (DepartmentID)
[identity/employees.csv] â”€â”€(EmpID)â”€â”€> [assets/mobile-devices.csv]
          â”‚
          â–¼ (EmpID)
[identity/privileged-accounts.csv]
          â”‚
          â–¼ (PrivID)
[identity/pim-assignments.csv]
```

- **identity/employees.csv (EmpID)**: Primary link connecting devices, privileged identities, key rotation approvals, and resource allocations.
- **cloud/azure-subscriptions.csv (SubscriptionID)**: Maps resource groups (`resource-groups.csv`) and networks (`virtual-networks.csv`) back to their parent subscription container.
- **security/vulnerabilities.csv (TargetResourceID)**: Maps discovered system flaws back to active cloud resources (`cloud-resources.csv`).
