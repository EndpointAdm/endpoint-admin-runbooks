# WSUS to cloud patching: the split-estate cheat sheet

*By Farhan Qasim — The Endpoint Admin. Draft Dec 24, 2026. Discussion prompt credited: Vineesh Babu's LinkedIn post, https://lnkd.in/p/gU5zjfSN — this sheet is original, not a copy.*

## Deprecated, not discontinued — say it exactly

- **Sep 20, 2024:** Microsoft deprecated WSUS. Exact meaning: no longer investing in new capabilities, no new feature requests. Current functionality preserved, updates continue to publish through the WSUS channel, already-published content stays supported. (Windows IT Pro Blog)
- **Supported for production:** a deprecated component still ships in Windows Server, is supported for production deployments, and receives security and quality updates per the product lifecycle. (Microsoft Learn)
- **Windows Server 2028 (preview):** Microsoft Learn now states "Windows Server 2028 removes the WSUS server role." Caveats that must travel with that sentence: Server 2028 is **in preview**, removal plans can change before release, and the change applies only to Server 2028. WSUS remains available and supported in earlier releases, including Windows Server 2025, for each release's support lifecycle — and WSUS on those releases can still manage updates **to** Windows Server 2028.
- **Planning horizon:** Windows Server 2025 lifecycle runs to November 2034 (extended). That is the runway if you keep a WSUS footprint on Server 2025 — not "WSUS dies in 2028," and not "WSUS forever."
- **Configuration Manager:** the standalone WSUS role is deprecated; ConfigMgr's software update point capability is not. A SUP still requires WSUS installed on that server for synchronization and applicability scanning. Don't rip WSUS out from under a live ConfigMgr hierarchy because of a headline.
- **Disconnected environments:** Microsoft says it recognizes the need and is invested in supporting these scenarios, with previews via the Windows Server TAP team. That is a statement of intent, not a shipped replacement. Plan isolated estates on what exists today.

Microsoft's own recommended split, from the 2024 announcement: **Windows Autopatch + Intune for client update management, Azure Update Manager for server update management.** Everything below is how to run that split without breaking the edge cases.

## The split-estate model

| Estate | Tool of record | Update source | Control you actually get | Watch out |
|---|---|---|---|---|
| Windows 10/11 endpoints, internet-connected | Intune update rings / Windows Update client policies, or Windows Autopatch | Windows Update (cloud) | Deferrals (quality 0–30d, feature 0–365d), deadlines, grace periods, driver policies, maintenance windows | Devices download from Microsoft, not your server — bandwidth design changes (Delivery Optimization / Connected Cache) |
| Kiosks, shared, manufacturing endpoints | Intune maintenance windows + rings/Autopatch | Windows Update | Restrict when download/install/restart can **begin**; one-time/daily/weekly/monthly; device-local time | Window controls start, not finish; expedited updates and expired deadlines can override; requires Win11 24H2 KB5077181 / build 26100.7840+ |
| Azure VMs (Windows + Linux) | Azure Update Manager | Machine's configured source (Windows/Microsoft Update, WSUS, Linux repos) | Periodic assessment (~24h), scheduled patching via maintenance configurations, classifications, reboot settings, dynamic scoping | AUM orchestrates; it does not publish or host updates. Driver updates visible in assessment, **not installable** via AUM |
| On-prem / multicloud servers | Azure Arc-enabled servers + Azure Update Manager | Same as above | Same scheduling/reporting as Azure VMs, one pane | Needs Connected Machine agent + outbound HTTPS 443 to Azure endpoints (proxy / Private Link / Arc gateway options). No outbound path = no Arc |
| Isolated / air-gapped / highly controlled | WSUS export/import (today), ConfigMgr disconnected SUP where present | Removable-media transfer from an export server | Full local approval control, zero internet dependency | Manual process, media handling, import order matters (files before metadata). No cloud tool replaces this today |
| Third-party apps on endpoints | Intune Win32 supersedence, Enterprise App Management catalog (where licensed), vendor updaters | Vendor / catalog | Per-app packaging and rollout rings | No universal "update all non-Microsoft apps" policy in Intune. Catalog covers supported apps only |
| Third-party / custom updates on servers | Publish to WSUS, let AUM install what WSUS exposes | WSUS | AUM scans/installs from the configured repository | AUM has no third-party catalog of its own. Remove WSUS and this path goes with it — replace it deliberately |

### Scope corrections worth repeating

