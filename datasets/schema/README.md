# Enterprise Database Schema & Relationship Specifications

## CloudScale Technologies

---

# Overview
This schema documents the structures, relationships, and naming standards of the CloudScale Technologies simulated enterprise database.

# Purpose
To map how datasets relate, allowing developers, SREs, and auditors to query consistent relational mappings (e.g., matching EDR agents to laptops and users) when writing scripts.

# Contents
- `Entity-Relationship-Diagram.drawio`
- `Data-Dictionary.md`
- `Naming-Conventions.md`
- `Relationships.md`
- `Sample-Queries.md`

# Folder Structure
Directly stores drawing enclaves and documentation schemas.

# Naming Convention
PascalCase utilizing kebab-case descriptions (e.g., `Entity-Relationship-Diagram.drawio`).

# Standards
Data formats conform to relational standard RFC guidelines.

# Best Practices
Verify that new data columns follow the relationships described in this schema to prevent broken links.

# Used By
- SREs: Designing compliance testing tools.
- Data Analysts: Building BI dashboards.

# Related Documents
- [Data-Dictionary.md](Data-Dictionary.md)
- [Relationships.md](Relationships.md)
