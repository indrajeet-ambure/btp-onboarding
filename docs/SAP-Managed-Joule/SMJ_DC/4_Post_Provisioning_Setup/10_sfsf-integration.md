---
title: Integration to SAP SuccessFactors
label: Important
phase: Set Up
estimated_time: 20 minutes
prerequisite: SMJ provisioned (../3_SetUp/08_provision-smj.md)
---

# Integration to SAP SuccessFactors

## Objective
Validate the Joule formation for SFSF, grant Joule access in the SFSF permission role, confirm IAS Shared Authorizations, and verify the Joule icon is visible for end users.

---

## Steps

### 1. Verify Formation Status

1. In **SAP for Me**, navigate to **Customer Landscape → Formations**.
2. Search for **Integration with Joule Core**.
3. Open the formation and confirm:
   - Status is **green**
   - **SAP SuccessFactors** is listed as a connected system in the formation

<!-- IMAGE: SAP for Me → Customer Landscape → Formations → Integration with Joule Core showing SFSF listed and green status -->
![Integration with Joule Core — SFSF Connected](images/setup_sfsf-formation-green.png)

> If SFSF does not appear in the formation, it was not selected during provisioning. Go back to the Joule Work provisioning tile in SAP for Me and add SAP SuccessFactors.

![SFSF Not in Formation](images/setup_sfsf-not-in-formation.png)

---

### 2. Grant Joule Access in the SFSF Permission Role

1. Log in to **SAP SuccessFactors** as `sfadmin`.
2. Navigate to **Admin Center → Manage Permission Roles**.
3. Open the permission role assigned to test users.
4. Go to **Permissions** and find the **Joule** section.
5. Enable **Access to Joule** - this enable users to access Joule with SuccessFactors.
6. Save the role.

<!-- IMAGE: SFSF Manage Permission Roles screen showing Joule section with Access to Joule enabled -->
![SFSF Permission Role - Joule Access](images/setup_sfsf-role-assignment.png)

---

### 3. Confirm Shared Authorizations in CIS

1. In **SAP Cloud Identity Services → Applications**, open the **SAP SuccessFactors** application.
2. Navigate to **Trust → Shared Authorizations**.
3. Confirm the application shows **Shared Authorizations** with `das-ias` (ideally including the tenant number).

> If you use a **third-party Identity Provider (IdP)**, configure **Identity Federation** in IAS before this step. The corporate IdP must be set up as a trusted IdP, and user attributes must be mapped correctly.

---

### 4. Verify Joule Icon Visibility

1. Log in to the **SuccessFactors** as a test user (do not use sfadmin for this check).
2. Confirm the **Joule icon** is visible in the launchpad header or toolbar.

<!-- IMAGE: SuccessFactors with the Joule icon highlighted in the toolbar -->
![SFSF Joule Icon Visible](images/setup_sfsf-joule-icon.png)

---

## Validation

✅ "Integration with Joule Core" formation is green and SAP SuccessFactors is listed as a connected system  
✅ Joule — Access to Joule permission enabled in the SFSF permission role  
✅ CIS shows Shared Authorizations with `das-ias` on the SFSF application  
✅ Joule icon visible in SuccessFactors for a test user

---

## Common Issues

| Issue | Likely Cause | Fix |
|---|---|---|
| Joule icon not visible | Joule permission not enabled in SFSF role | In SFSF Admin Center → Manage Permission Roles → Permissions → Joule → enable Access to Joule |
| `CONFIG_PENDING` in SAP for Me | Sync failure between Joule Core and SFSF | Raise ticket under `LOD-SF-INT` — include formation ID and Troubleshooting Key |
| No `das-ias` in Shared Authorizations | Formation not yet complete | Wait for formation to finish; recheck SAP for Me |
| 403 error for end users | BCS Delta Sync not completed | Contact BCS team for manual full sync |

---

**Next:** [Integration to SAP S/4HANA Cloud, public edition](11_s4hana-public-integration.md)
