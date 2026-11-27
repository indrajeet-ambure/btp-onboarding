---
title: Troubleshoot Common Issues
label: Important
phase: Troubleshoot
estimated_time: Reference — use as needed
---

# Troubleshoot Common Issues

## Objective
Quickly identify and resolve the most common blockers encountered during SMJ provisioning and post-setup.

> **First step for any formation failure:** Capture the **Troubleshooting Key** immediately from the failed formation in SAP for Me. It is valid for approximately **24 hours only**. Always include it in support tickets — without it, resolution will be significantly slower.

---

## Formation Errors

| Error | Root Cause | Fix |
|---|---|---|
| `OPERATION_FAILED` on any formation | Duplicate `joule-api` or `das-ias` entry in IAS from a previous CMJ setup | In IAS, locate the LoB application → delete the old `Joule – das-ias` consumed API entry → retry provisioning |
| `CONFIG_PENDING` — Joule Core + SFSF | Sync failure between Joule Core and SFSF | Raise ticket under `LOD-SF-INT` — include: formation ID, Troubleshooting Key, SFSF tenant ID |
| Core Components tile missing in SAP for Me | Order not yet in **Booked** state | Wait for order processing; check with the order approval team |
| Multiple entitlement systems shown | Wrong entitlement system selected | Click **Switch Entitlement System** → verify the Joule Work and Core Components tiles are visible in the correct system |

---

## End-User Access Issues

| Error | Root Cause | Fix |
|---|---|---|
| SSO login failure | IAS Identity Federation not configured for corporate IdP | Configure Identity Federation in IAS; verify user attribute mapping |
| Joule icon not visible in SFSF | Joule permission not enabled in SFSF role | Admin Center → Manage Permission Roles → Permissions → Joule → enable Access to Joule; re-run SFSF IPS job |
| Joule icon not visible in S/4HC | Role not assigned or BCS sync pending | Assign `F9202_TRAN`; contact BCS team for manual sync |
| Joule icon not visible in Ariba | Formation not complete or user group missing | Verify formation is green; check Ariba user group assignments |
| Header size overflow for some users | Too many groups assigned per user in IAS | Reduce group assignments; configure IAS to use user info endpoint for group resolution |
| OIDC issuer error during S/4 authentication | OIDC issuer not HTTPS-compliant | Enable **Enforce compliant OIDC issuer** in CIS at the application level only (not globally) |

---

## Joule Work / Admin Issues

| Error | Root Cause | Fix |
|---|---|---|
| Joule Work missing File Upload or Web Search | Features not enabled by default | Enable in Joule Admin Center: `https://<joule-url>/admin` |
| Joule Work Desktop blocked on user machines | Proxy, firewall, or AppLocker policies | Whitelist the Joule Work app directory; adjust proxy settings |
| V10 Agentic Thinking not available | Wait for sometime to get it enabled | Enable Skill from Explore Skills  |

---

**Next:** [Add or Remove Systems Post-Setup](19_add-remove-systems.md)
