---
title: Provision Core Components in SAP for Me
label: Important
phase: Set Up
estimated_time: 20 minutes (+ 5–10 minutes background provisioning)
---

# Provision Core Components in SAP for Me

## Objective
Provision the five foundational SMJ service tenants that all LoB integrations depend on. This must be completed before provisioning the Joule tenant itself.

---

## Steps

### 1. Open SAP for Me

1. Log in to **SAP for Me** (https://me.sap.com) with your S-User.
2. Navigate to **Portfolio & Products → My Product Packages**.
3. In the left catalog panel, select **Services**.
4. Locate the **Core Components** tile and confirm it is visible.

<!-- IMAGE: SAP for Me Product Packages page showing the Core Components tile -->
![SAP for Me Product Packages](images/setup_sfm-product-packages.png)

---

### 2. Start Core Components Provisioning

1. Click the **Core Components** tile.
2. Click **Start Provisioning**.

<!-- IMAGE: Core Components tile in SAP for Me with Start Provisioning button -->
![Core Components Tile](images/setup_core-components-tile.png)

---

### 3. Configure the Settings

Fill in the following fields:

| Field | Value |
|---|---|
| **Name** | A unique, descriptive name you can identify at a glance — see naming guidance below |
| **Resource Group** | Create a **dedicated** group for Core Components — separate from Joule |
| **Region** | **Europe** or **North America** — no other regions are currently supported |
| **Business Type** | Production or Non-Production |

> **Naming guidance:** Append meaningful suffixes so the component is immediately identifiable. Use a combination of:
> - Environment: `-dev`, `-test`, `-prod`
> - Region: `-europe`, `-northamerica` (or your own short identifier)
> - CIS/IAS tenant ID: the tenant identifier from your SAP Cloud Identity Services tenant
>
> Example: `acme-core-components-prod-europe` or `acme-core-components-prod-<cis-tenant-id>`
>
> Use lowercase only, no spaces. Consistent naming across Core Components, Joule, and all Resource Groups avoids confusion during troubleshooting.

<!-- IMAGE: Core Components provisioning configuration screen with all fields filled in -->
![Core Components Configuration](images/setup_core-components-config.png)

> ⚠️ Region and Business Type **cannot be changed after provisioning**. If the wrong region is selected, the entire setup must be recreated from scratch.

---

### 4. Review and Create

1. Click **Review and Create**.
2. Confirm the summary and submit.
3. Provisioning runs in the background — approximately **5–10 minutes**.

<!-- IMAGE: Review and Create confirmation screen for Core Components -->
![Review and Create](images/setup_core-components-review.png)

<!-- IMAGE: Provisioning in progress status for Core Components -->
![Provisioning In Progress](images/setup_core-components-progress.png)

---

## Validation

After provisioning completes, verify all five tenants are visible and **green** in the **Customer Landscape**:

| Tenant | Service |
|---|---|
| `acn` | Analytics & AI Core Node |
| `ans` | Autonomous Notification Service |
| `bcs` | Business Content Service |
| `esh` | Enterprise Search Hub |
| `stc` | Semantic Task Center |

<!-- IMAGE: Customer Landscape in SAP for Me showing all 5 core tenants in green status -->
![Core Tenants in Customer Landscape](images/setup_core-components-result.png)

✅ All five tenants visible and green = Core Components provisioned successfully.

---

**Next:** [Provision SAP Managed Joule for All LoB Systems](08_provision-smj.md)