- **Windows Autopatch is a client service.** Supported: Windows 10/11 Pro/Education/Enterprise/IoT Enterprise (GA channel; LTSC quality updates only), corporate-owned, Intune-enrolled (or co-managed with workload moved), internet-connected, eligible license (Business Premium, A3/A5, E3/E5, F3, VDA). It does not patch your Windows Server estate. "Autopatch for servers and devices" is not a thing — servers are AUM/Arc territory.
- **Intune is not becoming your server patcher.** Intune's update stack — rings, feature/quality/driver policies, maintenance windows, Autopatch — targets Windows client. Server patching in Microsoft's model is Azure Update Manager. If a deck shows Intune managing Server 2025 patch rings, ask for the Learn link.
- **AUM honors the machine's update source.** Point a server at WSUS and AUM installs what WSUS approves, including published third-party updates. Point it at Windows Update and WSUS approvals no longer gate it. Mixed sources in one schedule = mixed results; audit source per machine before blaming the schedule.

## What WSUS quietly handled (inventory these before you migrate)

1. **Download once, serve locally.** Downstream/replica servers for branch offices; bandwidth saved on slow links. Cloud replacement: Delivery Optimization peering + Microsoft Connected Cache for endpoints — but DO peer/cache features require internet access to DO cloud services. Truly offline sites get nothing from DO.
2. **Disconnected segments.** Export server → removable media → import server, metadata via `wsusutil.exe export/import`. Still the supported Microsoft pattern for air-gapped patching.
3. **Approval as a gate.** Nothing installs until you approve it, per computer group. Rings/Autopatch replace this with deferral + deadline + phased rollout — a different control model. Train approvers to think in rings, not KB checkboxes. Driver policies are the exception: manual approval per driver is available in Intune.
4. **Drivers and firmware in one catalog.** Intune driver update policies cover OEM drivers/firmware published to Windows Update (automatic recommended or manual approval, pause per update). Firmware not published to Windows Update still needs the OEM tool. AUM cannot install drivers at all — server driver/firmware stays a vendor-tool or manual process.
5. **Third-party publishing.** WSUS + publishing tools put Java/Adobe/etc. in the same approval flow. Endpoint replacement is app management (Win32/catalog); server replacement is keep-publishing-to-WSUS or a separate tool. Budget for this line item explicitly.
6. **One report.** WSUS console showed needed/installed/failed per group. Split estate = split reporting (below). Decide your single pane before migration, not after the first audit.
7. **No per-device cloud dependency.** WSUS clients needed LAN reachability to one server. Intune/Autopatch/Arc need recurring cloud connectivity — Autopatch devices must have communicated with Intune within 28 days to register; Arc agents need ongoing outbound 443. Intermittently connected estates (ships, plants, labs) need an explicit design, not hope.

## Reporting: three panes, one truth to define

- **Endpoints:** Intune Windows update reporting + Windows Update for Business reports (incl. Delivery Optimization bandwidth data). Compliance policies can require minimum OS version; Intune sends compliance to Entra ID, Conditional Access enforces "require compliant device." Note: compliance proves the rule you wrote (e.g., min build), not "patched this month" — write the rule to match the audit question.
- **Servers:** AUM assessment/compliance across Azure + Arc machines; data in Azure Resource Graph, custom reports via Azure Workbooks. Periodic assessment flags out-of-compliance machines; enforce assessment at scale with Azure Policy.
- **Defender:** Defender for Endpoint / Defender for Cloud vulnerability views are a cross-check, not the patch record. If Defender says vulnerable and AUM says compliant, the usual causes are source mismatch (WSUS vs Windows Update), pending reboot, or assessment timing — check in that order.
- Define now: which system is authoritative for endpoints, which for servers, and how the two exports join (device name / Entra device ID / Arc resource ID) for one audit answer.

## Reboot and cluster control

- **Endpoints:** deadline + grace period is the enforcement; active hours and maintenance windows shape when restarts can begin. Expired deadline/grace overrides the maintenance window — size windows and deadlines together or the window is decoration.
- **Servers (AUM):** maintenance configurations carry schedule, classifications, and reboot setting; dynamic scoping by subscription/resource group/tags. For Azure VMs, patch orchestration must be Customer Managed Schedules for scheduled patching. Machines must be on before the window; a shut-down machine doesn't patch and the association can look disassociated in the portal.
- **Availability sets (Azure):** VMs in a common availability set aren't updated concurrently; they're updated within update-domain boundaries. Don't stack multiple schedules on the same availability set in one window.
- **On-prem failover clusters:** AUM has no cluster-aware orchestration. Stagger schedules per node, drain roles per your cluster runbook, verify quorum between nodes. Write this down — "the schedule handles it" is how both nodes reboot together.
- **Never Reboot setting caveat:** local Windows Update registry/policy restart settings can still reboot a machine even when the AUM schedule says Never Reboot. Audit `NoAutoUpdate` and restart policies on pilot servers.

