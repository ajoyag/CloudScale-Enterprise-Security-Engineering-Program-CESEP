# Simulated Enterprise Datasets - Overview

## CloudScale Technologies

---

# Overview
The `datasets/` directory holds the relationally connected datasets that model the global footprint of **CloudScale Technologies**. 

# Purpose
Rather than using generic, disconnected files, these tables are designed to replicate a real corporate configuration database (CMDB) and cloud inventory. This guarantees that scripts, queries, and reports deployed in later phases run on realistic data relationships.

# Contents
The folders are separated logically by operational layers:
- `company/`: Organizational units, hubs, security teams, and processes.
- `identity/`: Employee roster, contractor status, service IDs, CA policies, and MFA logs.
- `assets/`: Detailed inventory of databases, servers, laptops, switches, and certificates.
- `cloud/`: Unified cloud service tables for Azure, AWS, and GCP.
- `applications/`: Repositories, APIs, secrets, and software dependencies.
- `endpoint/`: Live patch states, AV logs, and Intune statuses.
- `security/`: Active vulnerabilities, alert trails, hunt logs, and simulations.
- `governance/`: Risk register, treatment plan, and compliance matrices.
- `operations/`: Change orders, backup statuses, SLAs, andIR drills.
- `dashboards/`: BI templates, Power BI, and mock reports.
- `schema/`: Diagram mapping table relationships and queries.

# Folder Structure
Detailed relational tables are stored under their respective domain folders.

# Naming Convention
All tables use kebab-case and lowercase (e.g., `privileged-accounts.csv`).

# Standards
Conforms to relational formats mapping Primary and Foreign Key relationships.

# Best Practices
Verify database links using schema guides when adding new rows.

# Used By
- Continuous Integration: Feeds configuration variables to pipeline tests.
- Detection Engineering: Maps alerts and incident tables inside Sentinel.

# Related Documents
- [schema/README.md](schema/README.md)
- [schema/Relationships.md](schema/Relationships.md)
