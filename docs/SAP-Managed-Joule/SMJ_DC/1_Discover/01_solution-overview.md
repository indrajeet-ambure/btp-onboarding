---
title: Solution Overview
label: Basics
phase: Discover
estimated_time: 15 minutes
---

# Solution Overview — SAP Managed Joule

## What is SAP Managed Joule?

SAP Managed Joule (SMJ) is the recommended way to activate Joule. Instead of building and operating the underlying infrastructure yourself, SAP provisions and manages the entire Joule environment on your behalf. You initiate the process in **SAP for Me**, select the LoB systems to connect, and SAP sets up all required infrastructure and integrations automatically.

Joule is SAP's AI copilot — embedded directly inside SAP LoB systems such as SAP SuccessFactors, SAP S/4HANA Cloud, SAP Ariba, and others. End users continue to access Joule through the **Joule icon** inside their familiar SAP application, exactly as before.

SAP Managed Joule introduces **Joule Work** — a new UI for AI that goes beyond the embedded icon. Joule Work is a standalone AI workspace where users can start conversations, work across multiple SAP systems in one place, access autonomous agents, and manage tasks — all from a single interface, without switching between LoB applications. It is not a replacement for the embedded Joule experience; both coexist and complement each other.


**What SAP provisions and operates for you:**
- All required infrastructure and backend services
- Joule core tenants (DAS, BCS, ESH, STC, ANS, ACN, Agent Gateway)
- Integrations between Joule and each connected LoB system
- Identity configuration via SAP Cloud Identity Services
- Ongoing monitoring, updates, and lifecycle management

**What you do:**
- Trigger provisioning from SAP for Me — no manual infrastructure setup required
- Assign user groups in CIS and roles in each LoB system
- Validate the Joule Work access and embedded Joule icon in LoB.


## Why SAP Managed Joule?

| Challenge (Customer Managed Joule) | How SMJ Solves It |
|---|---|
| Setup takes months | Automated provisioning via SAP for Me — hours to days |
| Complex infrastructure setup and manual integration configuration | SAP provisions and operates all required infrastructure automatically |
| Manual IAS/IPS configuration per LoB system | SAP handles identity integration end-to-end |
| Difficult to stay current with innovations | Continuous delivery of new features out-of-the-box |
| Missing access to the latest AI innovations | Unlocks Joule Work, Joule Studio, Joule Mobile, Joule Work Desktop, and Autonomous Assistants — all included with SMJ |
| Monitoring and support overhead | SAP manages, monitors, and operates the Joule environment |

---

## What You Unlock

| Capability | Description |
|---|---|
| **Joule Work** | New UI for AI — unified workspace for conversations, spaces, and agent access across SAP systems |
| **Joule Work Desktop** | Native desktop app for Windows and macOS — web search and local file access |
| **Joule Work Mobile App** | Native mobile version of Joule Work — formerly known as SAP Mobile Start |
| **V10 Agentic Thinking** *(EAC only)* | Multi-step AI reasoning mode — complex analysis, document processing, and autonomous task execution |
| **SAP Knowledge Graph** | Grounds Joule responses in SAP business context — understands your connected systems and their data automatically |
| **Joule Studio** | Build and run custom AI agents, workflows, and applications — available as an optional add-on after core provisioning |

---

## Supported SAP Solutions

| Solution | Integration Type | Notes |
|---|---|---|
| SAP SuccessFactors | SAP-managed (automatic) | Latest release |
| SAP S/4HANA Cloud, public edition | SAP-managed (automatic) | Latest release |
| SAP Ariba Buying (Current Gen) | SAP-managed (automatic) | Latest release |
| SAP Ariba Sourcing (Next Gen) | SAP-managed (automatic) | Latest release |
| SAP LeanIX | SAP-managed (automatic) | Application-scoped logon supported |
| SAP Integrated Business Planning (IBP) | SAP-managed (automatic) | Latest release |
| SAP S/4HANA Cloud Private Edition (PCE) | SAP-managed (opt-in) | 2025 FPS01 or 2023 FPS03 minimum — see dedicated PCE Discovery Mission *(link placeholder)* |
| SAP Sales and Service Cloud v2 | EAC / Early Adopter only | Contact your SAP Account Executive to verify availability |

---

## Architecture — Core Components Provisioned by SAP

After provisioning, SAP automatically creates and operates these tenants on your behalf:

| Tenant | Service | Purpose |
|---|---|---|
| **ACN** | Analytics & AI Core Node | AI processing and inference |
| **ANS** | Autonomous Notification Service | Event-driven notifications |
| **BCS** | Business Content Service | Role and CDM content replication |
| **ESH** | Enterprise Search Hub | Cross-system search indexing |
| **STC** | Semantic Task Center | Task management across connected systems |
| **Agent Gateway** | Secure agent connectivity | Joule Studio agent runtime |
| **DAS** | Joule Core | End-user runtime (`https://<tenant>.<region>.sapdas.cloud.sap`) |

<!-- IMAGE: Architecture diagram showing SMJ core components and LoB connections -->
![SMJ Architecture Overview](images/discover_architecture.png)

*Source: [SAP Architecture Center — SAP AI Agent Hub](https://architecture.learning.sap.com/docs/ref-arch/jkg4j2)*

---

## SMJ vs. Customer Managed Joule (CMJ)

| Area | Customer Managed Joule (CMJ) | SAP Managed Joule (SMJ) |
|---|---|---|
| Infrastructure & accounts | Customer creates and manages all required accounts | SAP provisions and operates all required infrastructure |
| Formations | Manual configuration required in CMJ environment | Automated via SAP for Me |
| IAS/IPS Configuration | Customer-managed | SAP-managed (CIS) |
| Monitoring & Support | Customer-led | SAP-operated |
| Innovation delivery | Manual updates required | Continuous and automatic |
| Joule Work & V10 Agentic Thinking *(EAC only)* | Not available | Available |

---

## Mission Overview

**This mission covers six phases:**

| Phase | What You Will Do |
|---|---|
| **Discover** | Understand SMJ value proposition and architecture *(you are here)* |
| **Prepare** | Validate entitlements, system versions, and CIS prerequisites |
| **Set Up** | Provision core components, connect LoB systems, and validate core infrastructure |
| **Post Provisioning Setup** | Configure LoB-specific integrations and verify Joule icon per system |
| **Troubleshoot** | Resolve common issues and manage the setup post go-live |
| **Complete** | Share feedback and sign off the mission |

---

## Key Links

| Resource | URL |
|---|---|
| SAP Managed Joule Help Portal | https://help.sap.com/docs/joule-work/services/sap-managed-provisioning |
| Joule Work Documentation | https://help.sap.com/docs/joule/joule-work/welcome-to-joule-work |
| Autonomous Enterprise Documentation | https://help.sap.com/docs/Autonomous_Enterprise |
| SAP for Me Portal | https://me.sap.com |

---

**Next:** [Check Commercial Entitlements & System Versions](../2_Prepare/02_entitlement-check.md)
