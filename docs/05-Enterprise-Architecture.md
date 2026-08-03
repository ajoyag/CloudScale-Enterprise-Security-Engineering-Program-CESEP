# Enterprise Architecture

## CloudScale Technologies

> Multi-Cloud Network Topology, Resource Hierarchy, and Global Identity Federation Architecture

---

# Document Information

| Property | Value |
|----------|-------|
| Document Name | Enterprise Architecture |
| Program | CloudScale Enterprise Security Engineering Program (CESEP) |
| Version | 1.0 |
| Status | Published |
| Owner | Principal Enterprise Architect |
| Classification | Internal |
| Last Updated | August 2026 |

---

# Executive Summary

CloudScale Technologies implements a multi-cloud enterprise architecture to support its global B2B SaaS platform. To prevent operational silos, configuration drift, and fragmented access control, the architecture relies on a central identity governance plane in Microsoft Azure, high-scale analytical engines in AWS, and specialized machine learning structures in GCP. This document outlines the physical and logical networking topology, resource organization hierarchies, and identity federation architectures that form the baseline of the CloudScale multi-cloud enterprise.

---

# Purpose

This document details the multi-cloud topology of CloudScale Technologies. Defining this architecture establishes the foundation for building consistent security enclaves, implementing zero-trust network boundaries, and deploying standard identity policies across all cloud environments.

---

# Detailed Architecture Specifications

## 1. Global Multi-Cloud Infrastructure Topology

Our multi-cloud model segments core business functions across Azure, AWS, and GCP. The connection topology ensures that cross-cloud data replication is encrypted and routed over dedicated private channels rather than the public internet.

```
       ┌────────────────────────────────────────────────────────┐
       │                Microsoft Azure (Hub VNet)              │
       │  Identity (Entra ID) • Central Firewall • ExR Gateway  │
       └───────────────┬────────────────────────┬───────────────┘
                       │                        │
       (Site-to-Site IPsec VPN)          (Workload Federation)
                       │                        │
                       ▼                        ▼
       ┌────────────────────────┐      ┌────────────────────────┐
       │  AWS (Transit Gateway) │      │  GCP (Interconnect/VPN)│
       │  Data Lakes • EKS Prod │      │  BigQuery • ML Nodes   │
       └────────────────────────┘      └────────────────────────┘
```

### Network Topology & Routing Mechanics
- **Azure Hub-and-Spoke**: 
  - The **Hub VNet** acts as the central firewall choke point (Azure Firewall Premium) routing traffic between spokes, on-premises offices via ExpressRoute, and other cloud providers.
  - **Spoke VNets** host application enclaves, separating development, staging, and production customer-facing databases.
- **AWS Transit Gateway (TGW)**:
  - Serves as a centralized cloud router connecting all AWS Virtual Private Clouds (VPCs).
  - Outbound internet access is forced through a dedicated **Egress VPC** containing a cluster of inspected NAT Gateways.
- **GCP Shared VPC**:
  - Implements a Shared VPC architecture where network administration is isolated in a Host Project, while resource deployment is delegated to Service Projects.
- **Cross-Cloud Connectivity**:
  - Encrypted IPsec tunnels establish routing paths between Azure Firewalls, AWS Transit Gateways, and GCP Cloud VPNs to prevent cross-cloud replication data exposure.

---

## 2. Cloud Resource & Tenant Isolation Hierarchy

To enforce administrative boundaries and contain compromise blasts, resource structures are arranged hierarchically under distinct organizational roots.

### Azure Management Group Structure
```
CloudScale Tenant Root
  └── Group: CloudScale-Global-Enterprise
      ├── Group: Corp-IT (Corporate infrastructure, directory sync)
      └── Group: Platform-Services
          ├── Group: Non-Prod (Dev/Test Subscriptions)
          └── Group: Production (Prod Subscriptions - Strict Policy Enforcement)
```

### AWS Organizations OU Structure
```
CloudScale Org Root
  ├── OU: Security (Log-Archive, Security-Tooling Accounts)
  ├── OU: Core-Infrastructure (Network, Shared Services Accounts)
  └── OU: Workloads
      ├── OU: Non-Production (Sandbox, Dev, QA Accounts)
      └── OU: Production (Prod Analytics, Customer Data Accounts)
```

