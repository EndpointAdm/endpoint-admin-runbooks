# Conditional Access + Compliance Best Method — Dec 23, 2026

Status: DRAFT. Nothing posted, nothing added to blog. No advertised rates anywhere (Farhan, Dec 23, 2026): pricing on request, fixed scope quoted per project, tell me what's undocumented.

Companion to today's compliance sheet "Device shows noncompliant — check in this order" (states, check-in, per-setting, conflicts, custom frequency). This file does NOT repeat that sheet. It adds: (1) Conditional Access troubleshooting + design, (2) compliance policy design method.

---

## 1) BLOG-READY: Conditional Access troubleshooting cheat sheet

### User blocked by Conditional Access? Check in this order

Intune marks a device compliant or not. Conditional Access decides whether that mark, plus who/where/how they're signing in, gets them in. When a user is blocked, don't edit policies first. Read the sign-in that failed.

**1. Start in Entra sign-in logs, not the policy list.**
Entra admin center → Entra ID → Monitoring & health → Sign-in logs. Filter by user and time; if the user saw an error page, get the correlation ID and timestamp from More details and search that exact event. Open it and read, in this order:
- **Conditional Access tab** — every policy evaluated for that sign-in: Success / Failure / Not applied, and which grant or session controls were required. This names the blocking policy. Guessing from the policy list is how the wrong policy gets "fixed."
- **Report-only tab** — what report-only policies *would* have done (Success / Failure / User action required / Not applied). Your preview of the next lockout, free.
- **Device info** — device ID, join type, compliant yes/no as Entra saw it at sign-in. Compare with Intune. If Intune says compliant and the log says no, you're chasing a signal/timing problem, not a policy problem.
- **Location / IP, client app, resource** — the conditions as evaluated, not as the user describes them. Named locations match the public egress IP Entra sees, not the laptop's private address.

**2. Know how policies combine before you change one.**
- Assignments inside one policy are AND: user/group AND resource AND conditions must all match for the policy to trigger. A policy that shows Not applied usually failed one assignment — check exclusions first, then platform/client app/location conditions.
- Multiple triggered policies must **all** be satisfied. One policy requiring MFA and another requiring a compliant device means the user needs both. There is no "most lenient wins."
- A triggered **Block** ends it, whatever the other policies say.
- Inside one grant, multiple selected controls default to **Require all** (AND). "Compliant OR hybrid joined" only works if someone deliberately set Require one of the selected controls. Half the "but it's hybrid joined!" tickets are an AND that was meant to be an OR.

**3. Check the grant controls one at a time.**
- **Require MFA / authentication strength:** strength is stricter than plain MFA. Built-ins: MFA strength (any MFA combo), Passwordless MFA, Phishing-resistant MFA (Windows Hello for Business, FIDO2, multifactor CBA). A user doing SMS MFA against a phishing-resistant policy fails correctly — the log's Authentication details show the requirement. Fix is registering a qualifying method, not weakening the policy.
- **Require device to be marked as compliant:** Intune sends the compliance signal to Entra; CA only consumes it. Supported: Windows 10+, iOS, Android, macOS, Linux Ubuntu, Entra-registered + Intune-enrolled. If the device isn't enrolled, there is no compliant signal to satisfy — enrollment is the fix.
- **Require Entra hybrid joined:** Windows domain-joined devices only; Edge InPrivate doesn't count as hybrid joined. A cloud-only Entra-joined laptop will never satisfy this control — if your fleet went cloud-only and this control is still ANDed in, that's your block.
- **Approved client app / app protection policy:** check the actual client in the log. Browser vs desktop app vs mobile app are different evaluations. Note: approved client app grant is retiring in early March 2026 per Microsoft — plan migration to app protection policies.
- **Session controls** (sign-in frequency, persistent browser, app-enforced restrictions): these don't block the first sign-in, they shorten or constrain the session. "It worked this morning, now it prompts every hour" is sign-in frequency, not a grant failure. Default sign-in frequency is a rolling 90 days; anything tighter was set deliberately — find which policy.

