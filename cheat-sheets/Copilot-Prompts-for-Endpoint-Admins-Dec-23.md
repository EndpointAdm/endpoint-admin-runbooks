# Copilot prompts for endpoint admins — governance first, then the prompts

**The Endpoint Admin cheat sheet · Dec 23, 2026 · Farhan Qasim**

Prompt inspiration: Nick Palomba's post on structured Microsoft Copilot prompts — start with small, repetitive tasks, be specific about objective/audience/output, and review generated output before using it: https://lnkd.in/p/gk7kQTXa

This sheet does not copy his 22 prompts. It takes the same idea into endpoint work — Intune, Entra ID, Microsoft 365 — where the first question is not "what do I ask?" but "what is Copilot allowed to see, and who checked the answer?"

> Naming note, Dec 2026: Microsoft Learn now calls the licensed product **Microsoft Copilot** (formerly Microsoft 365 Copilot) and the chat experience **Microsoft Copilot Chat** (formerly Microsoft 365 Copilot Chat). This sheet uses the current names, with the old names once for recognition.

---

## 1. Governance first — before the first prompt

Copilot does not bypass permissions. It only summarizes or references content the signed-in user is already authorized to access. That is the good news and the problem: years of SharePoint oversharing become easy to find in one prompt. Fix access before you scale licenses.

### Check in this order

**1. Licensing and eligibility — verify current terms, do not work from memory**
- Microsoft Copilot is available with Microsoft 365 E7 or as an add-on for eligible commercial, US Government, and education Microsoft 365 plans.
- Microsoft Learn currently states you can also purchase Microsoft 365 Copilot without a qualifying Microsoft 365 subscription — but the experiences each user gets still depend on the Microsoft 365 apps and services they are licensed for. Buying Copilot does not unlock Copilot inside an app the user has no license for.
- Microsoft Copilot Chat does not require a Microsoft Copilot license for eligible users. Licensed Copilot capabilities do.
- Licensing availability and product terms change. Confirm eligibility in the Microsoft Product Terms and current Copilot pricing/plans page before purchase or assignment. No price is quoted here on purpose — check your agreement.
- Per user, plan on: a Microsoft Entra ID work/school account; an Exchange Online primary mailbox for mailbox-grounded experiences (email, calendar, meetings — Copilot is not available in group mailboxes); supported Microsoft 365 apps/services for the experiences you intend to use; OneDrive for features that require it; and network access that meets Microsoft's Copilot requirements, including the current Copilot app endpoint. Check the requirements page for your tenant type before rollout.

**2. Identity and device gate — Conditional Access + Intune**
- Put Copilot users behind the same Conditional Access you trust for Microsoft 365: MFA or authentication strength, and — where your risk model requires it — require a device marked compliant by Intune, or require an Intune app protection policy for mobile/BYOD access to Office 365 apps.
- Intune marks. Conditional Access blocks. A compliant-device grant only works if compliance policies exist, devices are Entra-registered and Intune-enrolled, and check-in is current. Edge InPrivate on Windows counts as noncompliant for that control.
- For mobile, decide managed vs unmanaged on purpose: enrolled + compliant for corporate devices; app protection (MAM) for BYOD access to Teams/Outlook/Office/Copilot apps where supported. Verify the current protected-apps list for the exact Copilot app on iOS/Android before promising coverage.
- Exclude and protect break-glass/emergency access accounts from CA lockout paths, monitor them, and test them. Copilot rollout is not the day to discover every admin is blocked.
- Roll CA changes report-only first, pilot ring second, broad assignment last.

**3. Data gate — Purview labels, DLP, retention**
- Copilot honors Microsoft Purview sensitivity labels and encryption when grounding and generating. Encrypted content needs both VIEW and EXTRACT rights for Copilot to summarize/return it; VIEW without EXTRACT means link-only, and no Copilot use while that content is open in the app.
- Known limits to write into your guidance: Copilot/agents cannot access unopened SharePoint/OneDrive documents labeled and encrypted with user-defined permissions (narrow exceptions apply); Double Key Encryption content is not accessible; Teams meetings/chats sensitivity labels are not currently recognized by Copilot/agents.
- Use Purview DLP for Copilot where sensitive labeled files/emails must not be summarized by Copilot. Note the behavior: Copilot can still return a link so the user can open the item outside Copilot. DLP here limits summarization, not the user's underlying access.
- New content created from labeled items can inherit the highest-priority label where label inheritance is supported. Teach users to check the label on Copilot output before sharing.
- Retention/audit: Purview Audit logs Copilot interactions (who, when, where, which resources were accessed — not prompt/response text). Prompt/response text is discoverable through eDiscovery / DSPM for AI paths, with interaction data stored across Exchange Online, SharePoint, OneDrive, and SharePoint Embedded depending on surface. Set retention deliberately; do not assume chat means ephemeral.

