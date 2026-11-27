---
title: Validate Cloud Identity Services (CIS) Configuration
label: Important, prerequisites
phase: Prepare
estimated_time: 45 minutes
---

# Validate Cloud Identity Services (CIS) Configuration

## Objective
Identify the correct CIS tenant for SMJ, validate CIS configuration for each LoB application, and confirm there are no conflicts with existing Joule setups.

---

## 1. Identify the CIS Tenant for SMJ

- [ ] Confirm which CIS tenant will be used for SAP Managed Joule.
- [ ] Identify which LoB systems are currently on CMJ and which will move to SMJ.
- [ ] Note: **different LoB systems can run on CMJ and SMJ simultaneously** — for example, SFSF can remain on CMJ while Ariba moves to SMJ. The constraint applies **per LoB system**, not globally.
- [ ] The same LoB system **cannot** be connected to both CMJ and SMJ at the same time — only the specific systems being migrated need to be excluded from CMJ first.
- [ ] **Important:** When LoB systems are split across CMJ and SMJ, the two Joule instances are **completely separate**. There is no unified Joule experience across them — a user on SFSF (CMJ) and a user on Ariba (SMJ) access different Joule environments with no interconnection.

> ⚠️ Only remove a LoB system from its CMJ formation when you are ready to connect it to SMJ. Other LoB systems still on CMJ can remain untouched.

---

## 2. Validate IAS Configuration per LoB Application

For each LoB application connected to the IAS tenant (SFSF, Ariba, S/4HC, etc.):

1. In **SAP Cloud Identity Services**, open the application.
2. Navigate to **Trust → Subject Name Identifier**.
3. Confirm both settings are correct:

| Setting | Required Value |
|---|---|
| Subject Name Identifier | `Email` |
| Default Name ID Format | `Email` |

4. Check for legacy API entries that will conflict with SMJ:
   - [ ] No consumed API entry named `joule-api`
   - [ ] No consumed API entry named `das-ias`

> ⚠️ Legacy `joule-api` or `das-ias` entries left over from a previous CMJ setup will cause `OPERATION_FAILED` during SMJ provisioning. Remove them before proceeding.

---

## 4. CIS Tenant Setup for Multi-Tier Environments

SAP Managed Joule supports multi-tier landscapes — for example, development, test, and production — where each environment runs as a separate SMJ instance with its own configuration.

> ⚠️ **Non-production must be provisioned before production.** All provisioning and role assignment steps must be performed separately for each environment. Do not skip the non-production environment — SAP for Me requires it to be set up before the production environment can be created.

### One Productive SMJ per CIS Tenant

The constraint "one productive SMJ per CIS tenant" applies **only to productive instances**. Non-productive instances are a separate count. For multi-tier landscapes this means:

| Environment | CIS Tenant |
|---|---|
| Non-Production (Dev / Test) | Separate CIS tenant — distinct from production |
| Production | Its own CIS tenant — one productive SMJ allowed per tenant |

- [ ] Confirm you have a dedicated CIS tenant available for the **production** environment.
- [ ] Confirm you have a dedicated CIS tenant available for the **non-production** environment (if applicable).

> Each environment's CIS tenant is configured independently. Settings, user groups, and domain trusts are not shared between environments. Keep configuration consistent across tiers so non-production behavior reflects production.

---

## Validation Checklist

- [ ] CIS tenant identified and confirmed for SMJ
- [ ] No existing CMJ Joule tenant on the same CIS (or decommission planned)
- [ ] Subject Name Identifier = `Email` for all LoB applications in IAS
- [ ] Default Name ID Format = `Email` for all LoB applications in IAS
- [ ] No legacy `joule-api` or `das-ias` entries present in any LoB application
- [ ] Separate CIS tenant confirmed for production environment
- [ ] Separate CIS tenant confirmed for non-production environment (if applicable)
- [ ] Non-production environment will be provisioned before production

---

**Next:** [Clean Up Customer Managed Joule (If Applicable)](04_cmj-cleanup.md)