**4. Conditions that quietly scope people in or out.**
- **Device platform / client apps:** a policy scoped to Windows + browser does nothing for the same user in Outlook mobile. Legacy clients (POP/IMAP/SMTP AUTH, old Office) can't do MFA at all — block-legacy-auth policies show up as client app = Other clients / legacy protocols in the log.
- **Location / named locations:** "trusted location" exclusions fail when VPN egress changes, IPv6 egress isn't in the named location, or the user is on a hotspot. Check the IP in the log against the named location ranges.
- **Guest / external users:** guests are a separate assignment type. An All users policy may or may not include guest types depending on how it was built — verify, don't assume. Cross-tenant trust settings decide whether home-tenant MFA / compliant-device / hybrid-joined claims satisfy your policy; by default they aren't trusted, so guests get challenged again in your tenant. Decide that deliberately per partner, not globally by accident.
- **Exclusions:** every exclusion is a hole with a name. Audit who is excluded and why; stale pilot exclusions are how "CA doesn't apply to the CFO" happens.

**5. Break-glass: verify before you need it.**
Microsoft's guidance: two or more emergency access accounts, cloud-only on the .onmicrosoft.com domain, not tied to an individual, permanent Global Administrator, distinct authentication mechanism, at least one excluded from all Conditional Access policies and from the same MFA mechanism as everyone else, sign-in/audit activity monitored with alerts to other admins. Test them on a schedule. An untested break-glass account is a hope, not a control — and if every admin is locked out by a bad policy, it's the only way back in.

**6. Tokens: why "I fixed it and they're still blocked / still in."**
Access tokens live about an hour; refresh tokens keep sessions alive. Changing a policy doesn't instantly kill existing sessions, and fixing compliance doesn't instantly grant access until re-evaluation. For CAE-capable services (Exchange, SharePoint, Teams) revocation is near real-time; elsewhere expect token lifetime lag. When you must force it: revoke the user's sessions (Entra ID → Users → user → Revoke sessions) — invalidates refresh tokens and browser cookies, forces full re-authentication. Use it for compromise/offboarding, not as a routine troubleshooting hammer, and know it doesn't apply to guests signing in through their home tenant.

### Scenarios

**Compliant device, still blocked.** Read the log's Device info first: does Entra see compliant = yes for *that* device ID? Common splits: user signed in on a second/unenrolled device; browser profile not picking up device identity; Intune compliant but signal not yet reflected; or the block isn't compliance at all — it's authentication strength, location, or a Block policy. The Conditional Access tab names which. Fix the named control only.

**MFA loop.** User completes MFA, gets prompted again, sometimes endlessly. Check: sign-in frequency set very short; authentication strength requiring a method the completed MFA doesn't satisfy; multiple policies with different strengths; persistent browser session set to Never on a shared-device policy; clock/PRT issues on hybrid devices (PRT refreshes on unlock/interactive sign-in). Compare Authentication details in consecutive log events — the requirement that keeps failing is written there.

**Legacy auth suddenly broken.** Usually a block-legacy policy enforced, or security defaults / a managed policy doing it. Filter sign-in logs: client app = Other clients, Conditional Access = Failure. Identify the actual client (scanner, old Outlook profile, IMAP app, SMTP AUTH service) before excluding anything. Excluding a user from legacy block reopens password-spray surface; move the workload to modern auth / OAuth SMTP instead.

**Guest/B2B blocked or over-challenged.** Confirm the policy actually targets guest/external user types, check cross-tenant trust for their home tenant (MFA/device claims), and remember guests can't satisfy your compliant-device control with a device enrolled in *their* tenant unless device-claim trust is configured. Scope guest policies to the apps guests need; don't copy internal device policies onto guests and act surprised.

### Best-method design

