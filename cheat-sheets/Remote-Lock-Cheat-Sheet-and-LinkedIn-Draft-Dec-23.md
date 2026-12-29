# Remote Lock for Windows in Intune — cheat sheet + LinkedIn draft

Status: draft for Farhan's approval, Dec 23, 2026. Nothing posted, nothing added to The Endpoint Admin yet.
Trigger / credit: Elvis Odihiri's LinkedIn post, Dec 23, 2026 — https://lnkd.in/p/gYVBKXsp

## Accuracy check (Microsoft Learn, checked Dec 23, 2026)

Primary source: Microsoft Learn, "Remote lock for Windows Devices (Preview)" — https://aka.ms/remotelock
Insider release notes: Windows 11 Insider Experimental Preview Build 26340.10013, release date 16 November 2026 — https://learn.microsoft.com/en-us/windows-insider/release-notes/experimental/preview-build-26340-10013

Verified exactly:
- Preview only. Learn: "The feature is now available for preview in Windows 11 Insider Experimental Preview Build 26340.10013." No production Windows version is named. Insider Experimental features can change, be removed, or never ship beyond Insiders — do not build an incident-response process on this yet. Lab / Insider test device only.
- Devices must be Microsoft Entra joined, hybrid joined or MDM-enrolled, running Windows Enterprise, Education or Pro.
- What it does: signs out every active session, hides all sign-in options, shows a locked screen. Nothing erased — device stays enrolled and managed, BitLocker stays on, user data stays in place. Only an admin can lift it remotely.
- Offline caveat (the bit that gets oversold): the lock applies at the device's **next check-in** with Intune. A laptop that is already offline cannot receive a new lock until it checks in again. **Once applied**, the lock holds across restarts and while offline. Same for unlock — it arrives only through Intune, so the device needs to check in to receive it.
- No local unlock: no PIN, password, local admin or web sign-in works on a locked device.
- Not in scope, per Learn: user account is not touched (credentials stay valid on other devices — disable/revoke in Entra ID separately); does not isolate the device from the network or erase data; boot/recovery paths are not blocked (WinRE, Safe Mode, USB/other media) — keep BitLocker on.
- No dedicated Intune button in the preview. Custom OMA-URI profile + group membership is the trigger, which means anyone who can change that group's membership can lock devices — guard the group like a privileged action.

### Exact settings

Path: Intune admin center > Devices > Windows > Configuration > Create > New policy > Windows 10 and later > Templates > Custom.

| Setting | OMA-URI | Data type | Value |
|---|---|---|---|
| Lock state (required) | `./Device/Vendor/MSFT/RemoteDeviceLock/LockState` | Integer | 1 = lock, 0 = unlock |
| Lock reason (optional) | `./Device/Vendor/MSFT/RemoteDeviceLock/LockReason` | String | Reason shown on the lock screen, up to 1,024 characters |
| Recovery hint (optional) | `./Device/Vendor/MSFT/RemoteDeviceLock/RecoveryHint` | String | Help desk contact, up to 256 characters |
| Status (read-only) | `./Device/Vendor/MSFT/RemoteDeviceLock/Status` | Integer | 0 Unlocked, 1 Locked, 2 Lock pending, 3 Error |

Note: Learn's table lists LockState / LockReason / RecoveryHint; the read-only Status node and its values are stated in the text under the table. Status = 2 (Lock pending) is the honest answer to "is it locked yet?" — pending is not locked.

Workflow per Learn:
1. Create "Remote lock - ON" profile, LockState = 1 (+ LockReason / RecoveryHint), assign to a device group reserved for locked devices.
2. To lock: add the device to that group. Lock applies at next check-in.
3. To unlock: second profile, LockState = 0, assigned to an unlock group. Move the device from lock group to unlock group; unlock arrives at check-in.

---

## Cheat sheet (blog-ready)

### Remote Lock for Windows: lock the lost laptop, don't wipe it yet (Preview)

Lost laptop calls usually force a bad choice: wipe it now and lose everything on it, or wait and hope. Remote Lock is Microsoft's middle option — lock the device from Intune, keep the data and enrollment intact, lift the lock if it turns up.

Read this first: it is **preview only**, in Windows 11 Insider Experimental Preview Build 26340.10013. There is no production build named yet. Test it on a lab device, write the runbook now, don't promise it in an incident plan until it ships.

**Who it applies to:** Entra joined, hybrid joined or MDM-enrolled devices running Windows Enterprise, Education or Pro.

**What the user sees:** every session signed out, all sign-in options hidden, a "Device locked" screen. Add your own reason and help desk contact with LockReason (up to 1,024 characters) and RecoveryHint (up to 256) — if someone honest finds the laptop, that screen is how it gets back to you.

