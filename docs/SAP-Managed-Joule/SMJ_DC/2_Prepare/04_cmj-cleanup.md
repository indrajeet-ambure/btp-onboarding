---
title: Clean Up Customer Managed Joule (If Applicable)
label: prerequisites
phase: Prepare
estimated_time: 30 minutes
---

# Clean Up Customer Managed Joule (If Applicable)

## Objective
If you have an existing Customer Managed Joule (CMJ) setup, document all connected systems and agree internally on which ones to migrate. Only the specific LoB systems moving to SMJ need to be excluded from their CMJ formation — other LoB systems can remain on CMJ in parallel.

> **Example:** You can keep SFSF on CMJ and move Ariba to SMJ. These two can run side by side.
>
> ⚠️ **No unified experience:** When LoB systems are split across CMJ and SMJ, each runs a separate, isolated Joule instance. Users on SFSF (CMJ) and users on Ariba (SMJ) access different Joule environments — there is no interconnection between them.

<!-- IMAGE: SAP Managed Joule via SAP for Me — Migration architecture showing CMJ subaccount (Joule, Work Zone, Cloud Foundry, Document Grounding) alongside new SMJ setup (Core Services, Joule Work & Desktop, SAP Document AI, Joule Studio) both connected through SAP Cloud Identity Services -->
![SMJ Migration Architecture](images/prepare_cmj-migration-overview.png)

> **Skip this tile entirely if no CMJ setup exists.** Proceed directly to [Verify Required Admin Access](05_admin-access.md).

---

## 1. Document All Systems in CMJ Formations

Before making any changes, record which systems are currently connected in your CMJ setup and which ones you plan to migrate to SMJ. You will need this list when executing the exclusion in the Set Up phase.

Use this table to track which systems will migrate:

| System | Connected to CMJ? | Migrate to SMJ? | Migration Order |
|---|---|---|---|
| SAP SuccessFactors | | | |
| SAP S/4HANA Cloud, public edition | | | |
| SAP Ariba | | | |
| SAP LeanIX | | | |
| SAP S/4HANA PCE | | | |
| Other | | | |

> The actual exclusion from CMJ formations happens later, in **[Exclude Systems from Customer Managed Joule](../3_SetUp/06_exclude-from-cmj.md)** (Set Up phase). Do not make any changes in BTP Formations yet.

---

## 2. Agree on Migration Plan

- [ ] Confirm which systems will be migrated to SMJ (systems can be migrated one at a time).
- [ ] Agree on migration order with your internal stakeholders.

### Migration Approaches

Choose the approach that fits your situation:

**Option A — Clean Rebuild (full cutover)**

All LoB systems are moved from CMJ to SMJ in one go. The existing CMJ setup is decommissioned before SMJ goes live.

| Pros | Cons |
|---|---|
| No split Joule experience during transition | Full downtime for Joule across all LoB systems simultaneously |
| Cleaner IAS/IPS configuration from the start | Higher coordination effort — all systems must be ready at the same time |

Best for: Organizations where all LoB systems are ready to migrate at the same time and downtime can be coordinated.

**Option B — Phased Migration (system by system)**

LoB systems are migrated one at a time. Each migrated system switches from CMJ to SMJ individually. Systems not yet migrated remain on CMJ.

| Pros | Cons |
|---|---|
| Smaller blast radius — risk isolated to one system at a time | Joule is temporarily split: migrated systems use SMJ, remaining systems use CMJ |
| Earlier value from SMJ for priority systems | Users on different LoB systems see different Joule environments during transition |

> ⚠️ During a phased migration, users on SMJ-connected systems and users on still-CMJ systems access completely separate Joule instances. There is no shared context, history, or unified experience between the two. This is expected and temporary — it resolves once all systems are on SMJ.

Best for: Organizations migrating LoB systems in waves or where different LoB readiness timelines prevent a simultaneous cutover.

---

## Validation Checklist

- [ ] All CMJ-connected systems documented in the table above
- [ ] Migration approach chosen (Clean Rebuild or Phased) and order agreed internally

---

**Next:** [Verify Required Admin Access](05_admin-access.md)
