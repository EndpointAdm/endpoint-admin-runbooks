# Assignment filters: assigned doesn't mean applied
Dec 28, 2026 · The Endpoint Admin cheat sheet · LinkedIn held
Prompted by Ossama Hashim's assignment-filters post, Dec 26, 2026.

Assignment filters refine app/policy targeting by device and app properties (Microsoft Learn). A filter sits on top of a group assignment, include or exclude. The failure mode is silent: the policy looks assigned and does nothing.

## Filter vs group
Filter follows device properties at evaluation; group is maintained membership. If the property is wrong or empty, the filter matches nothing — no error surfaces.

## The silent no-match
- `deviceCategory` never populated → matches nothing. Category is a string you define; enter full value with -eq/-ne/-in/-notIn, partial with -startswith/-contains/-notcontains (Learn).
- Wrong version string → nothing. Note: `osVersion` is deprecated; use `operatingSystemVersion` (Learn).
- `enrollmentProfileName` spelling: string set at enrollment, matching Autopilot/ADE/Google profile name — copy it exactly from Devices > Enroll devices (Learn).
- `cpuArchitecture`: enrollment scenarios don't currently support this property (Learn, no ETA) — don't build enrollment-time targeting on it.
- `deviceOwnership` flips (Personal/Corporate/unknown) quietly move devices in or out.

## Test discipline
One known device first. Preview matching devices, assign to test scope, confirm the policy/app actually lands on that device, check per-device assignment status. Only then broaden.

## Evidence
Export/screenshot the filter rule + test-device result into the change record.

Cross-links: Win32 cheat sheet, Compliance troubleshooting, Update rings sheet.
CTA: I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me and tell me what's undocumented. Pricing on request.
Sources: https://learn.microsoft.com/da-dk/intune/fundamentals/filters/ref-device-properties (Microsoft Learn assignment filter properties reference; use en-us equivalent in site links if builder verifies)
