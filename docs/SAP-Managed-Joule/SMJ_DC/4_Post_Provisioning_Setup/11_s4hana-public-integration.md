---
title: Integration to SAP S/4HANA Cloud, public edition
label: Important
phase: Set Up
estimated_time: 20 minutes
prerequisite: SMJ provisioned (setup_provision-smj.md)
---

# Integration to SAP S/4HANA Cloud, public edition

## Objective
Validate the Joule formation for S/4HC, assign the Joule plugin role to test users, and verify the Joule icon is visible in the Fiori Launchpad.

---

## Steps

### 1. Verify Formation Status

1. In **SAP for Me**, navigate to **Customer Landscape → Formations**.
2. Search for **Integration with Joule Core**.
3. Open the formation and confirm:
   - Status is **green**
   - **SAP S/4HANA Cloud, public edition** is listed as a connected system in the formation

<!-- IMAGE: SAP for Me → Customer Landscape → Formations → Integration with Joule Core showing S/4HC listed and green status -->

![Integration with Joule Core — S/4HC Connected](images/setup_s4hc-formation-green.png)

> If S/4HC does not appear in the formation, it was not selected during provisioning. Go back to the Joule Work provisioning tile in SAP for Me and add SAP S/4HANA Cloud, public edition.
![Add system in Joule Work — S/4HC Connected](images/setup_s4hc-formation-green.png)


---

### 2. Assign the Joule Plugin to the Business Role

1. Log in to **SAP S/4HANA Cloud** as an admin user.
2. Open the Fiori App: **Maintain Business Roles**.
3. Open the business role assigned to test users.
4. Add the Joule Plugin IAM App: **`F9202_TRAN`**
5. Save and publish the role.

<!-- IMAGE: Maintain Business Roles in S/4HC showing F9202_TRAN being added to the role -->
![S4HC Business Role - F9202_TRAN](images/setup_s4hc-role-assignment.png)

---

### 3. Assign the Role to Test Users

1. Open the Fiori App: **Maintain Business Users**.
2. Find each test user.
3. Assign the business role containing `F9202_TRAN`.
4. Save.

---

### 4. Verify Joule Icon Visibility

1. Log in to the **S/4HC Fiori Launchpad** as a test user (not the admin user).
2. Confirm the **Joule icon** is visible in the launchpad header or toolbar.

<!-- IMAGE: S/4HC Fiori Launchpad with the Joule icon highlighted -->
![S4HC Joule Icon Visible](images/setup_s4hc-joule-icon.png)

---

## Validation

✅ "Integration with Joule Core" formation is green and SAP S/4HANA Cloud, public edition is listed as a connected system  
✅ `F9202_TRAN` assigned to the test user's business role  
✅ Role assigned to test users via Maintain Business Users  
✅ Joule icon visible in S/4HC Fiori Launchpad

---

## Common Issues

| Issue | Likely Cause | Fix |
|---|---|---|
| Joule icon not visible | Role not assigned or IPS sync not run | Assign `F9202_TRAN`; re-run IPS job |
| 403 error for end users | BCS Delta Sync failed | Contact BCS team to trigger a manual full sync — this does **not** happen automatically |
| OIDC issuer error during authentication | OIDC issuer not HTTPS-compliant | Enable **Enforce compliant OIDC issuer** in CIS at the application level |
| Header size overflow for some users | Too many groups assigned per user | Reduce group assignments; configure IAS to use user info endpoint for group data |

> ⚠️ BCS Delta Sync to IDP happens automatically for user and role replication. However, Delta Sync to **BCS** does **not** happen automatically (known issue). Contact the BCS team directly if users receive 403 errors after role assignment.

---

**Next:** [Integration to SAP S/4HANA Cloud, Private Cloud Edition](12_s4hana-pce-integration.md)