## Cost shape (Microsoft list, verify before budgeting)

- AUM: no extra charge for Azure VMs (and Arc-enabled Azure Local VMs via Arc resource bridge). Other Arc-enabled servers: **$5/server/month**, daily-prorated, only for days connected and managed by AUM.
- Waivers exist: Windows Server licenses with active Software Assurance or subscription licenses (attest via Windows Server Management enabled by Azure Arc), Windows Server pay-as-you-go via Arc, ESU enabled by Arc, Defender for Servers Plan 2. Attestation is an explicit step — un-attested SA servers still bill.
- Autopatch: included with eligible licenses above; Intune licensing gates the endpoint side. The migration business case is usually license-you-already-own vs WSUS server care — do the math per estate, not from a blog.

## Migration pilot order

1. **Inventory first.** Every WSUS computer group → device class, OS, connectivity, approval owner, third-party/driver dependencies, disconnected segments. Mark ConfigMgr SUPs separately.
2. **Endpoints, connected, standard users.** Pilot ring (IT) → broad rings or Autopatch groups. Validate deferral/deadline/grace math against your patch SLA; confirm DO peering/cache behavior on your largest site before broad rollout.
3. **Kiosk/shared/manufacturing endpoints.** Maintenance windows on representative hardware; test missed-window behavior (device off during window) and deadline override before production.
4. **Azure VMs.** AUM periodic assessment on, then maintenance configurations by tag/tier. Reconcile AUM compliance vs your current report for one Patch Tuesday cycle.
5. **Arc onboarding for on-prem/multicloud servers.** Agent + outbound 443 path (proxy/Private Link/gateway as needed), attestation for SA waivers, assessment-only first, then schedules — non-prod, then prod tiers, clusters staggered.
6. **Third-party and drivers.** Endpoint catalog/Win32 path proven per top-10 app; server third-party decision made (keep WSUS publishing vs replace). Driver policy approval mode chosen per hardware model.
7. **Isolated estates last, explicitly.** Keep export/import WSUS (Server 2025 gives you to Nov 2034) or document the regulatory/technical requirement that keeps it. Revisit when Microsoft ships disconnected patching beyond TAP previews.
8. **Decommission in slices.** Remove computer groups from WSUS as each class proves out in the new pane for 2–3 cycles. Keep the WSUS server patched and hardened while it lives — deprecated does not mean unpatched; it still receives security updates, and it is still an attack surface.

## Decision tree: keep a small WSUS footprint, or go fully cloud?

- Any air-gapped / no-outbound-path segment? → **Keep WSUS** (export/import) for that segment. No cloud tool covers it today.
- ConfigMgr SUP in production? → **Keep WSUS** under ConfigMgr until the hierarchy retires or the workload moves; don't strand the SUP.
- Server third-party updates published through WSUS with no replacement chosen? → **Keep a publishing WSUS**, AUM installs from it, until replaced.
- Bandwidth-constrained sites where DO/Connected Cache can't run (no internet)? → **Keep downstream WSUS** there; revisit if connectivity changes.
- Everything connected, endpoints licensed for Intune/Autopatch, servers Arc-reachable, third-party path replaced? → **Fully cloud is viable.** Decommission WSUS after parallel reporting proves out.
- Mixed answers (most estates)? → **Split estate is the end state, not a failure.** Small, hardened, documented WSUS footprint for the exceptions; cloud for the rest. Put a review date on the exception list.

## Runbook checklist (copy into your change record)

