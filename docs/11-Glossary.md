# Glossary

## CloudScale Technologies

> Information Security, Cloud Architecture, and Regulatory Terminology Definitions

---

# Document Information

| Property | Value |
|----------|-------|
| Document Name | Glossary |
| Program | CloudScale Enterprise Security Engineering Program (CESEP) |
| Version | 1.0 |
| Status | Published |
| Owner | Security Education & Operations Team |
| Classification | Internal |
| Last Updated | August 2026 |

---

# Executive Summary

This document establishes a standardized glossary of cybersecurity, cloud infrastructure, and regulatory compliance terms referenced throughout the CloudScale Enterprise Security Engineering Program (CESEP). Rather than providing generic definitions, this glossary defines terms within the context of CloudScale's multi-cloud operating environment, indicating the specific tools, protocols, and architectural enclaves associated with each term.

---

# Purpose

This document provides a single source of truth for terminology used in our design and implementation phases. Establishing common definitions prevents communication breakdowns between security engineers, developers, operations teams, and compliance auditors, ensuring that architectural blueprints and policy documents are understood consistently.

---

# Detailed Terminology Glossary

The following table defines the core terminology used throughout the CESEP codebase and documentation:

| Term / Acronym | Definition | CloudScale Deployment Context |
|:---|:---|:---|
| **AD FS** | Active Directory Federation Services. A software component developed by Microsoft that provides Single Sign-On (SSO) access to systems and applications across organizational boundaries. | Used to integrate legacy on-premises assets with our primary cloud-based directory service. |
| **API Gateway** | A traffic manager that sits between client applications and backend microservices, executing authentication, rate-limiting, and routing rules. | Deployed at the ingress of our analytics suite to secure and log API traffic. |
| **AWS IAM Identity Center** | A cloud service that centrally manages SSO access to multiple AWS accounts and corporate business applications. | Federated to Microsoft Entra ID via SAML 2.0 to manage role-based engineering access. |
| **Bicep** | A domain-specific language (DSL) developed by Microsoft that uses declarative syntax to deploy Azure resources. | Used to write infrastructure-as-code for Azure-native shared services. |
| **CIS Benchmarks** | Consensus-based, industry-recognized best practices for securing IT configurations and systems. | Evaluated continuously against our cloud resources via Microsoft Defender for Cloud and AWS Security Hub. |
| **Conditional Access** | A policy engine in Entra ID that evaluates user identity, device compliance, and risk metrics before authorizing access. | Enforces policies that block unmanaged or non-compliant laptops from accessing SaaS platforms. |
| **CSPM** | Cloud Security Posture Management. Security tools that identify misconfigurations and compliance risks across cloud environments. | Deployed via Microsoft Defender for Cloud to scan Azure, AWS, and GCP configurations. |
| **CWPP** | Cloud Workload Protection Platform. Tools designed to protect workloads (VMs, containers, serverless functions) in public clouds. | Supported by CrowdStrike Falcon agents running on our container nodes. |
| **DevSecOps** | The integration of security practices, automated tooling, and vulnerability scans into the software delivery pipeline. | Implemented via GitHub Actions running SAST, SCA, and image scanning before deployment. |
| **EDR** | Endpoint Detection and Response. Technology that monitors host behaviors on endpoints to detect and respond to threats. | Managed via Microsoft Defender for Endpoint installed on all corporate laptops and servers. |
| **Entra ID** | Microsoft Entra ID (formerly Azure Active Directory). A cloud-based identity and access management service. | Serves as the primary Identity Provider (IdP) and single source of truth for employee accounts. |
| **IaC** | Infrastructure as Code. Managing and provisioning infrastructure through machine-readable definition files instead of manual console actions. | Written using Terraform and Bicep to deploy all cloud networks and storage enclaves. |
| **KQL** | Kusto Query Language. A read-only query language used to query log data in Azure Monitor and Microsoft Sentinel. | Used to write detection rules and search telemetry streams within the SIEM. |
| **Least Privilege** | The security principle of granting users and systems only the minimum access rights required to perform their specific business functions. | Enforced using role-based access control (RBAC) and Just-in-Time privilege elevation (PIM). |
| **mTLS** | Mutual Transport Layer Security. Cryptographic process where both client and server verify each other's certificates before establishing a connection. | Enforced within our Kubernetes clusters to secure service-to-service communication. |
| **Okta** | An enterprise identity-as-a-service (IDaaS) platform. | Utilized to manage client identities and authentication portals for the customer-facing SaaS product. |
| **PIM** | Privileged Identity Management. A service in Entra ID that manages, controls, and monitors access to critical resources. | Configured to require approval and tickets before granting temporary administrative roles. |
| **Private Link** | Cloud capabilities that provide private connectivity from a virtual network to cloud services, bypassing public IP routing. | Configured on database and storage resources to block public internet exposure. |
| **RBAC** | Role-Based Access Control. Restricting system access to authorized users based on their defined role in the organization. | Configured across all clouds to assign permissions to groups rather than individual users. |
| **SAST** | Static Application Security Testing. Tooling that analyzes source code for design flaws and security vulnerabilities before execution. | Integrated into our GitHub Actions pipelines to scan code changes before merge. |
| **SIEM** | Security Information and Event Management. A platform that aggregates and correlates log telemetry from multiple systems to detect security incidents. | Deployed via Microsoft Sentinel, aggregating logs from all clouds, IdPs, and hosts. |
| **SOAR** | Security Orchestration, Automation, and Response. Systems that automate the triaging and mitigation of security alerts. | Built using Azure Logic Apps to automate responses to Sentinel alerts. |
| **WAF** | Web Application Firewall. A security control that monitors and filters HTTP/S traffic to protect web applications from common exploits. | Managed via Cloudflare WAF to protect SaaS portal entry points. |
| **Zero Trust** | A security framework built on the premise that organizations must not trust any request by default, requiring continuous verification. | Implemented globally at the identity, device, and network layers of our enterprise. |

