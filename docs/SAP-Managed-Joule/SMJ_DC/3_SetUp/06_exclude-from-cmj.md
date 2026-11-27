---
title: Exclude Systems from Customer Managed Joule
label: Important
phase: Set Up
estimated_time: 20 minutes
---

# Exclude Systems from Customer Managed Joule

## Objective
Remove LoB systems from existing CMJ formations so they are free to be connected to SAP Managed Joule.

> **Skip this tile if no CMJ setup exists.** Proceed directly to [Provision Core Components in SAP for Me](07_core-components.md).

---

## Steps

### 1. Open BTP Formations

1. Log in to **SAP BTP Cockpit** (https://cockpit.btp.cloud.sap).
2. Navigate to your **Global Account → Formations**.
3. Locate the existing CMJ formation.

<!-- IMAGE: SAP BTP Cockpit Formations page showing the CMJ formation and its connected systems -->
![BTP Formations Page](images/setup_cmj-formations.png)

---

### 2. Exclude Each System from the Formation

For each system you plan to migrate to SMJ:

1. Select the system within the formation.
2. Click **Exclude from Formation**.
3. Wait for the system status to change to **Ready**.

<!-- IMAGE: System exclusion dialog in BTP showing the Exclude from Formation button -->
![Exclude from Formation](images/setup_cmj-exclude-dialog.png)

Repeat for each system to be connected to SMJ (SFSF, S/4HC, Ariba, LeanIX, etc.).

> ⚠️ **Hard stop:** If the formation shows an error and the system cannot be excluded — **stop here**. Do not proceed with SMJ provisioning. Capture the error details, raise a support ticket, and wait for resolution before continuing.

---

### 3. Clean Up CIS for Systems Being Migrated

After excluding each system from the CMJ formation, remove legacy Joule entries from CIS to avoid conflicts during SMJ provisioning:

1. In **SAP Cloud Identity Services (CIS)**, open the application for each LoB system being migrated (e.g., SFSF, Ariba).
2. Navigate to **Trust → Consumed APIs** (or Dependencies).
3. Remove any entries named `joule-api` or `das-ias` left over from the CMJ setup for that system.

> LoB systems staying on CMJ do not need to be touched in CIS.

---

## Validation

- [ ] All target systems show **Ready** status in BTP
- [ ] No target system is still listed as active within the CMJ formation
- [ ] No `joule-api` or `das-ias` entries remaining in CIS for systems being migrated to SMJ
- [ ] *(Phased migration only)* CMJ formations for LoB systems remaining on CMJ are untouched

✅ All systems excluded and showing Ready = safe to proceed with SMJ provisioning.

---

**Next:** [Provision Core Components in SAP for Me](07_core-components.md)