- **Report-only first, always.** New or changed policy goes to report-only, review sign-in logs / Policy impact / Insights workbook, then enforce. Microsoft's planning guidance suggests at least a week in report-only before enforcement. For a change to a live policy, duplicate it, test the duplicate in report-only, compare, then update the original.
- **Pilot ring before broad scope.** Small pilot group (include a test account that is not an admin), then expand. Never first-enforce on All users.
- **Persona-based policies.** Group policies by who: all users baseline (MFA, block legacy), admins (phishing-resistant strength, compliant/hybrid device), guests, service/workload identities (separate — they can't do interactive MFA), high-risk apps. Fewer, legible policies beat forty overlapping ones; tenant hard limit is 240 policies.
- **Naming convention that reads in a log.** Purpose + persona + scope, e.g. `CA-Admins-RequirePhishingResistantMFA-AllApps`, `CA-AllUsers-BlockLegacyAuth`. Encode owning team; keep an out-of-band registry of owner + intent + review date, since policies have no owner attribute.
- **All users / All cloud apps is a loaded gun.** Only with break-glass exclusions in place, report-only evidence reviewed, and a rollback plan (set to report-only/off — know who can do it if admins are locked out: break-glass).
- **Test accounts per persona.** Internal test user, admin test, guest test. Run What If for the scenario, then a real sign-in — What If simulates assignments, it doesn't replace an actual test.
- **Change log + rollback.** Every CA change: policy, changed, why, report-only evidence, enforced date, rollback step. Same discipline as Intune policy changes.

CTA: I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me on LinkedIn and tell me what's undocumented. Pricing on request.

Sources (Microsoft Learn): Plan a Conditional Access deployment; Conditional Access grant controls; Build Conditional Access policies (policy combination); Manage emergency access accounts; Conditional Access session lifetime / sign-in frequency; Cross-tenant access overview. Full URLs in accuracy note below.

---

## 2) BLOG-READY ADDENDUM: Compliance policy best method (design, not just troubleshooting)

Companion to "Device shows noncompliant — check in this order." That sheet is for the ticket in front of you. This is how to design compliance so fewer of those tickets exist.

**Separate policies by platform and purpose — one job each.**
Compliance policies are platform-specific by nature; keep them that way in design too. Baseline per platform (Windows, macOS, iOS, Android) with the non-negotiables: OS minimum, encryption, firewall/Defender or equivalent, password/PIN, jailbreak/root. Then separate, clearly named policies for stricter purposes (admin devices, finance, BYOD) instead of stacking exceptions into the baseline. If one policy does five jobs, every change risks all five and every failure report is a riddle.

**Assignment: groups decide who, filters refine which devices.**
- User groups: policy evaluates on all managed devices of those users — right for people-based rules (BYOD, executives).
- Device groups: applies regardless of who signs in — right for shared/kiosk/corporate-owned fleets.
- Assignment filters narrow within the group by device properties (ownership, manufacturer/model, OS version/edition, join type, category) and evaluate at check-in, so they're faster and more precise than building a dynamic group per slice. Use dynamic groups when you need cross-workload targeting (Conditional Access, licensing); filters for Intune-only device targeting.
- Avoid assigning the same device three overlapping compliance policies "just in case." Overall status is the worst result across all assigned policies, and same-setting conflicts resolve most-restrictive — overlapping policies manufacture noncompliance nobody designed.

**Pilot ring rollout, same as CA.**
New policy or tightened setting: pilot group first (IT + friendly users, every platform in scope), watch per-setting results for a full check-in cycle or two, fix the false failures, then expand in rings. Tightening an OS minimum the week before a deadline without a pilot is how helpdesk gets 400 tickets on Monday.

**Grace period + notifications + actions: design the sequence, not just the rule.**
Actions for noncompliance are a schedule, in 0.25-day increments, and the same action can repeat:
- Day 0: email + push notification with what failed and how to fix it (notification email goes to the profile email address, not the UPN — blank profile email = no notification; expected within 6 hours of marking).
- Grace window: Mark device noncompliant delayed (e.g. 3–7 days for OS updates, shorter for encryption/Defender off) so Conditional Access doesn't block before the user can remediate. In grace period = noncompliant but not yet enforced; know how many days are left before you troubleshoot.
- After grace: mark noncompliant → CA blocks. Later actions (remote lock, add to retire list) only where the risk justifies them; retire-list does nothing until an admin actually retires — it's a queue, not an action.
Write the sequence down per policy. "Grace period: yes" is not a design.

**Tenant-wide settings: decide them on purpose.**
Endpoint security → Device compliance → Compliance policy settings:
- **Mark devices with no compliance policy assigned as:** default is Compliant — meaning an unenrolled-policy device passes a compliant-device CA gate. If CA requires compliant devices, set this to **Not compliant** once every in-scope device actually has a policy, or your gate has a hole exactly where your assignment gaps are. Sequence it: assign policies everywhere first, verify coverage, then flip.
- **Compliance status validity period:** default 30 days, configurable 1–120. Device that doesn't successfully report within the window is treated noncompliant. Shorter = fresher signal, more false blocks for people on leave / devices in drawers. Pick based on your fleet's real check-in behaviour, and document why.

**Custom compliance script governance.**
One discovery script per policy, one policy per script; JSON defines settings + compliant values + remediation strings users see in Company Portal. Govern it like code:
- Version the script + JSON together; peer-review changes; test on pilot devices before broad assignment.
- Keep output small and single-line compressed JSON (Windows: `return $hash | ConvertTo-Json -Compress` last line); oversized output truncates and errors (65009). Know the codes: 65007 script failure, 65008 setting missing in result, 65009 invalid JSON/output, 65010 invalid datatype for the discovered setting.
- Mind the clock: Windows discovery runs on the IME cycle (historically every 8 hours; 2611 added configurable evaluation frequency 15 min–8 h for Windows — only helps if set). Don't promise users a 15-minute turnaround your settings don't deliver.
- Remediation strings are user-facing documentation: say what failed and the exact fix, with a MoreInfoURL to your runbook. A custom rule with "contact IT" as remediation is a ticket generator.

**Conflict avoidance.**
One setting, one owning policy. Keep a simple matrix: setting → policy → scope. Before adding a setting, check the matrix; before assigning a policy to a new group, check what that group already receives. Most-restrictive-wins means the strictest forgotten policy is the one failing devices — audit assignments quarterly, especially pilot leftovers and executive exceptions.

**Change log + rollback.**
Same fields as any policy change: Policy / Changed / Why / Assigned to / Checked (pilot evidence) / Rollback. Rollback for compliance is usually reassigning the prior policy version or extending grace — decide it before enforcement, not during the outage. Keep prior policy versions unassigned rather than deleted until the new one is proven.

**Metrics to watch.**
- % compliant by platform, trend not snapshot; sudden drops = your change or a vendor update, find which.
- Top failing settings (per-setting report) — that's your next runbook or your next configuration profile fix. Compliance detects; configuration/remediation fixes. If the same setting fails fleet-wide, enforce it with a configuration profile instead of just marking devices red.
- In-grace-period count and age — grace that never resolves is policy debt.
- Not evaluated aging — devices stuck there are enrollment/check-in problems wearing a compliance costume.
- Devices with no policy assigned (before/after flipping the tenant default).
- Notification delivery failures (blank profile emails).
Review monthly; put the numbers in the change log so tightening decisions have evidence.

**Decision tree (summary — full check order in the companion sheet).**
Blocked user → CA sign-in log names the policy/control → if control = compliant device → Intune per-setting results for that device → state? Not evaluated = check-in/assignment; Error = evaluation failure, 7-day flip risk; In grace = days left + failing setting; Not compliant = worst policy wins, find the strictest assigned policy → fix setting or assignment → sync → re-evaluate → still blocked with compliant signal in log = back to CA tab, it's a different control.

CTA: I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me on LinkedIn and tell me what's undocumented. Pricing on request.

Sources (Microsoft Learn): Device compliance policies overview; Actions for noncompliance; Custom compliance settings + discovery scripts; Assignment filters / groups-and-filters assignment; Create compliance policies (licensing: Intune + Entra ID P1/P2 for CA). Full URLs in accuracy note below.

---

## 3) LinkedIn draft — Conditional Access (HOLD for tomorrow Dec 24; three posts already today Dec 23 — stacking)

User blocked. Helpdesk says "Conditional Access." Someone opens the policy list and starts editing.

Don't. Open the sign-in log.

The Conditional Access tab on that one failed sign-in names the exact policy and control that blocked them. Everything else is guessing — and guessing is how the wrong policy gets "fixed" while the real one keeps blocking.

Three things that tab teaches you fast:

Policies stack. One requires MFA, another requires a compliant device — the user needs both. There's no most-lenient-wins.

AND vs OR hides in the grant. "Compliant or hybrid joined" only works if someone set Require one of the selected controls. Default is all of them. A cloud-only laptop will never satisfy hybrid joined, no matter how compliant it is.

Intune marks. Conditional Access blocks. If Intune says compliant and the log's device info says otherwise, you're chasing a signal problem, not a policy problem. If the log shows compliant and they're still blocked, it was never compliance — it's authentication strength, location, or a Block policy, and the tab says which.

And before any of it: are your break-glass accounts excluded, monitored, and actually tested? Two emergency accounts, cloud-only, at least one excluded from every CA policy. The day every admin is locked out is the wrong day to find out.

Report-only first. Pilot ring second. All users last.

Full check order is on The Endpoint Admin. I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me and tell me what's undocumented. Pricing on request.

What's your most common CA block — compliant device, authentication strength, or a policy nobody remembers assigning?

#MicrosoftEntraID #ConditionalAccess #MicrosoftIntune #EndpointManagement

First comment (no rates):
Full Conditional Access troubleshooting cheat sheet on The Endpoint Admin: https://muse.ai/s/the-endpoint-admin-sxa7d4xmqxiuxlk/9k4ay6vBbqiXbrZhuCLQlQObj12khUA6NxBhDLlQHO8 — I write runbooks and SOPs like this for teams: Intune/Autopilot/Entra ID/Microsoft 365, fixed scope quoted per project. Tell me what's undocumented. Pricing on request.

---

## Accuracy note / sources (verified Dec 23, 2026, Microsoft Learn)

- CA policy combination: assignments AND; all triggered policies must be satisfied; Block stops enforcement; grant controls default Require all, optional Require one. Source: Build Conditional Access policies / Grant controls.
  - https://learn.microsoft.com/fi-fi/entra/identity/conditional-access/concept-conditional-access-policies (locale variant returned by search; en-us equivalent concept-conditional-access-policies)
  - Grant controls incl. compliant-device supported platforms, hybrid-joined limits, approved client app retiring early March 2026, authentication strengths: https://learn.microsoft.com/el-gr/entra/identity/conditional-access/concept-conditional-access-grant (locale variant returned)
- Report-only evaluation, sign-in log Conditional Access + Report-only tabs, What If, Insights workbook, naming/ownership, 240-policy tenant limit, report-only at least a week (planning guidance tip), test user not admin: Plan a Conditional Access deployment. https://learn.microsoft.com/sl-si/entra/identity/conditional-access/plan-conditional-access (locale variant returned)
- Emergency access: two or more, cloud-only .onmicrosoft.com, not individual-tied, permanent Global Admin, distinct auth mechanism, at least one excluded from all CA + different MFA mechanism, monitor/alert: training module + risk-policy exclusion guidance. https://learn.microsoft.com/en-us/training/modules/plan-implement-privileged-access/9-create-manage-emergency-access-accounts
- Session/token: sign-in frequency default rolling 90 days, CAE near-real-time for capable services, revoke sessions invalidates refresh tokens/cookies, access tokens ~1h, revoke doesn't apply to guests via home tenant: https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-session-lifetime ; https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-contain-recover
- Legacy auth definition (non-modern clients, POP/IMAP/SMTP, no MFA support): https://learn.microsoft.com/lt-lt/entra/fundamentals/security-defaults (locale variant returned)
- Cross-tenant trust: MFA/compliant/hybrid claims not trusted by default; trust settings per org: https://learn.microsoft.com/nb-no/entra/external-id/cross-tenant-access-overview (locale variant returned)
- Compliance tenant settings: no-policy default Compliant, validity default 30 days (1–120): https://learn.microsoft.com/en-us/intune/device-security/compliance/overview
- Actions for noncompliance: mark default 0 days, 0.25-day increments, email to profile address not UPN, expected within 6h, retire list requires admin action, push notification: https://learn.microsoft.com/en-us/intune/intune-service/protect/actions-for-noncompliance
- Custom compliance: one script per policy / one policy per script, JSON + remediation strings, Windows PowerShell compressed single-line output, IME 8h cycle, push can't trigger on demand, error codes 65007 script failure / 65008 setting missing / 65009 invalid JSON / 65010 invalid datatype, verified on Learn custom-settings page Dec 23: https://learn.microsoft.com/en-us/intune/device-security/compliance/custom-settings ; https://learn.microsoft.com/en-us/intune/device-security/compliance/create-custom-script ; https://learn.microsoft.com/en-us/intune/device-security/compliance/create-policy
- Groups vs filters assignment, filter evaluation at check-in, dynamic groups for cross-workload: https://learn.microsoft.com/en-us/intune/intune/fundamentals/filters ; training module assign-compliance-policies-groups-filters.
- Licensing: CA requires Entra ID P1/P2 (session lifetime + create-policy extracts).
- Locale-variant URLs above are exactly as returned by search Dec 23; swap to en-us equivalents at publish time and re-verify.