**4. Oversharing gate — SharePoint/OneDrive permission trimming**
- If content is overshared, Copilot can surface it to anyone who has access. Before broad rollout: find sites shared with "Everyone," "Everyone except external users," anyone-links, stale group membership, ownerless/inactive sites, and broken inheritance — prioritize HR, legal, finance, and project sites.
- Interim controls while you remediate: Restricted Content Discovery to limit which SharePoint sites appear in Copilot and organization-wide search; restricted access control to limit a site/OneDrive to a specific group; site access reviews and inactive-site policies in SharePoint Advanced Management.
- Then fix the underlying permissions and ownership. Interim discovery controls are a pilot guardrail, not a substitute for permission trimming.
- Re-check after remediation with test users in different personas. "Copilot didn't show it to an admin" proves nothing about what a standard user can surface.

**5. Web grounding and admin controls — decide, don't inherit a default**
- Web search in Microsoft Copilot / Copilot Chat is optional and admin-controllable. The primary control is the **Allow web search in Copilot** policy in Cloud Policy service for Microsoft 365, with three states: enabled in both; disabled in both; or disabled in Copilot Work mode while enabled in Web mode and Copilot Chat.
- If no policy is configured, web search is available in both, unless optional connected experiences in Office are disabled — a broader switch with wider impact. Decide explicitly per user group, especially for regulated, legal, or incident-response populations.
- If admins enable web search, users can still turn it off with the Web content toggle where available. If admins disable it, users cannot turn it back on.
- Write the rule for admins plainly: web-grounded answers are for public research, never a source for tenant state, compliance state, or a Microsoft support position. Cite Microsoft Learn for product behavior, and verify dates/preview-vs-GA/licensing there.

**6. Human review — the non-negotiable**
- Every prompt below ends with a review check. Copilot output is a draft, never compliance evidence, security evidence, an audit record, or approval to change a policy.
- Numbers, device counts, dates, owners, and deadlines must be re-checked against the source system (Intune, Entra sign-in logs, Defender, ticketing system) before they go to leadership, a user, or a change record.
- Do not paste secrets, recovery keys, passwords, tokens, or unredacted sensitive personal data into prompts. Use placeholders and attach/link governed source content instead.
- If Copilot cannot see the source, it may still produce fluent text. Require citations/links back to source items where the surface supports them, and treat uncited factual claims as unverified.

---

## 2. Three different Copilots — do not conflate them

| Experience | What it is | Licensing shape | Endpoint use |
|---|---|---|---|
| **Microsoft Copilot** (formerly Microsoft 365 Copilot) + **Microsoft Copilot Chat** | Productivity Copilot in Word, Excel, Outlook, Teams, PowerPoint, and chat. Grounds in content the user can access. | Copilot license for licensed capabilities (E7 included or add-on / eligible plans; verify current terms). Copilot Chat: no Copilot license required for eligible users. App licenses still gate app experiences. | This sheet: incident summaries, export summaries, rollout comms, runbook drafts, ticket/change notes. |
| **Copilot in Intune** (Security Copilot embedded in Intune admin center) | Admin-focused prompts over Intune/Windows 365 data: data exploration, policy/setting help, device troubleshooting, EPM request analysis. Honors Intune RBAC and scope tags. | Included with Microsoft Security Copilot; consumes Security Copilot compute units (SCUs). No separate Intune-specific license for Copilot in Intune per Learn. Security Copilot must be configured; Intune plug-in enabled. | Ask Intune questions in context. Still verify before acting; RBAC/scope still bound what an admin can see. |
| **Security Copilot agents in Intune** | Specialized agents in the Intune admin center. | Security Copilot + SCU capacity, plus agent-specific prerequisites. | See status below — only one agent remains, in preview. |

### Intune agent status — re-verified Dec 23, 2026

