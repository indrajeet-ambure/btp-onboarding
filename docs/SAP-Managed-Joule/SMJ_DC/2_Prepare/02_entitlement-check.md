---
title: Check Commercial Entitlements & System Versions
label: Important, prerequisites
phase: Prepare
estimated_time: 30 minutes
---

# Check Commercial Entitlements & System Versions

## Objective
Confirm commercial entitlements are visible in SAP for Me, system versions meet the minimum requirements, and CRM ID alignment is in place before triggering provisioning.

---

## 1. Verify Entitlement in SAP for Me

1. Log in to **SAP for Me** (https://me.sap.com) with your S-User.
2. Navigate to **Portfolio & Products → My Product Packages → Artificial Intelligence → Joule**.
3. Confirm the **Joule Work** tile is visible.

> If the Joule Work tile is not visible, your commercial entitlement has not been activated yet — wait for order confirmation or raise a request with your SAP account team.

- If multiple entitlement systems exist: click **Switch Entitlement System** and check the correct system before concluding the tile is missing.

<!-- IMAGE: SAP for Me showing Joule Work tile visible under Artificial Intelligence → Joule -->
![Joule Work Tile Visible](images/prepare_sku-verification.png)

---

## 2. Verify S-User Roles

The S-User performing the provisioning must have **Super Admin** or **Cloud Admin** privileges in SAP for Me. Confirm both roles are assigned:

- [ ] **Display Cloud Data**
- [ ] **Edit Cloud Data**

> These roles are required to trigger provisioning and manage Joule resources in SAP for Me. Without them, the Joule Setup tile will not be actionable.

<!-- IMAGE: S-User profile in SAP for Me showing role assignments -->
![S-User Roles](images/prepare_admin-access.png)

---

## 3. Verify Minimum System Versions

Confirm all LoB systems planned for SMJ connection meet the minimum supported versions:

| System | Minimum Supported Version |
|---|---|
| SAP SuccessFactors | Latest release |
| SAP S/4HANA Cloud, public edition | Latest release |
| SAP Ariba Buying | Latest release |
| SAP Ariba Sourcing | Latest release |
| SAP LeanIX | Latest release |
| SAP Integrated Business Planning (IBP) | Latest release |
| SAP S/4HANA Cloud Private Edition (PCE) | **2025 FPS01** or **2023 FPS03** minimum |
| SAP Sales and Service Cloud v2 | EAC / Early Adopter only — contact your SAP Account Executive |

---

## 4. Confirm SAP Customer Account Alignment

The Joule tenant and all connected SAP LoB systems must be registered under the **same SAP customer account** in SAP for Me.

- [ ] Confirm all LoB systems to be connected are visible under the same customer account in SAP for Me.

> Mismatched customer accounts will block provisioning. Contact your SAP account team to resolve this before starting.

---

## Validation Checklist

- [ ] Joule Work tile visible in SAP for Me under Artificial Intelligence → Joule
- [ ] S-User has Super Admin or Cloud Admin privileges (Display Cloud Data and Edit Cloud Data roles assigned)
- [ ] All planned LoB systems meet minimum version requirements
- [ ] All LoB systems confirmed under the same SAP customer account in SAP for Me

---

**Next:** [Validate Cloud Identity Services (CIS) Configuration](03_ias-prechecks.md)
