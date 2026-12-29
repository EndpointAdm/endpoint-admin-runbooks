# Server 2016 EOS: find what's still pointing at it
Dec 28, 2026 · The Endpoint Admin cheat sheet · LinkedIn held

Windows Server 2016 reaches end of support **January 12, 2027**. After that date, no regular security updates, non-security fixes, or technical support (Microsoft Tech Community, Dec 17, 2026). Extended Security Updates (ESU) are a paid bridge — critical/important security updates up to three years through January 2030, no new features or non-security fixes, billing from January 13, 2027. ESU is a dated bridge, not a destination.

## 1. Inventory — every box, named owner
- Every 2016 server: AD/DC (note FSMO roles), DNS, DHCP, file/print, app, other roles
- Owner named per box — "IT" is not an owner
- Edition noted: ESU eligibility is Standard/Datacenter; plan other editions as January 12, 2027 final

## 2. Dependencies pointing at its IP/name
- LDAP binds and LDAPS certificates
- DNS forwarders / conditional forwarders, DHCP scopes and options (DNS, NTP, PXE)
- RADIUS/NPS, scheduled tasks, service accounts
- Line-of-business apps hard-coded to name/IP

## 3. Decide per box
Upgrade (supported path toward Windows Server 2025 where app/hardware allow), migrate the role, retire, or ESU as a dated bridge with an exit date written down. Enrollment path depends on where it runs: Azure VM opt-in, or Azure Arc-enabled ESU for on-premises/other clouds (Software Assurance / SPLA / Server Subscription required per Microsoft).

## 4. DC-specific
Replication health first, SYSVOL, time source, demote order planned, functional level raised only after the last old DC is gone.

## 5. Evidence pack
Inventory + dependency list + decision/date per server, so January isn't a surprise ticket.

Cross-links: WSUS-to-cloud patching sheet (split estate), Assignment filters sheet, Update rings sheet.
CTA: I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365. Fixed scope, quoted per project. Message me and tell me what's undocumented. Pricing on request.
Sources: https://techcommunity.microsoft.com/blog/windowsservernewsandbestpractices/ready-for-january-12-2027-prepare-for-your-windows-server-2016-end-of-support/4583435