- **Vulnerability Remediation Agent — public preview, the only remaining Intune agent.** Uses Microsoft Defender Vulnerability Management data to identify/prioritize CVEs on managed devices (Windows and apps in Intune), with step-by-step Intune remediation guidance. Public cloud only. Prerequisites include Security Copilot/SCU capacity and required plug-ins/permissions; setup creates an Entra agentic identity/user, runs stay disabled until required permissions are delegated and the Run Readiness Check passes. Preview limits matter: it does not support scope tags in public preview, and agent-reported data may be visible to Intune admins outside their assigned roles/scope — govern who can open it accordingly. An admin must manually start it; after start there is no stop/pause option. It suggests; an admin deploys through normal Intune rings/approvals.
- **Device Offboarding Agent — retired.** Setup blocked from Apr 30, 2026; removed / no longer available starting Jun 1, 2026.
- **Policy Configuration Agent and Change Review Agent — retired.** No longer available in the Intune admin center starting Aug 31, 2026.
- Do not build runbooks, budgets, or interview answers on the three retired agents. Older decks still describe them. If a process depended on one, move it back to documented Intune lifecycle/remediation options and say so in the change log.

---

## 3. Endpoint-admin prompts by workflow

Use placeholders. Replace every bracket before sending. Keep source content in governed locations; link/attach it rather than pasting sensitive data. Each prompt asks for unknowns explicitly — that line is doing real work.

### A. Teams — incident summary and action list

Use after an incident/project meeting, with transcript/recording access you are authorized to use.

> Summarize this meeting for an endpoint operations handover. Audience: [on-call admins / service desk leads]. Output exactly: 1) Incident or project in one sentence. 2) Decisions made, with who decided. 3) Action list as a table: action, owner, due date/time, system of record [ticket/change ID]. 4) Risks and blockers. 5) Unknowns — anything discussed but not decided, and anything you could not hear or attribute. Do not invent owners, dates, device counts, or root cause. If a name or date is unclear, write "unconfirmed" instead of guessing. Keep it under [300] words.

**Review check:** Every owner/due date confirmed with that owner before assignment. Root cause wording matches the ticket, not the meeting's speculation. No customer/user personal data beyond what the handover audience needs.

### B. Excel — compliance / device export summary

Use on an Intune compliance or device export you exported yourself. Copilot summarizes; Intune remains the source of truth.

> Analyze this device compliance export as of [export date/time and time zone]. Columns are: [list key columns]. Output: 1) Total devices and counts by compliance state, with percentages. 2) Top five failure reasons/settings by device count. 3) Breakdown by [platform / ownership / department / OS version]. 4) Stale check-ins: count not checked in within [7/14/30] days. 5) A short "check first" list ordered by likely user impact. Show the formula or filter logic you used for each count so I can reproduce it. Flag blank, duplicate, or inconsistent values instead of silently excluding them. Do not recommend policy changes; separate observed facts from suggestions.

**Review check:** Reproduce at least the headline counts with filters/pivot before reporting. Confirm export scope (all devices vs filtered view), export time, and whether grace-period devices are counted as noncompliant in your reporting definition. Never send the summary as compliance evidence without the underlying export/report link.

### C. Outlook — rollout, compliance grace, and lost-device comms

Three variants. Keep user mail short, one action, one deadline, one help path.

**Autopilot / enrollment rollout**
> Draft an email to [audience] about [new laptop enrollment / Autopilot reset / device refresh] happening [dates]. Tone: calm, plain English, no jargon. Include only these facts: [what user receives/does, expected time, what to back up, sign-in/MFA expectation, what happens to the old device, deadline, help contact/link]. Structure: subject line, one-sentence purpose, numbered steps, "if something goes wrong" line, deadline reminder. Do not promise a completion time, data migration, or app availability that is not in the facts above. Flag any fact you needed but I did not provide.

**Compliance grace-period notice**
> Draft a notice to users whose devices are in a compliance grace period. Facts: reason category is [OS version / encryption / Defender / other — no device-specific data], grace ends [date/time], after that [access effect, exactly as approved], user action is [restart / connect to network / run Company Portal check / contact help desk], help link [link]. Tone: firm but not threatening. Do not say a device is compromised or unsafe unless that is in the facts. Include a short FAQ: why am I getting this, what do I do, what if I already fixed it, who do I contact. Flag anything you assumed.

**Remote Lock / lost-device steps** — internal or user-facing only as your procedure allows. Note: Remote Lock for Windows in Intune was documented as preview/Insider-only in Dec 2026 guidance on this site; verify current status before writing user comms that assume production availability.
> Draft [internal help-desk steps / a user message] for a reported lost Windows device. Approved procedure facts: [report path, identity verification step, lock/retire/wipe order, who approves wipe, exception path if device is recovered, ticket fields to record]. Include the caveat that lock/wipe actions require the device to check in, so an offline device may not receive them until it reconnects. Do not add steps, tools, or timelines not in the approved facts. End with a checklist the agent must complete in the ticket.

**Review check:** Dates/times/time zones, access-effect wording, and help links verified by a human. Legal/HR/security approval where your procedure requires it. No individual device/user details in a bulk template.

