# Deferral delays, deadline decides
Dec 28, 2026 · The Endpoint Admin cheat sheet · LinkedIn held
Prompted by Ossama Hashim's deferral ≠ deadline post, Dec 27, 2026.

## Three clocks (Microsoft Learn verified Dec 28, 2026)
- **Deferral:** quality updates 0–30 days, feature updates 0–365 days from release. Offer date = release + deferral. Deferral alone just delays the argument.
- **Pause:** feature or quality updates paused up to 35 days from a start date, then auto-resumes. Track pause start dates so auto-resume isn't a mid-incident surprise.
- **Deadline + grace:** deadline specifies days after an update is offered before it must install; grace period is days between install and forced restart. Intune ring ranges: deadline 0–30 days, grace 0–7 days. Correction to Dec 27 outline: deadline starts at 0, not 2.

## Ring design
Pilot ring deferral 0, broad ring a few days' deferral, deadline doing the real enforcement on the broad ring. Expedite path named for zero-days instead of pausing everything and hoping.

## Maintenance windows
Maintenance windows control when actions begin, not which updates are offered — pair with rings, don't confuse them. See Elvis/Jayram Maintenance Windows discussion and WSUS-to-cloud sheet.

## Evidence
Ring assignment + deferral/deadline/grace settings exported in the change record; pause start dates tracked.

Cross-links: WSUS-to-cloud patching, Assignment filters, Patch Tuesday sheet.
CTA: I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me and tell me what's undocumented. Pricing on request.
Sources: https://learn.microsoft.com/en-us/windows/deployment/update/waas-wufb-csp-mdm
