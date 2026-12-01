# Cost and Cleanup

I only use free tiers. This page is the checklist that keeps it that way.

## Terms to re-check before each trial

Last verified: Nov 26, 2026. Terms change, so I check the current Microsoft pages again on the day I start.

- Sentinel free trial: length, daily data allowance, what happens after it ends
- Entra ID P1/P2 trial: length, and where it starts in the admin center
- Which features need P1/P2 (conditional access, exporting sign-in logs)
- Sentinel's move from the Azure portal to the Defender portal (announced end date March 31, 2027)

## Open questions

- Azure free account terms for Thailand: not verified
- Whether trial licenses must be assigned to each test user: not verified

I'll answer both here once I've confirmed them.

## While the trials run

- Take screenshots at the end of every session
- Save query results as text or CSV in `evidence/`
- Keep notes current, because premium features stop working after the trial

## Before committing evidence

- Blur or crop tenant IDs, subscription IDs, and real email addresses
- Use test accounts only

## At the end

- Delete the whole resource group. Removing Sentinel alone does not delete the Log Analytics workspace.
- Check the Azure portal for leftover resources
- Check that no paid license or subscription is attached
