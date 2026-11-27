---
title: Integration to SAP Ariba
label: Important
phase: Set Up
estimated_time: 15 minutes
prerequisite: SMJ provisioned with Ariba selected as a connected application (setup_provision-smj.md)
---

# Integration to SAP Ariba

## Objective
Verify the Ariba formation, confirm required user groups, and validate the Joule icon is visible for end users.

---

## Steps

### 1. Verify Formation Status

1. In **SAP for Me**, navigate to **Customer Landscape → Formations**.
2. Search for **Integration with Joule Core**.
3. Open the formation and confirm:
   - Status is **green**
   - **SAP Ariba Buying** and/or **SAP Ariba Sourcing** (whichever you selected during provisioning) are listed as connected systems

<!-- IMAGE: SAP for Me → Customer Landscape → Formations → Integration with Joule Core showing Ariba listed and green status -->

![Integration with Joule Core — Ariba Connected](images/setup_ariba-formation-green.png)

> If Ariba does not appear in the formation, it was not selected during provisioning. Go back to the Joule Work provisioning tile in SAP for Me and add SAP Ariba Buying and/or SAP Ariba Sourcing.
![Add system in JW — Ariba Connected](images/setup_ariba-formation-green.png)
---

### 2. Verify Required Ariba User Groups for Test Users

Based on User profile assign below user groups in Ariba for Joule and Agent access to work:

| User Group |
|---|
| Sourcing Agent |
| Sourcing Manager |
| Sourcing Approver |
| Sourcing Event Agent User |
| Purchasing Agent |
| Purchasing Manager |
| Contract Administrator |
| Contract Agent |
| Customer Administrator |
| Supplier Manager |

> Full group list available in the Ariba SMJ Enablement guide on SAP Help Portal.

---

### 3. Verify Joule Icon Visibility

1. Log in to **SAP Ariba** as a test user.
2. Confirm the **Joule icon** is visible in the Ariba interface.
3. Send a test prompt to confirm Joule responds.

---

## Validation

✅ "Integration with Joule Core" formation is green and SAP Ariba Buying / SAP Ariba Sourcing is listed as a connected system  
✅ Required Ariba user groups assigned to test users  
✅ Joule icon visible in SAP Ariba for a test user

---

## Common Issues

| Issue | Likely Cause | Fix |
|---|---|---|
| Joule icon not visible | Formation not yet complete or user group missing | Verify formation is green; check Ariba user group assignments for the test user |
| Formation shows error | IAS conflict or misconfiguration | Check IAS for legacy `joule-api` entries; raise support ticket if needed |
| Icon visible but no response | User group missing | Verify Ariba user group assignments for the test user |

---

**Next:** [SAP Sales and Service Cloud v2 Integration](14_sales-service-cloud-integration.md)
