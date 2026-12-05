# Wazuh and UniFi Security Telemetry

Status documented 2026-11-13 from the November 5–6 setup and test records.
This update reviews recorded results; it does not inspect the running hosts.

## Implemented path

```text
UCG Fiber syslog export
    -> Infra01 rsyslog receiver
    -> filtered Security/Audit CEF events
    -> Wazuh Agent forwarding
    -> Wazuh Manager on Infra02 (Docker)
    -> indexer -> Wazuh dashboard
```

The setup record confirms an indexed level-4 test alert associated with
Infra01. This establishes receipt, filtering, forwarding, decoding, alert
generation, and visibility in the dashboard for the tested audit event.
It does not establish coverage of all gateway events or all lab endpoints.

## Decoder and rule validation

| Item | Recorded result |
|---|---|
| Custom decoder | `unifi-cef` recognizes the UniFi CEF header |
| Rule `100201` | IDS/IPS “Threat detected and blocked” test generates level 7 |
| Rule `100202` | Audit-event test generates level 4; indexed dashboard result recorded |
| Source IP extraction | Combined header/source-IP decoder test extracts `srcip` successfully |
| Additional IDS fields | Work in progress; full extraction and live rollout not confirmed |

The latest returned `wazuh-logtest` output contains the event ID, event name,
vendor severity, source IP, and the expected rule `100201` result. Earlier
sibling-decoder attempts matched the header but failed to extract the extra
network fields. A combined expression was then proposed for protocol, ports,
action, destination, and signature fields; its result is not in the available
record. Test-file edits must not be described as a completed Manager rollout.

UniFi CEF severity and Wazuh rule level are separate values. The recorded
integration preserves the distinction rather than treating them as equivalent.

## Outstanding work

- Complete extraction tests against representative full IDS/IPS and audit events,
  including events with optional or missing fields.
- Validate configuration, deploy the completed decoder, and confirm a new
  indexed alert contains the expected fields.
- Test administrative-access event `544` handling.
- Tune repetitive P2P signature `2008581` without losing useful detections.
- Confirm rotation and retention for raw syslog and filtered CEF files on Infra01.
- Inventory endpoint agents, persistent volumes, image versions, backup coverage,
  and alert routing before claiming broader SIEM coverage.

Decoder/rule files have not been copied into Git because the final live
configuration is not established. Raw events and endpoint identifiers are
omitted; only the integration structure and test outcomes are documented.

## 2026-12-04 — Windows SOC validation

Operator-supplied command output and dashboard evidence, not a live audit. Times in the session were Eastern unless the source displayed Pacific or UTC.

- Wazuh manager/indexer/dashboard 4.14.9; agents 002 WIN11-01, 003 DC01 and 004 DC02 active alongside Infra01. Separate windows-workstations and windows-domain-controllers groups; centralized configuration validated and DC synchronization confirmed.
- Workstation Sysmon already installed; Sysmon64 started on both DCs. Indexed Sysmon-filtered exports contained 35 alerts per DC (70 total); underlying process attribution was not established by the summarized exports.
- PowerShell module and script-block auditing enabled through a reusable GPO. Local 4103 and 4104 verified on workstation; rule 91815 (level 4, MITRE T1057 Process Discovery) indexed on all three systems after benign Get-Process tests. Raw 4103 forwarding/indexing remains unverified.
- Workstation EICAR test blocked on access by Defender real-time protection. Event 1116 / rule 62123 (level 12) and event 1117 / rule 62124 (level 3) indexed; quarantine succeeded with zero error code. Detection at 22:30:39, quarantine at 22:31:09; corresponding manager alert timestamps approximately two seconds later. This is a harmless test, not live malware. Routine scan start/finish alerts also verified.
- DC native security and process creation alerts indexed on both hosts (exports: 15 authentication and 52 process creation alerts); specific Kerberos/NTLM IDs and directory-change SACL coverage still require validation.
- Manager live memory limit raised to 2.5 GiB with memory-plus-swap limit equal to memory. Utilization fell from 90.82% to 72.67% without a container restart; zero OOM kills reported. Cumulative hard-limit events warrant monitoring. Host reported 4.2 GiB available RAM and 191 GB free disk before adjustment; vulnerability feed accounted for approximately 14 GiB of the queue directory, not evidence of an event backlog.
- Compose still showed the previous 2 GiB manager limit when checked; editing and validation were requested but not evidenced. Verify persistent settings before recreation.
- Current containment remains unverified. Do not infer isolation from successful agent connectivity. Keep unknown samples out of the AD environment and retain protective controls.

See [AD audit validation](active-directory.md#2026-12-04--enhanced-audit-baseline) for the policy migration and [roadmap](../docs/Roadmap.md) for remaining checks.