- [ ] Estate inventory: groups → class/connectivity/owner/dependencies; SUPs and disconnected segments marked
- [ ] Update source audited per server (Windows Update vs WSUS) before AUM schedules attach
- [ ] Endpoint rings/Autopatch groups defined; deferral + deadline + grace tested against SLA
- [ ] Maintenance windows sized for start-not-finish; missed-window and deadline-override behavior tested
- [ ] Delivery Optimization / Connected Cache designed per site; bandwidth measured in pilot
- [ ] Driver policy approval mode (automatic vs manual) chosen per model; OEM-only firmware path documented
- [ ] Third-party app path proven (catalog/Win32) for top apps; server third-party decision recorded
- [ ] Arc agent deployed; outbound 443/proxy/Private Link verified; SA attestation done where applicable
- [ ] AUM assessment on; maintenance configurations by tier/tag; cluster nodes staggered; reboot policy audited
- [ ] Reporting: authoritative pane per estate named; join key for audit export defined; parallel-run 2–3 cycles
- [ ] Compliance policy minimum-build rule matches audit wording; CA enforcement tested report-only first
- [ ] WSUS exceptions list with owner + review date; remaining WSUS hardened and patched
- [ ] Rollback: how a class returns to WSUS approvals if pilot fails (groups retained until proof complete)

## Common mistakes

- Reading "deprecated" as "turn it off now" — or as "ignore it forever." Both are wrong; it's supported, feature-frozen, and removed in the Server 2028 preview plan.
- Quoting "not in Server 2028" without "preview, plans can change, WSUS on 2025 still patches 2028."
- Assigning servers to Autopatch or Intune rings in the plan. Clients → Intune/Autopatch. Servers → AUM/Arc.
- Assuming AUM hosts updates or installs drivers/third-party apps. It orchestrates from the configured source; drivers are view-only; third-party on Windows comes via WSUS publishing.
- Forgetting attestation, then getting billed $5/server for SA-covered Arc servers.
- Sizing a maintenance window to the minute. Actions beginning inside can run past the end; deadlines override windows.
- Migrating approvals thinking into rings without retraining approvers — deferral/deadline is a different control.
- Decommissioning WSUS before the disconnected segment, SUP, and third-party publishing dependencies are inventoried.
- Treating Defender vulnerability data, Intune compliance, and AUM compliance as interchangeable. Pick the authoritative source per estate.

## Offer

I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me and tell me what's undocumented. Pricing on request.

## Sources (Microsoft primary, checked Dec 24, 2026)

- WSUS deprecation announcement, Windows IT Pro Blog (Sep 20, 2024): https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-server-update-services-wsus-deprecation/ba-p/4250436
- Features removed or no longer developed in Windows Server (WSUS removed in Server 2028 preview; supported on earlier releases incl. 2025; disconnected-environment statement) — locale variant as returned by Learn search, swap locale at publish and re-verify: https://learn.microsoft.com/he-il/windows-server/get-started/removed-deprecated-features-windows-server
- Windows Server 2025 lifecycle: https://learn.microsoft.com/lifecycle/products/windows-server-2025
- Intune maintenance windows: https://learn.microsoft.com/en-us/intune/device-updates/maintenance-windows
- Intune update ring settings: https://learn.microsoft.com/en-us/intune/device-updates/windows/ref-update-ring-settings
- Intune driver update policies (locale variant as returned): https://learn.microsoft.com/en-gb/intune/device-updates/windows/configure-driver-update-policy
- Windows Autopatch prerequisites (locale variant as returned): https://learn.microsoft.com/en-au/windows/deployment/windows-autopatch/prepare/windows-autopatch-prerequisites
- Azure Update Manager update sources/types (drivers view-only; third-party via WSUS): https://learn.microsoft.com/en-us/azure/update-manager/support-matrix
- Azure Update Manager pricing: https://azure.microsoft.com/en-us/pricing/details/azure-update-management-center/
- Windows Server Management enabled by Azure Arc (SA attestation benefits): https://learn.microsoft.com/azure/azure-arc/servers/windows-server-management-overview?tabs=portal
- Arc Connected Machine agent network requirements (locale variant as returned): https://learn.microsoft.com/ka-ge/Azure/azure-arc/servers/network-requirements
- ConfigMgr software update prerequisites (WSUS required for SUP; locale variant as returned): https://learn.microsoft.com/lt-lt/intune/configmgr/sum/plan-design/prerequisites-for-software-updates
- WSUS standalone deprecated / ConfigMgr SUP not deprecated: https://learn.microsoft.com/en-us/windows-365/enterprise/windows-365-deployment-guidance-updates
- Intune compliance overview: https://learn.microsoft.com/en-us/intune/device-security/compliance/overview
- Delivery Optimization (locale variant as returned): https://learn.microsoft.com/lt-lt/windows/deployment/do/waas-delivery-optimization
- Discussion prompt: Vineesh Babu, https://lnkd.in/p/gU5zjfSN

