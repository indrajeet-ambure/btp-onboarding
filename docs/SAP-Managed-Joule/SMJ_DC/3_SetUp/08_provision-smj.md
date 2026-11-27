---
title: Provision SAP Managed Joule for All LoB Systems
label: Important
phase: Set Up
estimated_time: 30 minutes (+ 10–15 minutes background provisioning)
prerequisite: Core Components must be provisioned and green before starting this step
---

# Provision SAP Managed Joule for All LoB Systems

## Objective
Create the Joule tenant, connect all LoB systems, and assign user groups. This step automatically creates 10 formations and generates your Joule Work and Admin URLs.

---

## Steps

> ⚠️ **If you are setting up multiple environments (non-production and production):** Non-production must be fully provisioned before production. All provisioning and role assignment steps must be completed separately for each environment.

### 1. Locate the Joule Work Tile in SAP for Me

1. Log in to **SAP for Me** (https://me.sap.com).
2. Navigate to **Portfolio & Products → My Product Packages**.
3. In the left catalog panel, select **Artificial Intelligence**.
4. Locate the **Joule** package and open it — **Joule Work** is listed inside.
5. Click **Start Provisioning**.

<!-- IMAGE: Joule Work tile under Artificial Intelligence category in SAP for Me with Start Provisioning button -->
![Joule Work Tile in SAP for Me](images/setup_smj-joule-tile.png)

---

### 2. Configure the Provisioning Settings

| Field | Value |
|---|---|
| **Name** | A unique, descriptive name you can identify at a glance — see naming guidance below |
| **Resource Group** | Dedicated Joule resource group — separate from Core Components |
| **Business Type** | Production or Non-Production |

> **Naming guidance:** Append meaningful suffixes so the component is immediately identifiable. Use a combination of:
> - Environment: `-dev`, `-test`, `-prod`
> - Region: `-europe`, `-northamerica` (or your own short identifier)
> - CIS/IAS tenant ID: the tenant identifier from your SAP Cloud Identity Services tenant
>
> Example: `acme-joule-prod-europe` or `acme-joule-prod-<cis-tenant-id>`
>
> Use lowercase only, no spaces. Use the same convention as your Core Components name for consistency.

<!-- IMAGE: Joule provisioning configuration screen with name and resource group fields -->
![Joule Configuration Screen](images/setup_smj-config.png)

> ⚠️ **Business Type and Resource Group cannot be changed after provisioning.** Region changes require full re-provisioning from scratch.

---

### 3. Select LoB Applications

On the **Select Applications** step, choose the LoB systems to connect:

- [ ] SAP SuccessFactors
- [ ] SAP S/4HANA Cloud, public edition
- [ ] SAP Ariba Buying
- [ ] SAP Ariba Sourcing
- [ ] SAP LeanIX
- [ ] SAP Integrated Business Planning (IBP)
- [ ] SAP S/4HANA Cloud Private Edition *(only if PCE prerequisites are complete — see PCE tile)*
- [ ] SAP Sales and Service Cloud v2 *(EAC / Early Adopter only — contact your SAP Account Executive)*

<!-- IMAGE: Select Applications screen showing the list of available LoB systems to connect -->
![Select Applications Screen](images/setup_smj-select-applications.png)

---

### 4. Review Formation Names

On the **Set Up Formations** step, review the pre-filled formation names. Append a meaningful suffix (e.g., `-prod`, `-europe`) to each name for easy identification in future troubleshooting.

<!-- IMAGE: Set Up Formations screen showing formation name fields with suggested suffix -->
![Set Up Formations Screen](images/setup_smj-formations.png)

---

### 5. Review and Create

1. Click **Review and Create**.
2. Review the summary — confirm all selected systems and formations.
3. Submit. Provisioning runs in the background — approximately **10–15 minutes**.

<!-- IMAGE: Review and Create confirmation screen showing all selected systems -->
![Review and Create](images/setup_smj-review.png)

---

## Formations Created Automatically

After provisioning, verify all 10 formations are present and **green**:

1. In **SAP for Me**, navigate to **Customer Landscape → Formations**.
2. Confirm all 10 formations listed below show a green status.

| # | Formation | What It Enables |
|---|---|---|
| 1 | Core Components | Foundational Joule infrastructure — ACN, ANS, BCS, ESH, STC, Agent Gateway, DAS |
| 2 | Integration with Joule Core for AutoSQL | Cross-system natural language data querying |
| 3 | Integration with SAP Managed Task Center | SAP Task Center — task management across all connected LoB systems |
| 4 | Integration with Agent Gateway | Secure runtime for Joule Studio agents |
| 5 | Integration with SAP Notification Service | Event-driven notification delivery |
| 6 | Integration with SAP Cloud Identity Services | User identity and access management (CIS integration) |
| 7 | Integration with Extensibility Service Hub | Extensibility platform for Joule Studio and custom agents |
| 8 | Integration with Joule Core | **Your Joule Work URL is here.** Also lists connected LoB systems and provides the **Joule Work Desktop link** |
| 9 | Integration with SAP HANA Cloud Data Product Query | SAP Knowledge Graph and business data querying |
| 10 | Integration with Business Content Service | Role and CDM content replication — required before the Joule icon appears in LoB applications |


<!-- IMAGE: SAP for Me showing all 10 formations listed with green status -->
![10 Formations Green](images/setup_smj-formations-green.png)

---
> **Joule Work Desktop:** Open the **Integration with Joule Core** formation in SAP for Me to find the Joule Work Desktop link.

## Know your Joule Work URLs

Note these URLs immediately after provisioning:

| URL | Purpose |
|---|---|
| `https://<tenant>.<region>.sapdas.cloud.sap/new` | Joule Work — end-user interface |
| `https://<tenant>.<region>.sapdas.cloud.sap/admin` | Joule Admin Center — configuration, features, trusted domains |
| `https://<tenant>.<region>.sapdas.cloud.sap/analytics` | Joule Analytics Center — usage analytics and insights |
| `https://<tenant>.<region>.sapdas.cloud.sap/joule` | Classic Joule interface |

### How to Find Your Tenant ID and Joule Work URL

In SAP for Me, navigate to **Portfolio & Products → Joule → Resources**. Click on the **Joule Work** tenant entry to open its detail panel:

- **Tenant ID** — shown in the **General Information** section
- **Main URL** — shown in the **Access Information** section — this is your direct Joule Work link

<!-- IMAGE: SAP for Me Resources tab showing Joule Work tenant detail — Tenant ID in General Information and Main URL in Access Information -->
![Joule Work Tenant ID and URL](images/setup_smj-tenant-id.png)

---

## Know your Joule Work Desktop URLs

The Joule Work Desktop link is available in the **Integration with Joule Core** formation in SAP for Me. Use these paths on top of that base URL:

| URL | Purpose |
|---|---|
| `<joule-work-desktop-url>/overview` | Joule Work Desktop — overview / home |
| `<joule-work-desktop-url>/admin` | Joule Admin Center — configuration and settings |
| `<joule-work-desktop-url>/setup` | Setup and onboarding |

> For full details on setting up and using Joule Work Desktop, refer to the **[Joule Work Desktop Mission](<!-- LINK: JWD Mission URL -->)**.

---

## Post-Provisioning: Assign User Groups in CIS

After provisioning completes, assign user groups in **SAP Cloud Identity Services**:

### Joule Work Groups

| CIS Group | Access Granted |
|---|---|
| `joule_tenant_admin` | Joule Admin Center — configure AI features, manage documents, view deployed assistants |
| `joule_end_user` | Standard Joule Work access for business users  |
| `joule_analytics_admin` | Joule Analytics Center — view usage data, scenario statistics, and interaction analytics |

![CIS User Groups](images/cis_user-groups.png)

---

## Post-Provisioning: Review Joule Admin Settings

1. Open **Joule Admin Center**: `https://<joule-url>/admin`
2. Review the current state of the following settings:

| Setting | Description |
|---|---|
| **File Upload** | Allows end users to upload files for Joule to reference |
| **Web Search** | Allows Joule to include web search results in responses |
| **V10 Agentic Thinking** *(EAC only)* | Enables multi-step AI reasoning mode |

> Review the current state of these settings and document them. No action is required at this stage — the customer can enable or disable individual settings based on their requirements at any time after go-live.

---

## Validation

✅ All 10 formations are green in SAP for Me  
✅ Joule Work URL loads: `https://<tenant>.<region>.sapdas.cloud.sap/new`  
✅ Joule Admin Center accessible: `https://<tenant>.<region>.sapdas.cloud.sap/admin`  
✅ Joule Analytics Center accessible: `https://<tenant>.<region>.sapdas.cloud.sap/analytics`  
✅ Joule Admin Center accessible and settings reviewed  
✅ User groups assigned in CIS

---

**Next:** [Identity Provisioning — Handled by SAP](09_ips-jobs.md)
