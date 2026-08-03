# Company Profile

## CloudScale Technologies

> Organizational Structure, Compliance Mandates, and Operational Boundary Scopes

---

# Document Information

| Property | Value |
|----------|-------|
| Document Name | Company Profile |
| Program | CloudScale Enterprise Security Engineering Program (CESEP) |
| Version | 1.0 |
| Status | Published |
| Owner | Security Architecture & GRC |
| Classification | Internal |
| Last Updated | August 2026 |

---

# Executive Summary

To engineer and deploy an enterprise-grade security program, we must first define the boundary of the organization we are securing. CloudScale Technologies operates as a global, multi-region B2B SaaS organization with over 5,000 employees distributed across multiple regional hubs and remote locations. The company processes heterogeneous customer data classes, including personally identifiable information (PII), protected health information (PHI), and financial transactions. This profile outlines the organizational hierarchy, geographic footprint, compliance boundaries, and data classification schemas that define the engineering requirements for the CloudScale Enterprise Security Engineering Program (CESEP).

---

# Purpose

This document establishes the organizational context, operational boundaries, and regulatory landscapes of CloudScale Technologies. Defining these parameters ensures that subsequent security engineering phases—such as identity management, cloud configuration, and network micro-segmentation—are engineered to support specific organizational structures, scale limitations, and compliance mandates rather than generic baselines.

---

# Organizational Structure & Business Units

CloudScale's engineering and business operations are partitioned into functional business units. Each unit presents distinct risk profiles and requires custom identity, endpoint, and network security control sets.

```
                             CloudScale Corporate Board
                                         │
                                      ┌──┴──┐
                                     CEO   CISO
                                      │
         ┌──────────────┬─────────────┼─────────────┬──────────────┐
         ▼              ▼             ▼             ▼              ▼
    Engineering      Product        Sales &       SecOps /       Operations
     & DevOps      Management     Marketing        GRC        (Legal/HR/Fin)
```

| Business Unit | Approximate Headcount | Core Functions & Systems | Primary Risk Vectors | Security Control Focus |
|:---|:---|:---|:---|:---|
| **Engineering & DevOps** | 1,800 | Source code development, CI/CD pipelines, production cloud infrastructure administration (Azure, AWS, GCP). | Pipeline contamination, credential exposure, source code leakage, over-privileged access. | Non-bypassable branch protections, secrets detection, short-lived federated credentials, IaC scanning. |
| **Product Management** | 400 | Product specification, roadmap planning, beta environments, design systems. | Access to pre-release intellectual property, vendor risk from prototyping tools. | Single Sign-On (SSO), data loss prevention (DLP) on document sharing. |
| **Sales & Marketing** | 1,500 | Customer Acquisition, corporate websites, customer CRM (Salesforce), external partner portals. | Social engineering, phishing, customer data leakage, compromise of external public-facing web properties. | Endpoint protection, strict email filtering, multi-factor authentication (MFA) enforcement on SaaS CRMs. |
| **Security Operations & GRC** | 200 | Threat detection, incident response, vulnerability management, compliance audits, policy management. | Target of advanced targeted phishing (to obtain administrative tools), alert fatigue. | Strict hardware token MFA, session termination limits, comprehensive audit logging, PIM/PAM. |
| **Corporate Operations** | 1,100 | Human Resources, Finance, Legal, Corporate IT, payroll platforms, employee lifecycle systems. | Insider threat, billing/invoice wire fraud, leakage of employee PII, regulatory violations. | Data classification, HR-driven automated provisioning, endpoint device compliance checks. |

---

# Regional Footprint & Office Locations

CloudScale's infrastructure and staff operate globally. This requires a hybrid-network architecture that secures physical office perimeters, remote personnel, and regional cloud instances.

- **Corporate Headquarters (Seattle, USA)**: Houses executive leadership, core legal and finance operations, and corporate IT operations. Serves as the central anchor for enterprise routing policies.
- **European Operations Hub (London, UK)**: Manages EMEA sales, customer support, and local compliance operations (specifically addressing GDPR requirements).
- **Asia-Pacific Engineering Hub (Bengaluru, India)**: The largest concentration of software developers, site reliability engineers (SREs), and quality assurance personnel.
- **Asia-Pacific Sales Hub (Singapore)**: Manages regional client relations, hosting localization services.
- **Remote Operations**: Approximately 40% of the workforce operates permanently remote, requiring direct-to-cloud security solutions that bypass the traditional corporate WAN.

---

# Compliance Framework Targets & Audit Scope

CloudScale’s operating model is subject to multiple strict international standards and regional legal frameworks. The engineering of security controls throughout this program must produce verifiable logs, immutable policies, and architectural separations to satisfy audits.

```
                           ┌────────────────────────┐
                           │    ISO 27001:2022      │
                           │   (ISMS Foundation)    │
                           └───────────┬────────────┘
                                       │
            ┌──────────────────────────┼──────────────────────────┐
            ▼                          ▼                          ▼
   ┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐
   │ SOC 2 Type II   │        │      GDPR       │        │  PCI-DSS v4.0   │
   │  (SaaS Trust)   │        │  (EU Privacy)   │        │   (Payments)    │
   └─────────────────┘        └─────────────────┘        └─────────────────┘
```

