---
title: SAP IBP Integration
label: Important
phase: Post Provisioning Setup
estimated_time: TBD
draft: true
---

# SAP IBP Integration

> 📌 **A dedicated Discovery Mission covers the full SMJ integration with SAP Integrated Business Planning in detail.**
> Refer to: **[SMJ IBP Integration — Discovery Mission](#)** *(link placeholder)*
>
> This tile provides a summary of the key steps for reference within this guide.

## Objective
Connect SAP Integrated Business Planning (IBP) to SAP Managed Joule.

> ⚠️ **Steps for IBP integration are not yet fully documented.** The content below reflects the general SMJ integration pattern. Confirm specific steps and role IDs by checking the latest SAP Help documentation before proceeding.

---

## Current Status

| Item | Status |
|---|---|
| IBP Joule integration | Officially supported — check SAP for Me for the IBP tile under the Joule package |
| Supported Joule features in IBP | Confirm on SAP Help Portal |
| Prerequisites | TBD — confirm on SAP Help Portal |
| IPS job configuration | TBD — confirm on SAP Help Portal |

---

## Expected Setup Pattern (Subject to Change)

Based on the general SMJ integration pattern for LoB systems, IBP setup is expected to follow these steps:

### 1. Verify IBP Is Available in SAP for Me

- Confirm the IBP tile appears under the Joule package in SAP for Me.
- Confirm your entitlement supports IBP integration.

---

### 2. Add IBP to the Joule Setup

1. In **SAP for Me → Portfolio & Products → Joule Work → Resources**, select the existing Joule setup.
2. Click **Edit** and add **SAP IBP** as a connected application.
3. Complete the configuration wizard.
4. Confirm the formation status turns **green**.

---

### 3. Assign User Roles in IBP

- Assign the Joule access role (role ID TBC — confirm in the latest IBP + Joule integration documentation) to test users' business roles in IBP.

---

### 4. Verify Joule Icon Visibility

1. Log in to **SAP IBP** as a test user.
2. Confirm the **Joule icon** is visible in the IBP interface.
3. Send a test prompt to confirm Joule responds.

---

## Resources

| Resource | Reference |
|---|---|
| SAP IBP Help Portal | https://help.sap.com/docs/ibp |
| SAP for Me | https://me.sap.com |
| SAP Support | Contact SAP Support for IBP integration availability |

---

**Next:** [Verify Joule Icon in LoB Systems](17_verify-joule-icon.md)
