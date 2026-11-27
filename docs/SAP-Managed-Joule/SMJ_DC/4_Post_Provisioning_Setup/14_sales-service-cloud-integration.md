---
title: SAP Sales and Service Cloud v2 Integration
label: Important
phase: Set Up
estimated_time: 30 minutes
prerequisite: SMJ provisioned (setup_provision-smj.md)
---

# SAP Sales and Service Cloud v2 Integration

> 📌 **A dedicated Discovery Mission covers the full SMJ integration with SAP Sales and Service Cloud v2 in detail.**
> Refer to: **[SMJ SSC v2 Integration — Discovery Mission](#)** *(link placeholder)*
>
> This tile provides a summary of the key steps for reference within this guide.

## Objective
Connect SAP Sales and Service Cloud v2 (SSC v2) to SAP Managed Joule via application-scoped logon, configure the OIDC application in SCI, and verify the Joule icon for end users.

> ⚠️ **SAP Sales and Service Cloud v2 integration is only supported as part of the SAP Early Adopter Care (EAC) program.** It is not generally available. Contact your SAP Account Executive to confirm your eligibility before proceeding with this tile.

---

## Steps

### 1. Verify Formation Status

1. In **SAP for Me → Portfolio & Products → Joule Work → Resources**, check the SSC v2 formation.
2. Confirm the status is **green**.
   - If SSC v2 was not included during initial Joule provisioning: go to **Edit** on the Joule setup and add SSC v2 as a connected application.

---

### 2. Create OIDC Application in SAP Cloud Identity Services

1. Log in to **SAP Cloud Identity Services**.
2. Navigate to **Applications → Add Application**.
3. Create a new **OIDC application** for SSC v2.
4. Configure the application with the following settings:

| Setting | Required Value |
|---|---|
| Application Type | OIDC |
| Subject Name Identifier | `Email` |
| Default Name ID Format | `Email` |

5. Save the application.

![CIS — Create Application for SSC v2](images/setup_ssc-cis-create-application.png)
![CIS — SSC v2 Application OIDC Configure](images/setup_ssc-cis-oidc-configure.png)
![CIS — SSC v2 OIDC Add ACS URL](images/setup_ssc-cis-oidc-add-name.png)
![CIS — SSC v2 OIDC Redirect URI Configured](images/setup_ssc-cis-oidc-redirect-uri.png)
![CIS — SSC v2 OIDC Authentication Tab](images/setup_ssc-cis-oidc-authentication.png)
---

### 3. Exclude Existing Formation (If Applicable)

If SSC v2 was previously connected to a CMJ or other Joule formation:

1. In **SAP BTP Cockpit → Formations**, locate the existing formation containing SSC v2.
2. Select SSC v2 and click **Exclude from Formation**.
3. Wait for the status to change to **Ready** before continuing.

---

### 4. Configure Application-Scoped Logon

Since SSC v2 supports application-scoped logon, verify the trust is configured correctly:

1. In the SSC v2 OIDC application in SCI, confirm the **trust relationship** to the Joule IAS tenant is established.
2. Verify the Joule tenant is set as a trusted application in the SSC v2 application settings.

---

### 5. Verify Joule Icon Visibility

1. Log in to **SAP Sales and Service Cloud v2** as a test user.
2. Confirm the **Joule icon** is visible in the interface.
3. Send a basic test prompt to confirm Joule responds.

---

## Validation

✅ SSC v2 formation is green in SAP for Me  
✅ OIDC application created in SCI with correct Subject Name Identifier settings  
✅ Application-scoped logon trust configured  
✅ Joule icon visible in SAP Sales and Service Cloud v2

---

> ⚠️ **This tile is based on available program documentation. Confirm the latest detailed steps with SAP Support documentation before performing this integration, as guidance for SSC v2 may be updated.**

---

**Next:** [SAP IBP Integration](15_ibp-integration.md)
