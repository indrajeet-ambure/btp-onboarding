---
title: Add or Remove Systems Post-Setup
label: Important
phase: Troubleshoot
estimated_time: 15 minutes
---

# Add or Remove Systems Post-Setup

## Objective
Modify the connected LoB systems in an existing SMJ setup — add systems that were not included at initial provisioning, or remove systems that are no longer needed.

---

## Steps

### 1. Navigate to the Joule Setup in SAP for Me

1. Log in to **SAP for Me** (https://me.sap.com) with your S-User.
2. Navigate to **Portfolio & Products → Joule Work → Resources** tab.
3. Locate your existing Joule setup.

---

### 2. Edit the Setup

1. Select the existing Joule setup.
2. Click **Edit**.

---

### 3. Add or Remove Systems

**To add a system:**
- On the **Select Applications** step, select the new LoB system to add.
- Ensure the system's prerequisites are completed before adding (refer to the relevant integration tile for that system).

**To remove a system:**
- On the **Select Applications** step, deselect the system to be removed.

---

### 4. Review and Save

1. Review the updated formation list on the **Set Up Formations** step.
2. Click **Review and Create** to apply the changes.
3. Monitor the updated formation status in SAP for Me until all formations return to **green**.

---

## Important Constraints

| Constraint | Detail |
|---|---|
| **Region changes** | Not supported. If a region change is required, the entire SMJ setup must be recreated from scratch. |
| **Business Type changes** | Production / Non-Production cannot be changed post-setup. |
| **Resource Group changes** | Cannot be modified after provisioning. |
| **Only field values are editable** | System additions and removals are supported; configuration fields cannot be changed. |

---

## Validation

✅ Updated formations show green in SAP for Me  
✅ Newly added system is visible in the LoB formation list  
✅ Joule icon verified for test users in the newly added system *(repeat relevant integration tile)*

---

**Next:** [Share Your Feedback](../6_Complete/20_share-feedback.md)
