# Entra ID + Sentinel Identity Security Lab

**Status:** Planned. Phase 1 starts December 2026.

**Edited with AI assistance.**

I set up identity controls in Microsoft Entra ID, send the sign-in logs to Microsoft Sentinel, and write three KQL detections mapped to MITRE ATT&CK. I'm targeting SOC Tier 1 and junior IAM roles, and this lab covers both: building the controls, then detecting abuse of them.

Free tiers and time-limited trials only. Premium features expire with the trials, so every phase keeps screenshots and saved query results in `evidence/`.

---

## Phases

| Phase | What | Write-up | Status |
|---|---|---|---|
| 1 | Tenant, users, groups, roles | [01-tenant-users-groups-roles.md](docs/01-tenant-users-groups-roles.md) | Not started |
| 2 | MFA and conditional access | [02-mfa-conditional-access.md](docs/02-mfa-conditional-access.md) | Not started |
| 3 | Sign-in logs into Sentinel | [03-signin-logs-to-sentinel.md](docs/03-signin-logs-to-sentinel.md) | Not started |
| 4 | Three KQL detections | [04-detections.md](docs/04-detections.md) | Not started |

## Detections

| Detection | Query | ATT&CK (draft) |
|---|---|---|
| Repeated failed sign-ins | [failed-signins.kql](detections/failed-signins.kql) | T1110 Brute Force |
| Sign-in from a new country | [new-country-signin.kql](detections/new-country-signin.kql) | T1078.004 Valid Accounts: Cloud Accounts |
| Privileged role assignment | [privileged-role-assignment.kql](detections/privileged-role-assignment.kql) | T1098.003 Account Manipulation: Additional Cloud Roles |

The mappings are drafts. I confirm them against the ATT&CK site in Phase 4.

---

## Repo Layout

```
entra-identity-security-lab/
├── README.md
├── docs/
│   ├── 00-cost-and-cleanup.md
│   ├── 01-tenant-users-groups-roles.md
│   ├── 02-mfa-conditional-access.md
│   ├── 03-signin-logs-to-sentinel.md
│   └── 04-detections.md
├── detections/
│   ├── failed-signins.kql
│   ├── new-country-signin.kql
│   └── privileged-role-assignment.kql
└── evidence/
    └── screenshots/
```

Each phase write-up is short: what I did, why, what went wrong, and a learning-notes section for the harder concepts. Cost and cleanup rules are in [00-cost-and-cleanup.md](docs/00-cost-and-cleanup.md).

---

**Supawat H. (uriel0byte)**
[LinkedIn](https://www.linkedin.com/in/supawat-h-145371392) · [YouTube](https://www.youtube.com/@urielbyte)
