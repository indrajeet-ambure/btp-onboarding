---
title: Validate Core Infrastructure & Formations
label: Test
phase: Set Up
estimated_time: 30 minutes
---

# Validate Core Infrastructure & Formations

## Objective
Confirm all core SMJ infrastructure components are operational and Joule Work and Admin URLs are accessible before testing individual LoB systems.

---

## 1. Validate All 10 Formations in SAP for Me

1. In **SAP for Me**, navigate to **Customer Landscape → Formations**.
2. Check the status of every formation:

| # | Formation | Expected Status |
|---|---|---|
| 1 | Core Components | ✅ Green |
| 2 | Integration with Joule Core for AutoSQL | ✅ Green |
| 3 | Integration with SAP Managed Task Center | ✅ Green |
| 4 | Integration with Agent Gateway | ✅ Green |
| 5 | Integration with SAP Notification Service | ✅ Green |
| 6 | Integration with SAP Cloud Identity Services | ✅ Green |
| 7 | Integration with Extensibility Service Hub | ✅ Green |
| 8 | Integration with Joule Core | ✅ Green |
| 9 | Integration with SAP HANA Cloud Data Product Query | ✅ Green |
| 10 | Integration with Business Content Service | ✅ Green |

> ⚠️ If any formation shows `OPERATION_FAILED` or `CONFIG_PENDING`: **capture the Troubleshooting Key immediately** — it is only valid for approximately 24 hours and must be included in any support ticket. Open the failed formation details to find the key.

---

## 2. Validate Joule Work and Admin Access

### Joule Work (End-User Interface)

1. Open: `https://<tenant>.<region>.sapdas.cloud.sap/new`
2. Confirm the page loads and you can log in. Authentication follows your CIS configuration.
3. Confirm the Joule Work home screen is visible.

![Joule Work Home Screen](images/setup_validation-joule-work-home.png)

### Joule Admin Center

1. Open: `https://<tenant>.<region>.sapdas.cloud.sap/admin`
2. Confirm the Admin Center is accessible (requires `joule_tenant_admin` IAS group).
3. Note the current state of the following settings:

| Setting | Status |
|---|---|
| File Upload | ☐ Check current state |
| Web Search | ☐ Check current state |
| V10 Agentic Thinking *(EAC only)* | ☐ Check current state |

<!-- IMAGE: Joule Admin Center showing File Upload, Web Search, and V10 toggles enabled -->
![Joule Admin Center Settings Active](images/test_joule-admin-settings.png)

---

## 3. Check Applications in CIS

1. Copy your **Tenant ID** from SAP for Me — navigate to **Portfolio & Products → Joule → Resources**, click the Joule Work tenant entry, and copy the Tenant ID from the General Information panel.
2. Open **SAP Cloud Identity Services**.
3. Navigate to **Applications & Resources → Applications**.
4. Search using the Tenant ID and confirm the SMJ applications are present.

---

## 4. Check User Groups

Navigate to **Users & Authorizations → User Groups** in CIS.

Verify the following groups are present:

| Group | Purpose |
|---|---|
| `joule_tenant_admin` | Access to Joule Admin Center |
| `joule_end_user` | Standard Joule Work access for business users |

> These groups are created automatically by SAP during provisioning. If they are missing, contact SAP support.

---

## 5. Formation Failure Response

If a formation shows a failure status:

| Step | Action |
|---|---|
| 1 | Open the failed formation in SAP for Me |
| 2 | Copy the **Troubleshooting Key** (valid ~24 hours only) |
| 3 | Check the error message for known causes (see Complete phase troubleshooting tile) |
| 4 | Raise a support ticket with: formation ID + Troubleshooting Key + error message |

<!-- IMAGE: Failed formation in SAP for Me showing the Troubleshooting Key location -->
![Troubleshooting Key Location](images/test_troubleshooting-key.png)

---

## Validation Summary

- [ ] All 10 formations green
- [ ] Joule Work URL loads and login works
- [ ] Joule Admin Center accessible and settings reviewed
- [ ] Test users login works

✅ All checks passed = proceed to LoB system validation.

---

## ✅ Your Joule Work Environment is Live

All formations are green and core infrastructure is operational. Users can now log in to Joule Work and get started — no LoB-specific integration is required to access the core experience.

**End users can access Joule Work at:**
```
https://<tenant>.<region>.sapdas.cloud.sap/new
```

> Authentication method depends on the IAS configuration chosen by the customer — typically corporate SSO, but may vary based on how IAS is set up for their landscape.

### What's available now
| Capability | Available |
|---|---|
| Joule Work home screen | ✅ Yes |
| Joule Work Conversation, Spaces | ✅ Yes |
| Web Search (if enabled) | ✅ Yes |
| File Upload (if enabled) | ✅ Yes |
| LoB-specific skills (SFSF, S/4HC, Ariba, …) | ⏳ After Post Provisioning Setup |

> **LoB-specific skills** become available after completing Joule Work Provisioning Setup. Users can enable individual skills via **User Profile → Explore Skills** — this is an individual-level setting each user controls themselves.

![Explore Skills](images/setup_validation-explore-skills.png)

---

**Next:** [Post Provisioning Setup — LoB Integrations](../4_Post_Provisioning_Setup/)