---

# Relationship to the Overall Program

This Glossary defines the standard technical vocabulary used throughout the program:

- **Phases 01-10**: Every technical control, configuration variable, and design doc must use the definitions and acronyms defined in this glossary.
- **Onboarding**: Helps new engineers, developers, and external auditors quickly understand our technical environment.

---

# Intended Audience

- **New Security Engineers**: To understand the specific acronyms and integrations used at CloudScale.
- **Hiring Managers / Stakeholders**: To verify that our security program uses industry-standard methodologies and concepts.
- **External Auditors**: To review the technical context of terms used in our compliance evidence reports.

---

# Key Takeaways

1. **Contextual Definitions**: Technical terms are defined specifically within the CloudScale multi-cloud and identity environments.
2. **Unified Taxonomy**: Establishing a shared taxonomy prevents misunderstandings between engineering, operations, and compliance teams.
3. **Audit Ready**: Using industry-standard terms ensures our documentation is clear and parseable by external compliance auditors.

---

## 🧭 Document Navigation

- **Previous Document**: [10 - Repository Guide](file:///c:/Users/ajoya/Desktop/ajoyag/SECURITY/PROJECTS/CloudScale%20Enterprise%20Security%20Engineering%20Program%20%28CESEP%29/docs/10-Repository-Guide.md)
- **Next Document**: [12 - References](file:///c:/Users/ajoya/Desktop/ajoyag/SECURITY/PROJECTS/CloudScale%20Enterprise%20Security%20Engineering%20Program%20%28CESEP%29/docs/12-References.md)
- **Index**: [Documentation Home](file:///c:/Users/ajoya/Desktop/ajoyag/SECURITY/PROJECTS/CloudScale%20Enterprise%20Security%20Engineering%20Program%20%28CESEP%29/docs/README.md)
