# Runbook Ready #4 — Autopilot enrollment failure note (DRAFT, awaiting Farhan's approval)

Prepared Fri, Dec 25, 2026. Next template from the bank in SERIES.md (#3, Autopilot enrollment failure note). Used in the last month: #1 5-line ticket note (posted Dec 16), #2 bulk onboarding checklist (posted Dec 18), #3 Intune policy change log entry (posted Dec 22) — no repeat.
Slot check: no cheat-sheet post is going up today (the Dec 24 WSUS-to-cloud and Copilot prompts sheets are on the blog, LinkedIn held), so no stacking. It is Christmas Day, though — recommend holding this to the next slot, Tue, Dec 29, 2026, for reach, unless Farhan wants it up today.
Status: draft only. Farhan approves before posting, and before it goes on The Endpoint Admin. Do NOT post without approval.
Rates note: the scheduled instruction still carried the Dec 17 direct-rates line. Superseded Dec 23, 2026 — no advertised rates anywhere, pricing on request — so the offer line below names the service and fixed scope with no numbers.

## Post text

Runbook Ready — the Autopilot enrollment failure note

I'll be honest: I hate writing up an enrollment failure after the device finally gets through. By then I just want to hand it over and forget the two hours it ate.

But the next device usually fails the same way, and "it worked eventually" helps nobody. So here's the note I paste in before I close the ticket. Copy it, fill the brackets:

Device: [model / serial, new or reset]
Profile: [Autopilot profile assigned, group tag if you use them]
Failed at: [device preparation / device setup / account setup — the exact phase]
Error: [code and message, copied word for word, not paraphrased]
Network: [wired / Wi-Fi, and whether it changed mid-enrollment]
Checked: [hardware hash registered, profile assigned, required apps/policies in scope]
Changed: [the one thing you actually changed before retrying]
Retry: [got through / failed again at the same phase, and when]
What's left: [nothing, or the follow-up and who owns it]

Those fields and no more, because phase + exact error + the one change is what tells the next admin whether they're looking at the same failure or a new one. Everything else is noise I used to write down and never read again.

I write these for teams — Intune/Autopilot/Entra ID/Microsoft 365 runbooks and SOPs, fixed scope per project, pricing on request. Tell me what's undocumented and message me here.

What's on your enrollment failure note that I missed — or are you still in the "reset it and hope" camp like I was?

#MicrosoftIntune #EndpointManagement #ITDocumentation #Autopilot

## Notes
- Peer voice, self-deprecating, no lecturing. No senior cyber/SOC claim, no legal/judgment mention, no design claim, no invented employers.
- Offer line: direct about the service, no advertised rates (Farhan, Dec 23, 2026, superseding Dec 17).
- Site check Dec 25: most recent posted Runbook Ready is #3, Intune policy change log entry, posted Dec 22, 2026 — https://www.linkedin.com/feed/update/urn:li:activity:7541228495654330368/ — already added to the edited The Endpoint Admin blog that day. Public link still shows an earlier version (artifact status, Dec 25); it needs Farhan's Sync updates tap before the public copy can be verified. Today's unapproved draft was not added to the site.
- Previous Runbook Ready: #3, Intune policy change log entry, posted Tue, Dec 22, 2026.
