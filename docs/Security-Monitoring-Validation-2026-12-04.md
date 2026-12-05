# Security monitoring validation — 2026-12-04

Evidence: operator-supplied command output and dashboard results, not a live audit.

## Domain controller audit migration

An initially unlinked dedicated auditing GPO was linked to the domain controller OU. Advanced audit precedence initially removed ten previously effective subcategories; these were restored. Both controllers returned matching audit policy results with 21 enabled subcategories, preserving the original coverage and adding six categories. Authentication failure, process creation and directory change policies were enabled. Directory change auditing still requires appropriate SACLs; command-line enrichment remains unverified.

A shared PowerShell auditing policy was applied to the workstation and controllers. Benign process discovery triggered Wazuh rule 91815 on all three. Sysmon was installed on both controllers and indexed alerts were observed. NTP hierarchy was verified; local timezone correction was proposed but not confirmed.

## Defensive exercise readiness

- [ ] Confirm persistent manager resource settings and validate Compose without recreating services.
- [ ] Verify clock display settings, raw module logging collection, and retention.
- [ ] Confirm agent health, baseline resource usage and event ingestion with benign test activity.
- [ ] Inventory virtualization capacity and prepare a clean disposable standalone test VM, not a domain member.
- [ ] Verify isolation from trusted networks, identity services, storage, management and external networks; keep protective controls enabled.
- [ ] Disable shared folders and host resource redirection; use synthetic identities only.
- [ ] Preserve original incident evidence privately; hash and label copies, never publish raw messages or suspicious links.
- [ ] Use passive intelligence, offline static review and harmless simulations; no unknown payload execution in the AD lab.
- [ ] Record observations, expected vs actual alerts, evidence references, timestamps and corrective actions.

See [Wazuh monitoring record](../infrastructure/wazuh.md). No live infrastructure changes or sample execution are implied by this documentation.
