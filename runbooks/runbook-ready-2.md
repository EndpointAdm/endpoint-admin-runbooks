# Runbook Ready #2 — Bulk onboarding checklist (DRAFT, awaiting Farhan's approval)

Prepared Fri, Dec 18, 2026. Based on `bulk-onboarding-checklist-draft.md` (Dec 17, 2026, after Jayram Dhawal's Day-17 bulk CSV import thread) — not re-drafted from scratch, updated with the direct offer line (Farhan, Dec 17, 2026) and series hashtags.
Recommendation: slide to the next Runbook Ready slot (Tue, Dec 22, 2026) instead of stacking on Fri, Dec 18, which already has the Identity Attacks cheat sheet.
Status: draft only. Farhan approves before posting, and before it goes on The Endpoint Admin. Do NOT post without approval.

## Post text

Runbook Ready — the bulk onboarding checklist

I'll be honest: I hate writing up the onboarding order after the fact, usually when 25 new starters are already waiting on accounts. So I keep the checklist written before Monday hits.

25 new starters on a Monday is where CSV bulk import earns its keep. It's also where it bites you, if nobody wrote down the order things happen in.

Here's the checklist I keep next to it. Copy it, fill the brackets:

Source of truth: [AD on-prem / Entra ID cloud-only / HR system]
Create in: [AD first, then sync / Entra ID directly]
Naming + UPN checked against: [existing users, duplicates, leavers]
Attributes set before licensing: [department, manager, location, job title]
Groups: [dynamic by department / assigned by role]
License: [group-based / direct, and which SKU]
Device ready: [Autopilot profile, compliance policy, apps assigned]
First sign-in verified: [MFA registered, mailbox provisioned, Teams/OneDrive up]
Handover: [temp password route, manager notified, start date]

Those fields, in that order, because source-of-truth and attributes have to be right before licensing and groups can do their job — the rest is just proving the first sign-in actually works.

Two things worth knowing beyond CSV, for anyone doing this every week: HR-driven provisioning (Workday/SAP feeding Entra ID, so the account creates itself) and group-based licensing with dynamic groups, so the department attribute alone drives license + policy.

And the hybrid trap: bulk CSV in Entra ID creates cloud-only accounts. If AD is still your source, create on-prem first and let it sync up, or you'll be reconciling two identities later.

CSV is fine for 25 once. The checklist is for 25 every Monday.

I write these for teams: Intune/Autopilot/Entra ID/Microsoft 365 runbooks and SOPs, fixed scope, quoted per project — pricing on request. Message me here.

What's on your onboarding checklist that I missed?

#MicrosoftIntune #EndpointManagement #ITDocumentation #EntraID #Microsoft365

## Notes
- Peer voice, awareness only on HR-driven/group-based licensing; no claim Farhan has run Workday/SAP provisioning personally, framed as "worth knowing about."
- Direct offer line included per Farhan, Dec 17, 2026 ("I've been asking you for direct").
- No senior cyber/SOC claim, no legal/judgment mention, no design claim, no invented employers.
- Previous Runbook Ready: #1, the 5-line ticket note, posted Wed, Dec 16, 2026 — https://www.linkedin.com/feed/update/urn:li:activity:7538998600043970560/
