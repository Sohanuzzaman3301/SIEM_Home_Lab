# SIEM Home Lab Writeup

## Overview
7-stage homelab progressing from network/host visibility to SOAR and threat intelligence, demonstrating L1/L2 SOC analyst skills.

## Architecture
- **SIEM**: Wazuh (manager + indexer + dashboard)
- **NIDS**: Suricata (custom signatures)
- **Endpoint**: Sysmon + Wazuh agents (Windows), Wazuh agents (Ubuntu/Kali)
- **Automation**: Wazuh Active Response → Shuffle SOAR (Stage 7)
- **Threat Intel**: VirusTotal, CDB lists, OpenCTI (Stage 7)

## Stages

### Stage 1 — Foundations (Network + Host Visibility)
- Windows Defender Firewall logging + forwarding
- Suricata NIDS on SPAN/mirror port
- Wazuh SIEM collecting & correlating
- **Deliverable**: Architecture diagram, firewall/IDS/SIEM config, baseline dashboards

### Stage 2 — Detection Engineering
- Custom Wazuh rules & decoders
- Custom Suricata signatures
- Correlation logic, noise reduction
- **Deliverable**: Rule examples, before/after noise metrics, MITRE mapping

### Stage 3 — Automated Response
- Wazuh Active Response on high-severity alerts
- Constrained actions (block IP, kill process, quarantine)
- **Deliverable**: Active response configs, test results, safety controls

### Stage 4 — Wazuh In Depth
- Agents, decoders, rules deep dive
- FIM (File Integrity Monitoring)
- SCA (Security Configuration Assessment)
- Vulnerability detection
- API & reporting
- **Deliverable**: Module configs, scan reports, API usage examples

### Stage 5 — Threat Intelligence
- VirusTotal file reputation enrichment
- CDB lists for indicator matching
- MITRE ATT&CK technique mapping
- **Deliverable**: Enrichment pipeline, matched alerts, ATT&CK coverage map

### Stage 6 — Endpoint Visibility & Incident Response
- Sysmon deep telemetry (SwiftOnSecurity config)
- IR process: triage → document → escalate
- End-to-end investigation walkthrough
- **Deliverable**: Sysmon config, IR runbook, case study

### Stage 7 — Automation & Advanced Tooling (Planned)
- Shuffle SOAR playbooks
- OpenCTI threat intelligence platform
- n8n workflow automation
- Proxmox dedicated infrastructure
- **Deliverable**: Playbook examples, OpenCTI setup, architecture evolution

## Testing & Validation
| Stage | Test Cases | Status |
|-------|------------|--------|
| 1 | Firewall blocks, Suricata alerts, Wazuh ingestion | [ ] |
| 2 | Custom rule triggers, false positive reduction | [ ] |
| 3 | Active response actions execute safely | [ ] |
| 4 | FIM/SCA/vuln scans produce findings | [ ] |
| 5 | VT enrichment, CDB matches, ATT&CK tags | [ ] |
| 6 | Sysmon events, IR case completed | [ ] |
| 7 | SOAR playbook runs, OpenCTI feeds ingest | [ ] |

## Lessons Learned
- 

## Future Improvements
- [ ] 
- [ ] 
- [ ] 