**The offline truth:** the lock applies at the device's next Intune check-in. Already offline in a taxi? It can't receive the lock until it checks in again. Once the lock lands, it holds across restarts and while offline, and there is no local way around it — no PIN, password, local admin or web sign-in. Unlock only arrives through Intune, at check-in.

**Set it up (preview pattern):**
1. Devices > Windows > Configuration > Create > New policy > Windows 10 and later > Templates > Custom.
2. "Remote lock - ON": `./Device/Vendor/MSFT/RemoteDeviceLock/LockState` = 1 (Integer), plus LockReason and RecoveryHint strings. Assign to a locked-devices group.
3. Lock = add device to the group. Unlock = second profile with LockState = 0 on an unlock group, move the device across.
4. Check the read-only Status node before you tell anyone it's locked: 0 Unlocked, 1 Locked, **2 Lock pending**, 3 Error. Pending is not locked.

**Guard the group.** In the preview, group membership is the trigger — so whoever can edit that group can lock laptops. Treat membership changes like a privileged action, and audit them.

**What it does not do:**
- Doesn't touch the user account — credentials still work on other devices. Disable the account / revoke sessions in Entra ID as a separate step.
- Doesn't isolate the device from the network or erase anything.
- Doesn't block WinRE, Safe Mode or USB boot. BitLocker is still what protects the data if the drive comes out.

### Lock vs wipe vs retire — pick the right one

|  | Remote Lock (Preview) | Retire | Wipe |
|---|---|---|---|
| Data on device | Kept, intact | Company data/settings removed, personal data stays | All data/settings removed, factory reset |
| Enrollment | Stays enrolled and managed | Removed from Intune management | Removed (unless keep-enrollment option used) |
| User can sign in | No — all sign-in hidden, no local unlock | Yes, personal use continues | After reset/reprovision only |
| Reversible | Yes — admin lifts it remotely, user picks up where they left off | No — re-enroll to manage again | No |
| Applies when | Next Intune check-in; then holds offline/reboot | Next check-in | Next check-in |
| Use it when | Lost/stolen/compromised, recovery still possible, need time to decide | User leaving, BYOD offboarding, end of management | Confirmed gone, repurpose, secure erase needed |
| Watch out | Preview/Insider only; account + network untouched; BitLocker still essential | Company data removal only — not a security lock | Destructive; the decision you can't take back |

My take: lock first when recovery is plausible, retire for people leaving, wipe when it's confirmed gone. And whichever you pick, the account step in Entra ID is separate — locking a laptop does not revoke a session anywhere else.

Sources: Microsoft Learn, Remote lock for Windows Devices (Preview), https://aka.ms/remotelock · Windows 11 Insider Experimental Preview Build 26340.10013 release notes (16 Nov 2026) · Elvis Odihiri's post that flagged it, https://lnkd.in/p/gYVBKXsp

I write runbooks and SOPs like this for teams: Intune/Autopilot/Entra ID/Microsoft 365, fixed scope, quoted per project — pricing on request. Message me here.

---

## LinkedIn post draft (Farhan's approval before posting)

Lost laptop, wipe it or wait? That call has always felt like a coin flip to me.

Thanks to Elvis Odihiri for flagging Remote Lock for Windows in Intune — Microsoft's middle option. Lock the device remotely, sessions signed out, sign-in options hidden, data and enrollment left intact. If the laptop turns up, an admin lifts the lock and the user picks up where they left off.

Two honest caveats before anyone builds a process on it:

1. It's preview only — Windows 11 Insider Experimental Preview Build 26340.10013. No production build named yet, so lab device only for now.
2. The lock applies at the device's next Intune check-in. Already offline in a taxi, it can't receive the lock until it checks in again. Once it lands, it holds across restarts and offline, with no local unlock — no PIN, password or local admin.

In the preview there's no button either. It's a custom OMA-URI profile — LockState 1 to lock, 0 to unlock, with LockReason and RecoveryHint for the lock screen — and group membership is the trigger. Which means whoever can edit that group can lock laptops. Guard it like a privileged action.

And it doesn't touch the user account or isolate the device from the network. Entra ID session revoke and BitLocker still do their own jobs.

Lock first when recovery is plausible, retire when someone's leaving, wipe when it's confirmed gone — that's how I'd write it into the runbook.

I write these runbooks for teams: Intune/Autopilot/Entra ID/Microsoft 365 runbooks and SOPs, fixed scope, quoted per project — pricing on request. Message me here.

Would you lock first and decide later, or is wipe still your default on a lost device?

#MicrosoftIntune #Intune #EndpointManagement #Windows11

First comment (own post, per Farhan's rule): The Endpoint Admin link + fixed scope, quoted per project — pricing on request, message me here), and credit Elvis Odihiri's post: https://lnkd.in/p/gYVBKXsp