### GCP Resource Hierarchy
```
CloudScale Organization
  └── Folder: Platform-Operations
      ├── Folder: Engineering-NonProd (Sandbox & Dev Projects)
      └── Folder: Engineering-Prod (Production BigQuery & GKE Projects)
```

---

## 3. Cross-Cloud Identity Federation Model

To prevent identity sprawl and credential leaks, we prohibit native local cloud administrative credentials (e.g., local IAM users with static API keys). All access is federated back to the primary Identity Provider (IdP).

```
   [User Access Request] ──> [Microsoft Entra ID (MFA & Policy Check)]
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         ▼ (SAML 2.0 / OIDC)        ▼ (Workload OIDC)          ▼ (SAML 2.0)
 ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
 │ AWS IAM Identity│       │  GCP Workload   │       │   Okta Tenant   │
 │     Center      │       │   Identity      │       │    (SSO Hub)    │
 └─────────────────┘       └─────────────────┘       └─────────────────┘
```

1. **Human Identities**:
   - Access to the AWS Console is brokered via **AWS IAM Identity Center**, federated to Entra ID using SAML 2.0 and provisioned via SCIM (System for Cross-domain Identity Management).
   - Access to GCP Consoles is configured via **Google Cloud Identity**, synchronized with Entra ID.
2. **Workload Identities (Non-Human)**:
   - To allow GitHub Actions workflows or cross-cloud applications to interact with AWS or GCP APIs, we use **OIDC Workload Identity Federation**. 
   - Workloads exchange token assertions from Entra ID or GitHub for short-lived cloud credentials, removing the need to store long-lived cloud keys in configuration files.

---

# Relationship to the Overall Program

The structure outlined in this Enterprise Architecture acts as the physical and logical layout for subsequent implementation phases:

- **Phase 02 (Identity Security)**: Translates the federation model into specific SAML mappings, SCIM configurations, and AWS IAM Identity Center permission sets.
- **Phase 03 (Cloud Security)**: Automates the provisioning of AWS VPCs, Azure VNets, and GCP project folders using Terraform and Bicep, enforcing the hub-and-spoke topologies.
- **Phase 06 (Detection Engineering)**: Configures log forwarding from AWS Transit Gateways, Azure Firewall, and GCP Flow Logs to Microsoft Sentinel.

---

# Intended Audience

- **Cloud Infrastructure Engineers**: To deploy virtual networks and resource groups matching the structural hierarchy.
- **Identity Architects**: To manage enterprise directories and cross-cloud federated roles.
- **Staff / Principal Security Engineers**: To understand network flow choke points and access limits before designing detection rules.
- **External Auditors**: To review the tenant isolation boundaries and access models during ISO 27001 assessments.

---

# Key Takeaways

1. **Centralized Identity**: Microsoft Entra ID is the single source of truth. All cloud access must use federated credentials; static local IAM credentials are prohibited.
2. **Centralized Network Egress**: All internet egress traffic is routed through centralized network hubs (Azure Firewall, AWS NAT Gateways in Egress VPC) to ensure inspection and logging.
3. **Blast Containment**: Cloud accounts and projects are segmented based on environment lifecycle (Production vs. Non-Production) to contain potential security compromises.

---

## 🧭 Document Navigation

- **Previous Document**: [04 - Technology Stack](file:///c:/Users/ajoya/Desktop/ajoyag/SECURITY/PROJECTS/CloudScale%20Enterprise%20Security%20Engineering%20Program%20%28CESEP%29/docs/04-Technology-Stack.md)
- **Next Document**: [06 - Security Architecture](file:///c:/Users/ajoya/Desktop/ajoyag/SECURITY/PROJECTS/CloudScale%20Enterprise%20Security%20Engineering%20Program%20%28CESEP%29/docs/06-Security-Architecture.md)
- **Index**: [Documentation Home](file:///c:/Users/ajoya/Desktop/ajoyag/SECURITY/PROJECTS/CloudScale%20Enterprise%20Security%20Engineering%20Program%20%28CESEP%29/docs/README.md)