### D. Word — runbook first draft from fix notes

This is where Copilot earns its keep for documentation — and where unreviewed output does the most damage. Draft, then test.

> Turn these rough fix notes into a runbook first draft. Title: [problem in user/admin language]. Audience: [help desk / endpoint admins]. Use only the notes and linked sources below; if a step, prerequisite, permission, or rollback is missing, write "TO VERIFY" rather than inventing it. Structure: Purpose, Scope (platforms/versions), Prerequisites and permissions, Symptoms, Check in this order (numbered, one action per step, expected result after each step), Fix, Verify the fix, Rollback, Escalate when, Change log (date, author, reviewer, version). Call out preview features, licensing requirements, and anything that needs a reboot, sync, or check-in before it takes effect. Notes: [paste/link governed notes]. Sources: [Microsoft Learn links].

**Review check:** A second admin follows the draft on a test device/user before publication. Every menu path, setting name, preview/GA label, and licensing claim checked against Microsoft Learn. "TO VERIFY" items resolved or the runbook stays draft.

### E. Copilot Chat — daily endpoint recap

> Create my endpoint operations recap for [date]. Use only [these chats/emails/meetings/tickets I reference]. Output: 1) Incidents and outages, with current status. 2) Changes deployed or scheduled in the next [48 hours]. 3) Devices/users blocked and why. 4) Decisions I still owe, with who is waiting. 5) Follow-ups due today. Separate confirmed facts from things people merely suggested. If sources conflict, show both versions and label the conflict. Do not include sensitive personal data or credentials. Keep it scannable in under two minutes.

**Review check:** Status lines checked against ticketing/change system before forwarding. Conflicts resolved by a human, not averaged away. Web grounding off or ignored for tenant-state questions.

### F. Change-log entry

> Write a change-log entry from these notes. Fields exactly: Date/time [with time zone], Change, Why, Scope (users/devices/groups), Policy/profile name and assignment, Expected user impact, Verification performed and result, Rollback steps and trigger, Approver, Ticket/change ID, Follow-up date. Use only the notes below. If verification or rollback is not stated, write "Not recorded — complete before closing the change." Do not soften impact wording. Notes: [paste/link].

**Review check:** Verification result is real (pilot ring checked, sign-in log checked, compliance report checked), rollback is executable by the on-call admin, and scope matches the actual assignment — not the intended assignment.

### G. Ticket note — five lines, no essay

> Rewrite my rough ticket notes as a five-line work note. Lines: 1) Symptom as reported. 2) What I checked, in order, with results. 3) Root cause, or "root cause unconfirmed" if the notes do not prove it. 4) Action taken. 5) Next step, owner, and due time. Keep device/user identifiers only if they are already in the ticket. Do not add troubleshooting steps I did not record. Notes: [paste].

**Review check:** Root-cause line is honest — "fixed after restart" is an action, not a root cause. Next step has a named owner. Nothing in the note would embarrass you if the user, an auditor, or the next admin reads it cold.

---

## 4. Prompt rules that keep admins out of trouble

1. **Objective, audience, output format, constraints** — every prompt. Vague prompt, fluent guess.
2. **Source or it didn't happen.** Reference the meeting, export, ticket, or Learn page. Ask for unknowns/conflicts explicitly.
3. **Placeholders for sensitive data.** Names, device IDs, and counts only where the audience and system of record allow them. Never secrets or recovery keys.
4. **Separate facts from suggestions** in the prompt itself. Copilot blends them unless told not to.
5. **Verify in the source system.** Intune for compliance, Entra sign-in logs for Conditional Access, Defender for vulnerability state, ticketing system for status/owners.
6. **Label preview and licensing** in anything you publish. Copilot will happily describe a preview feature in GA language.
7. **Save the prompt with the runbook.** If a prompt produced a comms template or report format that worked, version it like code — owner, date, last reviewed.

---

## Sources — Microsoft primary, checked Dec 23, 2026

