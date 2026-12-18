# Bank Patch & Vulnerability Management Runbook

A working runbook for patch and vulnerability management at regulated US financial institutions — severity-based SLAs, ring deployment and examiner-ready evidence.

## Severity-based SLAs

| Severity | Window | Scope |
|---|---|---|
| Critical (internet-facing, CISA KEV) | 72h emergency change | All exposed systems |
| High | 14 days | Internal production |
| Medium | Monthly patch window | Ring-deployed |
| Low | Quarterly review | Documented exceptions |

## Deployment rings (Windows/Linux)

1. **Ring 0** — lab/test, days 0-3: surfaces driver and app conflicts
2. **Ring 1** — non-critical production, day 7
3. **Ring 2** — general production, day 14, standard change window
4. **Ring 3** — core-adjacent/clustered, extended validation, pre-approved rollback

## Evidence pack (what examiners ask to see)

- Written policy + severity SLAs
- Exceptions register — every past-due item has documented risk acceptance
- 12 months of patch-compliance reports
- Committee minutes showing review

Maintained by [GP Tech](https://us.gp-tech.co.uk) — vulnerability & patch management consulting for US banks: https://us.gp-tech.co.uk/services/vulnerability-management-consulting/
