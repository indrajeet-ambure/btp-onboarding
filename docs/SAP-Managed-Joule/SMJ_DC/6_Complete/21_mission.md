# Complete the Mission

## Objective
Perform a final end-to-end validation to confirm SMJ is fully operational across all connected systems, then mark the mission as complete.

---

## Final Post-Setup Checklist

Work through each area and confirm all items are done before marking the mission complete.

### Core Infrastructure

| Check | Done? |
|---|---|
| All 10 formations green in SAP for Me (Customer Landscape → Formations) | ☐ |
| Joule Work URL accessible: `https://<tenant>.<region>.sapdas.cloud.sap/new` | ☐ |
| Joule Admin Center accessible: `https://<tenant>.<region>.sapdas.cloud.sap/admin` | ☐ |
| File Upload enabled in Joule Admin | ☐ |
| Web Search enabled in Joule Admin | ☐ |
| V10 Agentic Thinking enabled *(EAC only — skip if not applicable)* | ☐ |

### Identity & Access

| Check | Done? |
|---|---|
| IPS jobs completed — users and roles visible in IAS | ☐ |
| Test users can log in via corporate SSO | ☐ |
| AMS access policies assigned to test users | ☐ |
| BCS sync completed (manual trigger confirmed) | ☐ |
| IAS shows Shared Authorizations with `das-ias` on all LoB applications | ☐ |

### LoB System Validation

| System | Joule Icon Visible | Joule Responds |
|---|---|---|
| SAP SuccessFactors | ☐ | ☐ |
| SAP S/4HANA Cloud, public edition | ☐ | ☐ |
| SAP S/4HANA Cloud Private Edition *(if in scope)* | ☐ | ☐ |
| SAP Ariba | ☐ | ☐ |
| SAP LeanIX | ☐ | ☐ |
| SAP Sales and Service Cloud v2 *(if in scope)* | ☐ | ☐ |
| SAP IBP *(if in scope)* | ☐ | ☐ |

---

## Key Constraints to Document for the Customer

Keep these constraints on hand for your post-go-live reference:

| Constraint | Detail |
|---|---|
| Supported regions | Europe and North America only |
| CMJ and SMJ coexistence | Different LoB systems can run on CMJ and SMJ simultaneously — the same LoB system cannot be on both at once. **Each Joule instance is isolated — no unified experience across the two.** |
| PCE version minimum | 2025 FPS01 or 2023 FPS03 |
| App-scoped logon | Supported for: LeanIX, PCE (SAP-managed). Not for: SFSF, Ariba, S/4HC public |
| DC migration | Not supported — full re-provisioning required for DC changes |
| Same CRM ID | Joule and all connected SAP SaaS systems must share the same CRM ID |
| BCS Delta Sync | Not automatic — must be triggered manually; 403 errors indicate a failed sync |
| Business Type / Resource Group | Cannot be changed after provisioning |
| Multiple backends per solution | Cannot connect more than one back-end system for the same SAP solution to a single SMJ instance |
| Joule icon in SAP Build Work Zone / SAP Start | Not supported — the Joule icon cannot be enabled in SAP Build Work Zone or SAP Start |
| One SMJ per IAS/CIS tenant | Only one productive SMJ instance is permitted per SAP Cloud Identity Services tenant |
| SAP Analytics Cloud insights | Not supported — SAP Analytics Cloud analytical insights are not available in SMJ |
| Microsoft Copilot | Not supported — Microsoft Copilot integration is not available with SMJ |
| Joule Studio classic edition | Not available — only Joule Studio 2.0 is supported with SMJ |

---

## Further Resources

| Resource | Link |
|---|---|
| SAP Managed Joule Help Portal | https://help.sap.com/docs/joule |
| Joule Work Documentation | https://help.sap.com/docs/joule/joule-work/welcome-to-joule-work |
| Autonomous Enterprise Documentation | https://help.sap.com/docs/Autonomous_Enterprise |
| SAP for Me Portal | https://me.sap.com |
| SAP Note — IPS Files for S/4HC | SAP Note 3784171 |
| SAP Note — PCE Managed Integration | SAP Note 3678484 |
| PCE SAP Notes (apply in order) | 3665142, 3766396, 3772510, 3778426 |

---

## Mark the Mission Complete

Once all checklist items above are confirmed:

1. Return to the **Discovery Center Mission** page.
2. Click **Complete Mission**.

<!-- IMAGE: Discovery Center mission page showing the Complete Mission button -->
![Complete Mission Button](images/complete_mission-button.png)

---

*Congratulations — SAP Managed Joule is live.*

*Document Version: 1.0 | August 2026 | INTERNAL — SAP and Partners under NDA Only*

---

A huge congratulations to you and the team on a successful project. To formally complete the project, please go to your mission and in the top right corner under 'More' click 'Complete Mission'.

![Complete Mission Dropdown](complete_mission_dropdown.png)

We would love to hear your feedback, on the entire project so that we may continue to improve our offering. See you in the next mission.