- **ISO/IEC 27001:2022**: Defines the baseline Information Security Management System (ISMS) structure. All security controls designed in this program map to Annex A controls.
- **SOC 2 Type II (Security, Availability, Confidentiality)**: Annual external audits verify the operational effectiveness of CloudScale's controls over a minimum 6-month evaluation window.
- **GDPR (General Data Protection Regulation)**: Restricts the collection, transfer, and processing of EU citizen PII. Forces strict data residency policies within the European region (AWS `eu-west-2` and Azure `uksouth`).
- **HIPAA**: Mandated by CloudScale's healthcare customers. Requires end-to-end encryption of protected health information (PHI) at rest and in transit, alongside detailed user access trails.
- **PCI-DSS v4.0 (Level 2)**: Governs the billing and payment portal systems. Requires strict network isolation of the Cardholder Data Environment (CDE) within Azure.

---

# Data Classification & Asset Segregation Strategy

To apply appropriate controls cost-effectively and minimize the impact of a security compromise, CloudScale categorizes information assets into four classes:

| Class | Description | Example Assets | Base Engineering Control Requirement |
|:---|:---|:---|:---|
| **Restricted** | Extremely sensitive business or customer data. Unauthorized exposure causes severe financial, legal, or reputational damage. | Customer database backups, raw PII/PHI, source code, signing keys, root certificates. | End-to-end envelope encryption, access restricted via Just-In-Time (JIT) approvals, egress block monitoring, isolated network enclaves. |
| **Confidential** | Sensitive internal business operations data. Access is restricted to specific departments. | Corporate financial reports, salary structures, pending patent documents, legal briefs. | Microsoft Purview labeling, group-level RBAC enforcement, watermarking. |
| **Internal Only** | General business communications, standard operating procedures, and corporate directories. | Internal wikis, IT ticketing system histories, employee directories, non-public roadmaps. | Standard Entra ID authentication, basic device compliance verification. |
| **Public** | Information approved for public release. | Marketing collateral, public API documentation, software changelogs, system status page. | Content Delivery Network (CDN) caching, integrity monitoring to prevent unauthorized defacement. |

---

# Relationship to the Overall Program

The organizational boundaries, regional hubs, regulatory compliance mandates, and data classifications detailed in this document determine the security configurations built in subsequent phases:

- **Phase 02 (Identity Security)**: Translates the organizational departments and user counts into specific Entra ID groups, Okta customer directories, dynamic group rules, and targeted Conditional Access policies.
- **Phase 03 (Cloud Security)**: Implements the logical boundary structures (AWS Organizations OUs, Azure Management Groups, GCP Folders) needed to segregate development resources from highly restricted production environments processing PHI and PCI data.
- **Phase 05 (DevSecOps)**: Focuses automated security gates directly on protecting the source code asset class (Restricted) developed by the Bengaluru engineering hub.
- **Phase 08 (Security Operations)**: Constructs SIEM ingestion pipelines to aggregate audit trails required for annual SOC 2 Type II and ISO 27001 validation.

---

# Intended Audience

- **Security Architects**: To understand the corporate structures and compliance boundaries when designing cross-cloud controls.
- **Compliance & GRC Officers**: To verify that technical implementations map to ISO, SOC 2, HIPAA, and GDPR requirements.
- **Engineering Managers**: To understand how security controls affect their teams' operational workflow boundaries.
- **Hiring Managers / Stakeholders**: To evaluate how the security engineering program directly addresses global business operations risk.

---

# Key Takeaways

1. **Diverse Regulatory Landscape**: Securing CloudScale requires designing controls that simultaneously support ISO 27001, SOC 2, GDPR, HIPAA, and PCI-DSS. A "one-size-fits-all" security configuration will result in operational gridlock or compliance failures.
2. **Global & Remote Operations**: perimeter-based network security is obsolete due to the presence of global offices (US, UK, India, Singapore) and a 40% remote workforce. Security must be enforced at the identity, device, and application layers.
3. **Asset-Centric Security**: Engineering efforts must focus on protecting **Restricted** data (source code, customer database tables, PHI, billing secrets) through isolation, encryption, and strict monitoring.

---

## 🧭 Document Navigation

- **Previous Document**: [02 - Business Scenario](file:///c:/Users/ajoya/Desktop/ajoyag/SECURITY/PROJECTS/CloudScale%20Enterprise%20Security%20Engineering%20Program%20%28CESEP%29/docs/02-Business-Scenario.md)
- **Next Document**: [04 - Technology Stack](file:///c:/Users/ajoya/Desktop/ajoyag/SECURITY/PROJECTS/CloudScale%20Enterprise%20Security%20Engineering%20Program%20%28CESEP%29/docs/04-Technology-Stack.md)
- **Index**: [Documentation Home](file:///c:/Users/ajoya/Desktop/ajoyag/SECURITY/PROJECTS/CloudScale%20Enterprise%20Security%20Engineering%20Program%20%28CESEP%29/docs/README.md)