## Accuracy notes / dropped or corrected claims

- CONFIRMED with caveat: "WSUS not in Windows Server 2028" — Learn states the role is removed in Server 2028, but Server 2028 is in preview and removal plans can change; WSUS on Server 2025/earlier remains supported per lifecycle and can manage updates to Server 2028. Never publish the 2028 claim without the preview caveat.
- CORRECTED: "Autopatch keeps servers and devices updated" — Autopatch supported editions are Windows 10/11 client (incl. IoT Enterprise, LTSC quality-only). Servers go to AUM/Arc.
- CORRECTED: "Intune with Windows Server management capabilities expanding" as a patching path — no Learn source supports Intune as the server patching tool of record; Microsoft's stated split is Intune/Autopatch clients, AUM servers. Dropped as a migration path.
- CORRECTED: "Azure Update Manager primary successor" without qualification — AUM orchestrates from the machine's configured source, doesn't host updates, can't install drivers, third-party Windows updates require WSUS publishing. Included with those limits.
- DROPPED: exact Server 2025 end-of-support day (Learn surfaces differ by a day across lifecycle/release-info pages) — sheet says November 2034; verify exact date at publish if a day is needed.
- DROPPED: any shipped Microsoft replacement for air-gapped patching — Learn only states investment + TAP previews. Sheet keeps export/import WSUS as today's answer.
- HELD: Intune maintenance windows described from Learn docs (Win11 24H2 KB5077181/build 26100.7840+); GA/preview label not asserted beyond "now supports" in What's New week of Dec 14, 2026 — re-verify label at publish.

---

## LinkedIn draft (not posted)

Vineesh Babu asked the right WSUS question this week: what's actually replacing it?

Short answer most posts skip: there is no single replacement. There's a split.

First, say the status exactly. WSUS was deprecated in September 2024 — no new features, but supported for production and still receiving security updates. Microsoft Learn now lists the WSUS role as removed in Windows Server 2028. Server 2028 is in preview, plans can change, and WSUS on Server 2025 stays supported through its lifecycle, to November 2034 — and can still patch Server 2028. Deprecated is not discontinued, and 2028 is not a cliff.

The end state Microsoft is pointing at:

Endpoints: Intune update rings or Windows Autopatch. Deferrals, deadlines, grace periods, driver policies, and now maintenance windows for kiosks and shared devices — remembering a window controls when actions can begin, not when they finish.

Servers: Azure Update Manager, with Azure Arc for on-prem and multicloud. Scheduled patching, classifications, reboot settings, one compliance pane. Two limits to plan around: AUM orchestrates from the machine's configured source, it doesn't host updates — and it can't install driver updates. Third-party server updates still come through WSUS publishing unless you replace that path.

Isolated estates: WSUS export/import is still the supported answer today. Microsoft says it's invested in disconnected scenarios, previews via TAP — that's intent, not a shipped replacement. Air-gapped plants and labs need a plan based on what exists.

And two corrections I keep seeing: Autopatch is a Windows client service, it doesn't patch your server estate. Intune isn't becoming your server patcher either. Clients to Intune/Autopatch, servers to AUM/Arc — that's Microsoft's own split from the deprecation announcement.

The migration mistake isn't picking the wrong tool. It's decommissioning WSUS before inventorying what it quietly handled: downstream bandwidth, disconnected segments, driver and third-party coverage, the ConfigMgr software update point sitting on top of it, and the one report your auditor reads.

Full split-estate cheat sheet — model table, pilot order, keep-vs-cloud decision tree, runbook checklist — is on The Endpoint Admin. I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me and tell me what's undocumented. Pricing on request.

Admins: are you keeping a small WSUS footprint for the exceptions, or going fully cloud even for isolated sites?

#MicrosoftIntune #EndpointManagement #WindowsServer #Azure #PatchManagement

## First comment (not posted)

Full cheat sheet on The Endpoint Admin: https://muse.ai/s/the-endpoint-admin-sxa7d4xmqxiuxlk/9k4ay6vBbqiXbrZhuCLQlQObj12khUA6NxBhDLlQHO8

Credit to Vineesh Babu for the discussion prompt: https://lnkd.in/p/gU5zjfSN

I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me and tell me what's undocumented. Pricing on request.
