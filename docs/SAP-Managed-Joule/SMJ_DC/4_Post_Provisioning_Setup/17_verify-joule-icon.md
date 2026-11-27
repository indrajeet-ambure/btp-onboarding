---
title: Verify Joule Icon in LoB Systems
label: Test
phase: Post Provisioning Setup
estimated_time: 30 minutes
prerequisite: Core infrastructure validation passed (../3_SetUp/16_core-validation.md)
---

# Verify Joule Icon in LoB Systems

## Objective
Confirm the Joule icon is visible and functional for test users across all connected LoB systems.

> **For each system:** log in as a **test user** (not an admin) and perform the check. Role assignments made in the previous setup tiles must already be in place.

---

## SAP SuccessFactors

1. Log in to the **SFSF Fiori Launchpad** as a test user.
2. Confirm the **Joule icon** is visible in the toolbar.
3. Ask a basic HR question (e.g., *"How many vacation days do I have left?"*) and confirm Joule responds.

| Check | Status |
|---|---|
| Joule icon visible in SFSF | ☐ |
| Joule responds to a basic HR query | ☐ |

---

## SAP S/4HANA Cloud, public edition

1. Log in to the **S/4HC Fiori Launchpad** as a test user.
2. Confirm the **Joule icon** is visible in the toolbar.
3. Ask a basic query (e.g., *"Show my open purchase orders"*) and confirm Joule responds.

| Check | Status |
|---|---|
| Joule icon visible in S/4HC | ☐ |
| Joule responds to a basic S/4 query | ☐ |

---

## SAP S/4HANA Cloud, Private Cloud Edition

1. Log in to the **PCE Fiori Launchpad** as a test user.
2. Confirm the **Joule icon** is visible in the toolbar.
3. Ask a basic query and confirm Joule responds.

| Check | Status |
|---|---|
| Joule icon visible in PCE | ☐ |
| Joule responds to a basic PCE query | ☐ |

---

## SAP Ariba

1. Log in to **SAP Ariba** as a test user.
2. Confirm the **Joule icon** is visible.
3. Confirm Joule responds to a test prompt.

| Check | Status |
|---|---|
| Joule icon visible in Ariba | ☐ |
| Joule responds to a test prompt | ☐ |

---

## SAP LeanIX

1. Log in to **SAP LeanIX** as a test user (must be at least a Viewer and have logged in at least once before).
2. Confirm the **Joule icon** is visible (auto-provisioned, no manual role assignment needed).
3. Confirm Joule responds to a test prompt.
4. *If AI Agent Discovery is in scope:* open the **Discovery Inbox** and verify AI Agents appear (auto-refreshes every 30 minutes).

| Check | Status |
|---|---|
| Joule icon visible in LeanIX | ☐ |
| Joule responds | ☐ |
| Agents visible in Discovery Inbox *(if applicable)* | ☐ |

---

## SAP Sales and Service Cloud v2

1. Log in to **SAP Sales and Service Cloud v2** as a test user.
2. Confirm the **Joule icon** is visible.
3. Confirm Joule responds to a test prompt.

| Check | Status |
|---|---|
| Joule icon visible in SSC v2 | ☐ |
| Joule responds | ☐ |

---

## SAP IBP *(if in scope)*

1. Log in to **SAP IBP** as a test user.
2. Confirm the **Joule icon** is visible.
3. Confirm Joule responds.

| Check | Status |
|---|---|
| Joule icon visible in IBP | ☐ |
| Joule responds | ☐ |

---

## Troubleshooting — Icon Not Visible

| System | Issue | Fix |
|---|---|---|
| SFSF | Icon missing | In SFSF Admin Center → Manage Permission Roles → Permissions → Joule → enable Access to Joule; re-run IPS job |
| S/4HC | Icon missing | Verify `F9202_TRAN` in business role; contact BCS team for manual sync |
| PCE | Icon missing | Verify Cloud Connector is green; check SAP Note implementation |
| Ariba | Icon missing | Verify formation is green; check Ariba user group assignments |
| LeanIX | Icon missing | Verify formation is green; confirm test user has Viewer role in LeanIX |
| Any system | 403 error | BCS Delta Sync failure — contact BCS team for manual full sync |
| Any system | SSO login fails | Check IAS Identity Federation setup; verify corporate IdP trust |

---

## Validation Summary

- [ ] Joule icon visible and responsive in all connected LoB systems
- [ ] At least one test query confirmed per system
- [ ] No 403 errors for test users

✅ All LoB systems validated = proceed to Complete phase.

---

**Next:** [Troubleshoot Common Issues](../5_Troubleshoot/18_troubleshooting.md)
