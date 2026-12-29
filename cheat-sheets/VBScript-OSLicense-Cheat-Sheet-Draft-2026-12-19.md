# VBScript is going off by default — cheat sheet draft
Prepared Dec 19, 2026 for Farhan's approval. Not posted, not added to The Endpoint Admin yet.

## Why now
- Michael Niehaus flagged Dec 18, 2026 that Windows Activation finally has a PowerShell replacement for SLMGR.VBS: the OSLicense module.
- Microsoft's Dec 11, 2026 VBScript FAQ confirms phase 2: VBScript becomes a Feature on Demand disabled by default in the next annual Windows 11 feature update planned for 2027, and in Windows Server 2028. Full removal comes in a later release.
- Scope is vbscript.dll only, and only Windows versions released in 2024 or later (Windows 11 24H2+, Windows Server 2025+). Older in-support releases are not retroactively stripped.

## The activation piece (Niehaus, Dec 18)
- OSLicense was announced in September 2026 and is installed automatically on supported Windows 11 releases patched through at least the Sept 2026 security update.
- Cmdlets make the same WMI calls SLMGR.VBS did, with PowerShell syntax.
- Gotchas: not in Windows Server until Server 2028; module specifies PowerShell 5.1, so from PowerShell 7 it runs via implicit remoting in a separate powershell.exe process.

## Find your VBScript before 2027 does
1. Event log first: Windows Logs > Application, source VBScriptDeprecationAlert, Event ID 4096. ProcessName / ProcessTreeEnhanced show the host and parent app. Warnings throttle for 10 minutes per user/host, so an empty log does not prove you are clean.
2. Usual hiding places: MDT/SCCM task sequences, logon scripts, scheduled tasks, installer custom actions, activation steps (SLMGR.VBS), Classic ASP, Office VBA calling .vbs or the VBScript RegExp library.
3. Check the FOD state: `Get-WindowsCapability -Online -Name 'VBSCRIPT*'`
4. Test ring: disable VBScript on a sample of devices, watch what breaks, assign an owner to each dependency.
5. Bridge only if needed in phase 2: `Add-WindowsCapability -Online -Name 'VBSCRIPT~~~~'` — a short-term bridge, not the plan.

## Admin take
"We migrated off MDT" is never quite true — there is always one script nobody owns. 2027 is when it stops being enabled by default, so inventory now while the event log can still tell you where it lives.

## Sources
- Microsoft, VBScript deprecation: Frequently asked questions, Dec 11, 2026: https://techcommunity.microsoft.com/blog/windows-itpro-blog/vbscript-deprecation-frequently-asked-questions/4581478
- Michael Niehaus, Finally, a PowerShell module for Windows Activation, Dec 18, 2026: https://oofhours.com/2026/12/18/finally-a-powershell-module-for-windows-activation/

## LinkedIn draft (needs Farhan's approval; blog link goes in a reply on his own post)
VBScript hanging on in Windows Activation of all places tells the story. SLMGR.VBS finally has a PowerShell replacement — the OSLicense module, already on supported Windows 11 builds patched through September.

Microsoft's December FAQ puts phase 2 in the 2027 Windows 11 release: VBScript off by default, Server 2028 the same. Not removed yet, but no longer just there.

The check I'd run now: Application log, VBScriptDeprecationAlert, Event ID 4096. That tells you which process is still calling it — task sequences, logon scripts, that one installer nobody owns.

How many of you have actually gone looking yet?

#MicrosoftIntune #EndpointManagement #PowerShell #Windows11

I write Intune/M365 runbooks and SOPs for MSPs and IT teams — fixed scope, quoted per project — pricing on request. Message me.
