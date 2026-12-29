# Identity attacks — LinkedIn post draft (Dec 16, 2026)

Image: Identity-Attacks-Entra-Cheat-Sheet.png (same folder)

## Post text
Most identity attacks don't look like attacks from the admin side. They look like a user tapping Approve to make the prompts stop, or granting an app access because the prompt looked normal.

These are the six I check for in Entra ID, what each one looks like, and the first place I look:

MFA bombing, token theft, consent phishing, device code phishing, password spraying, credential stuffing.

The pattern in all of them: the password is often the least interesting part. Sessions, consent grants, and sign-in logs tell the real story.

Which one have you actually run into?

#EntraID #Microsoft365 #Identity #ConditionalAccess #EndpointManagement

## Notes
- Framed from the admin side; no senior cyber / SOC / incident-response claim.
- Inspired by an Excellog.Biz "25 Cyber Attacks" chart Farhan shared Dec 16, 2026; this version covers only the identity column, in Farhan's Entra lane.
- Status: draft, not posted. Farhan chose Dec 16, 2026 to hold it for Thu, Dec 17, 2026; reminder set for that morning. He approves before anything posts.
