# Intune compliance policy troubleshooting — cheat sheet + LinkedIn draft

Status: draft for Farhan's approval, Dec 23, 2026. Nothing posted, nothing added to The Endpoint Admin yet.

## Accuracy check (Microsoft Learn, checked Dec 23, 2026)

Primary sources:
- Monitor results of your device compliance policies — https://learn.microsoft.com/th-th/intune/intune-service/protect/compliance-policy-monitor
- Configure actions for noncompliance — https://learn.microsoft.com/en-gb/intune/device-security/compliance/configure-noncompliance-actions
- Use custom compliance settings — https://learn.microsoft.com/en-us/intune/device-security/compliance/custom-settings
- What's new in Microsoft Intune, service release 2611 (week of Nov 16, 2026) — https://learn.microsoft.com/en-us/intune/whats-new/
- Windows compliance settings — https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-windows-settings
- Require device compliance with Conditional Access — https://learn.microsoft.com/en-in/entra/identity/conditional-access/policy-all-users-device-compliance
- Device compliance policies overview — https://learn.microsoft.com/en-us/intune/device-security/compliance/overview

Verified exactly:
- Dashboard states: **Compliant** = successfully applied one or more compliance policy settings. **In-grace period** = targeted, not yet compliant to all settings, but inside the admin-defined grace period; Learn calls these devices noncompliant but in grace. **Not evaluated** = initial state for newly enrolled devices; also no compliance policy/no trigger, hasn't checked in since policy last updated, or no specific user (DEP without user affinity, Android Enterprise dedicated, DEM-enrolled). **Not compliant** = failed one or more settings, or user didn't comply.
- **Error** is a per-setting state: device compliance state remains unchanged for up to **seven days** while calculation completes. Still Error after seven days → **Not compliant**, or **In grace period** if the policy has a grace period. So a device can lose access a week after the real problem started.
- Reports reflect **last check-in**. Compliance is evaluated continuously as state changes, but admin-center reporting updates when the device checks in; a pending state can persist if it hasn't checked in to receive/report status. Before a device appears in a policy's Device status chart it must check in, process the policy, and report — Learn says this can take **up to 24 hours** when online.
- Per-policy status is not overall status: a device compliant to one policy/setting can still be overall Not compliant because of another policy. Use per-setting status (Devices > Compliance > policy > Per-setting status) and drill in; then check other policies.
- Conflict rules: compliance policy settings take precedence over configuration policy settings for the same setting, **even if the configuration policy is more secure**. Multiple compliance policies: Intune uses the most secure / most restrictive setting.
- Tenant-wide: **Mark devices with no compliance policy assigned as** defaults to **Compliant**; Microsoft recommends **Noncompliant** (Endpoint security > Device compliance > Compliance policy settings). **Compliance status validity period** defaults to **30 days**, configurable 1–120 (overview page). Default-policy evaluation also fails a device if: no applicable compliance policy assigned, device not active/in contact (default grace 30 days on monitor page), or enrolled user doesn't exist / has no valid Intune license.
- Actions for noncompliance: every policy includes **Mark device noncompliant** at **0 days** by default; changing that schedule creates the grace period. Schedules accept whole numbers and 0.25 increments in the admin center (0.25 = 6 hours). Other actions: send email to end user (template required; uses email in user profile, not UPN; from microsoft-noreply@microsoft.com; expected within **6 hours** after marked noncompliant), remotely lock (Android/iOS/iPadOS/macOS — not Windows in this list), add to retire list (nothing retired until an admin explicitly retires from Devices > Compliance > Retire noncompliant devices; retirement removes company data and management), send push notification (Android/iOS/iPadOS; delivery not guaranteed). Compliance alone doesn't block: **Entra Conditional Access** grant control **Require device to be marked as compliant** does the blocking; Learn recommends report-only first and excluding emergency-access accounts.
- Windows settings that commonly fail (Windows compliance settings page): minimum/maximum OS version (major.minor.build.revision; earlier than minimum = noncompliant), Require BitLocker via Health Attestation (state measured at **boot time** — encryption finishing isn't enough, reboot required to detect), Secure Boot, code integrity, encryption of data storage, firewall Require (may report **Error** if device syncs immediately after reboot/waking from sleep), Defender antimalware / security intelligence up to date / real-time protection, password requirements.
- Custom compliance: one discovery script per policy, script can discover multiple settings; Windows = PowerShell + JSON rules; results feed Conditional Access like built-in settings. Error codes: **65007** script returned failure, **65008** setting missing in script result, **65009** invalid JSON for discovered setting, **65010** invalid datatype. Push notifications can't trigger custom compliance on demand; user selecting **Check Compliance** runs the script but doesn't check for new/updated scripts.
- Custom compliance frequency — read carefully: What's new 2611 (week of Nov 16, 2026) says **Windows** custom compliance evaluation frequency is configurable: **15 minutes, 30 minutes, or one to eight hours**. The custom-settings page still describes the IME checking for new/updated scripts every eight hours, running discovery scripts every eight hours, and up to eight hours before a fixed noncompliant status shows compliant. So: don't promise a 15-minute fix-to-compliant loop tenant-wide; set the frequency in the Windows policy, and expect script updates themselves on the slower cycle. Do not claim macOS frequency — Learn What's new names Windows only for this setting.

Not claimed: no production incident, no tenant size, no tool endorsement. Retire/re-enroll framed as last resort, not a compliance fix.

---

## Cheat sheet (blog-ready)

### Device shows noncompliant — check in this order

“Noncompliant” is not one problem. It's at least five different states wearing the same red label, and each one has a different first check. Before you touch the policy, read the state properly.

**1. What state is it actually in?**

| State | What it means | First check |
|---|---|---|
| **Not evaluated** | Newly enrolled, or no policy/no trigger, or hasn't checked in since the policy changed, or no user affinity (dedicated/DEM/DEP without user) | Assignment + last check-in. This is not a failed setting yet. |
| **Error** (per-setting) | A setting couldn't evaluate. Device keeps its previous compliance state for up to **7 days**, then flips to Not compliant — or In grace period if the policy has one | Which setting, and when did Error start? Day 7 is when access goes. |
| **In grace period** | Failing, but inside the grace you set on *Mark device noncompliant*. Learn still calls it noncompliant — just not enforced yet | How many days left, and did the user get the notification? |
| **Not compliant** | Failed one or more settings, or the user didn't act | Per-setting results. Never guess from the overall label. |
| **Compliant here, blocked anyway** | Compliant to the policy you're looking at, failing a different one — or Conditional Access is the blocker, not Intune | Overall device status, then the CA policy. |

**2. Last check-in before anything else.**
Reports reflect the last check-in, not right now. A device fixed an hour ago can still show noncompliant until it checks in and reports; a newly targeted device can take up to 24 hours online to appear in a policy's status chart. Check **Last contacted**, then sync from Company Portal / Settings before you change a single setting. Half of “compliance is broken” is “the console hasn't heard from the laptop.”

**3. Per-setting results, every policy.**
Devices > Compliance > select the policy > **Per-setting status**, drill into the failing setting. Then repeat for every other compliance policy targeting that device — overall status is the worst result across all of them, and the policy you're staring at may be the innocent one.

**4. The usual culprits on Windows.**
- **OS version** below the minimum (major.minor.build.revision — compare the full build, not “Windows 11”).
- **BitLocker** via Health Attestation is measured at **boot**. Encryption finished at 2pm, no reboot since? Still noncompliant until it restarts and attests.
- **Firewall** set to Require can report **Error** if the device syncs immediately after reboot or waking from sleep. Sync again before you rebuild anything.
- **Defender** antimalware, security intelligence up to date, real-time protection — one stale signature update flips the whole device.
- **Password/PIN** complexity the user hasn't met yet. This is the classic In-grace-period cause.
- **Secure Boot / code integrity** after a firmware change or dual-boot experiment.

**5. Conflict: most restrictive wins.**
Two compliance policies setting the same thing? Intune applies the most secure/restrictive value — the stricter policy you forgot about is the one failing the device. And compliance settings take precedence over configuration profile settings for the same setting, even if the configuration profile is more secure. If the device “should” pass based on the profile you built, check whether a compliance policy is quietly overruling it.

**6. Custom compliance scripts have their own clock.**
One script per policy, JSON rules decide pass/fail, and the result feeds Conditional Access like any built-in setting. Check the error code first: **65007** script failure, **65008** setting missing from script result, **65009** invalid JSON, **65010** invalid datatype. Since service release **2611**, Windows policies can set evaluation frequency to **15 minutes, 30 minutes, or 1–8 hours** — but script *updates* still ride the slower IME cycle, and Learn still warns it can take up to eight hours for a fixed device to show compliant. Set the frequency deliberately; don't promise the help desk a 15-minute turnaround you haven't configured. Push can't trigger it on demand; **Check Compliance** on the device runs the script already there.

**7. The tenant-wide settings nobody remembers setting.**
Endpoint security > Device compliance > **Compliance policy settings**:
- **Mark devices with no compliance policy assigned as** defaults to **Compliant**. If Conditional Access requires compliance, Microsoft recommends **Noncompliant** — otherwise an untargeted device sails through.
- **Compliance status validity period** defaults to **30 days** (1–120). A device that doesn't successfully report all its policies inside that window is treated as noncompliant. The laptop in a drawer for a month comes back blocked, and that's by design.
- Default evaluation also fails devices with no applicable policy, devices out of contact, and devices whose enrolled user no longer exists or has no valid Intune license. Leaver cleanup and compliance are the same ticket more often than anyone admits.

**8. Grace, notifications, and who actually blocks.**
Every policy marks devices noncompliant at **0 days** unless you change it — that schedule *is* your grace period, and it accepts 0.25-day steps (6 hours). Pair it with **Send email to end user** at day 0 so the first notice isn't the block itself; email uses the address in the user's profile (not the UPN), comes from microsoft-noreply@microsoft.com, and is expected within 6 hours of the noncompliant mark — so a 0-day grace can block before the email lands. Push notifications are Android/iOS only and delivery isn't guaranteed. And remember the split: Intune marks, **Conditional Access blocks** via *Require device to be marked as compliant*. If users are blocked, read the CA policy and sign-in logs too; if nobody is ever blocked, check whether CA is still in report-only.

**9. Fix, sync, re-evaluate — in that order.**
Fix the actual setting, reboot if it's BitLocker/attestation, sync/check compliance on the device, then confirm per-setting status flipped before you tell the user to retry sign-in. Changing the policy to match the device is sometimes right — but do it as a decision with a name on it, not as troubleshooting.

**10. Retire / re-enroll is the last resort, not step one.**
*Add device to retire list* doesn't retire anything by itself; an admin still has to retire it from Devices > Compliance, which removes company data and management. Reach for retire/re-enroll when enrollment itself is broken — stale device record, user gone, device repurposed — not because a setting is red. Re-enrolling to fix a password-complexity failure just gives you a freshly enrolled noncompliant device.

My order, every time: state → last check-in → per-setting → conflict → tenant-wide settings → grace/CA → fix and sync. The policy edit comes last, if at all.

Sources: Microsoft Learn — Monitor device compliance policies; Actions for noncompliance; Custom compliance settings; What's new in Intune (2611); Windows compliance settings; Require device compliance with Conditional Access. Links in the accuracy note above.

I write runbooks and SOPs like this for teams: Intune/Autopilot/Entra ID/Microsoft 365, fixed scope, quoted per project — pricing on request. Message me here.

---

## LinkedIn post draft (Farhan's approval before posting)

Device shows noncompliant. User is blocked. Someone is about to edit the compliance policy.

Don't. Not yet. “Noncompliant” is at least five different states, and each one wants a different first check:

Not evaluated — newly enrolled, no policy, or hasn't checked in since the policy changed. Not a failed setting yet.

Error — a setting couldn't evaluate. The device keeps its old compliance state for up to seven days, then flips to Not compliant. Access can disappear a week after the real problem started.

In grace period — failing, but inside the grace you set. Still noncompliant, just not enforced yet. How many days are left?

Not compliant — now go per-setting. Overall status is the worst result across every policy targeting that device. The policy you're staring at may be the innocent one.

And before any of it: last check-in. Reports reflect the last time the device talked to Intune, not right now. A laptop fixed an hour ago still shows red until it syncs and reports.

Two traps I keep seeing:

BitLocker compliance via Health Attestation is measured at boot. Encryption finished, no reboot since? Still noncompliant.

Two compliance policies on the same setting? Most restrictive wins. The stricter policy somebody forgot is usually the one failing the device.

Custom compliance scripts have their own clock too. Since 2611, Windows policies can evaluate every 15 minutes to 8 hours — but that only helps if you actually set it. Default behaviour can still leave a fixed device showing noncompliant for hours.

Intune marks. Conditional Access blocks. If you don't know which side is doing what, you're troubleshooting blind.

Full check order is on The Endpoint Admin. I write runbooks and SOPs like this for teams: Intune/Autopilot/Entra ID/Microsoft 365, fixed scope, quoted per project — pricing on request. Message me here.

What's your most common noncompliant cause — stale check-in, OS version, or a policy nobody remembers assigning?

#MicrosoftIntune #Intune #EndpointManagement #ConditionalAccess

First comment (own post, per Farhan's rule): The Endpoint Admin link + fixed scope, quoted per project — pricing on request, message me here).

Suggested first comment text:
Full cheat sheet — state table, per-setting order, conflict and grace/CA traps — on The Endpoint Admin: https://muse.ai/s/the-endpoint-admin-sxa7d4xmqxiuxlk/9k4ay6vBbqiXbrZhuCLQlQObj12khUA6NxBhDLlQHO8 — runbooks/SOPs fixed scope, quoted per project — pricing on request. Message me here.
