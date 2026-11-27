---
title: Verify Required Admin Access
label: prerequisites
phase: Prepare
estimated_time: 15 minutes
---

# Verify Required Admin Access

## Objective
Confirm that all required admin roles are available and accessible before starting the setup.

Based on the LoB systems you plan to connect, make sure the relevant admins are available for Post Provisioning Setup. **SAP for Me S-User is mandatory** — without it, provisioning cannot be triggered.

---

## Required Access per System

Verify the following roles are in place **before the setup session**. Only confirm the systems relevant to your planned LoB scope:

> **SAP for Me S-User is required for all setups.** All other roles apply based on the LoB systems you plan to connect.

| System | Required Role / Access |
|---|---|
| SAP for Me | S-User with **Super Admin** or **Cloud Admin** privileges (**Display Cloud Data** and **Edit Cloud Data** roles) |
| SAP BTP | **Global Account Admin** |
| SAP Cloud Identity Services (CIS) | **Administrator** |
| SAP SuccessFactors | **SFADMIN** |
| SAP Ariba | **Administrator** |
| SAP S/4HANA Cloud, public edition | **Administrator** |
| SAP S/4HANA Cloud Private Edition (PCE) | User with **`SAP_PCE_MNGD_INTEG`** role |
| SAP LeanIX | **Administrator** |
| SAP Sales and Service Cloud v2 | **Administrator** |
| SAP IBP | **Administrator** *(if in scope)* |

---

## Additional Notes

- **SFADMIN** is required in SFSF to enable AI Service Administration settings and assign role permissions.
- **Global Account Admin** in BTP is required for Joule Studio provisioning.
- For **PCE**, the `SAP_PCE_MNGD_INTEG` role is generated via transaction PFCG — confirm the role exists and is assigned before starting PCE integration.
- Arrange access for all relevant systems **before the setup session** to avoid delays.

---

**Next → Start Setup:** [Exclude Systems from Customer Managed Joule](../3_SetUp/06_exclude-from-cmj.md) *(if CMJ exists)* or [Provision Core Components in SAP for Me](../3_SetUp/07_core-components.md)