- What you need to use Microsoft Copilot — licensing shape, E7/add-on, purchase without qualifying subscription, app-license dependency, confirm Product Terms: https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options
- Microsoft Copilot requirements — rename to Microsoft Copilot / Microsoft Copilot Chat, Entra account, Exchange Online mailbox, app/service and network requirements: https://learn.microsoft.com/nb-no/copilot/plan/microsoft-copilot-requirements
- Data protection and auditing for Microsoft Copilot — permissions first, sensitivity labels/encryption VIEW+EXTRACT, oversharing, Restricted Content Discovery, DLP for Copilot, audit/retention locations: https://learn.microsoft.com/en-ca/copilot/plan/architecture-data-protection-auditing
- Manage web access for Microsoft 365 Copilot — Allow web search in Copilot policy, three states, default behavior, user toggle: https://learn.microsoft.com/en-us/training/modules/manage-microsoft-365-copilot/3-manage-web-access-microsoft-365-copilot
- Security Copilot in Intune features overview — Copilot in Intune vs standalone Security Copilot, SCUs, RBAC/scope tags, Intune plug-in, agent list now showing Vulnerability Remediation Agent: https://learn.microsoft.com/en-us/intune/copilot/
- Vulnerability Remediation Agent overview and set up — public preview, Defender Vulnerability Management data, Windows/apps, agentic identity, Run Readiness Check, no scope-tag support in preview, manual start/no pause: https://learn.microsoft.com/en-us/intune/copilot/agents/vulnerability-remediation-agent
- Policy Configuration Agent — retired starting Aug 31, 2026 (with Change Review Agent): https://learn.microsoft.com/en-us/intune/copilot/agents/policy-configuration-agent
- Change Review Agent overview — retired starting Aug 31, 2026: https://learn.microsoft.com/intune/copilot/agents/change-review-agent
- Device Offboarding Agent — setup blocked Apr 30, 2026, removed starting Jun 1, 2026: https://learn.microsoft.com/en-us/intune/agents/device-offboarding-agent
- Prompt inspiration, Nick Palomba: https://lnkd.in/p/gk7kQTXa

Accuracy note: product names, licensing, preview status, and agent availability are moving targets. Re-verify against the Learn pages above before a tenant rollout, a purchase, or republication. Locale variants in two Learn URLs above are as returned by Microsoft Learn search on Dec 23, 2026; swap to your locale at publish and re-verify the page.

---

## Offer — no advertised rates

I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me on LinkedIn and tell me what's undocumented. Pricing on request.

---

# LinkedIn draft — hold or post per Farhan approval; stacking note: four posts already live Dec 23, consider Dec 24

Nick Palomba shared 22 Microsoft Copilot prompts this week. Good list. My first thought as an endpoint admin wasn't "which prompt do I try first?"

It was: what is Copilot allowed to see in our tenant?

Because Copilot doesn't bypass permissions. It surfaces what the user can already access — including the SharePoint site shared with "Everyone" in 2021 that nobody cleaned up. Prompt quality is not the first problem. Oversharing is.

So before the prompts, the admin checklist:

Licensing verified against current terms — not last year's deck. Copilot Chat and licensed Microsoft Copilot are different things, and app licenses still gate what users actually get.

Conditional Access and Intune doing the device gate — MFA, compliant device or app protection, break-glass accounts excluded and tested.

Purview labels and DLP decided before rollout, not after the first sensitive summary lands in a chat.

SharePoint permission trimming, with Restricted Content Discovery as the pilot guardrail while you clean up.

Web grounding set by policy on purpose — enabled, disabled, or Work mode off — not inherited from a default nobody chose.

Then the prompts earn their keep: Teams incident meeting to action list with owners confirmed by a human. Excel compliance export summarized, then reproduced with filters before anyone reports the number. Rollout and grace-period emails drafted from approved facts only. Rough fix notes turned into a runbook first draft — with "TO VERIFY" anywhere Copilot would otherwise invent a step.

And one distinction worth keeping straight: Microsoft Copilot in Word/Teams is not Copilot in Intune, and neither is a Security Copilot agent. In Intune, three of the four agents are retired as of 2026. Only the Vulnerability Remediation Agent remains, in public preview, consuming Security Copilot compute units. Older decks still show all four.

Copilot output is a draft. Never compliance evidence. Never root cause because it sounded confident.

Full governance checklist and endpoint-admin prompt templates are on The Endpoint Admin. I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me and tell me what's undocumented. Pricing on request.

Admins: has your tenant done the oversharing cleanup before Copilot licenses, or are licenses going out first?

#MicrosoftCopilot #Microsoft365 #MicrosoftIntune #EndpointManagement #EntraID

## First comment

Full cheat sheet — governance first, then Teams/Excel/Outlook/Word prompt templates for endpoint admins — on The Endpoint Admin: https://muse.ai/s/the-endpoint-admin-sxa7d4xmqxiuxlk/9k4ay6vBbqiXbrZhuCLQlQObj12khUA6NxBhDLlQHO8 — fixed scope, quoted per project. Message me and tell me what's undocumented. Pricing on request. Prompt inspiration: Nick Palomba https://lnkd.in/p/gk7kQTXa
