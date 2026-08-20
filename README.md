# SIEM Home Lab

![Lab Architecture Diagram](Images/topology_v3.png)

A security information and event management (SIEM) home lab environment for testing and learning security monitoring, detection, and incident response.

## Overview

This project builds a complete SIEM homelab environment using virtual machines to simulate realistic security monitoring scenarios. The lab provides an isolated environment for testing security tools, detection rules, and incident response procedures.

## Current Components

- **Wazuh SIEM Platform** - Central security monitoring and log management
- **Virtual Machine Infrastructure** - QEMU/KVM with virt-manager on Fedora host
- **Network Setup** - Isolated NAT network for safe security testing
- **Target Systems** - Including DVWA for web application security testing

## Documentation & Project Modules

- [x] **[01 - Foundational VM and Network Setup](docs/01_foundational_vm_and_networkin_setup.md)** - KVM/virt-manager setup, isolated NAT network, static IP configuration.
- [x] **[02 - Wazuh SIEM Installation](docs/02_WAZUH_Install.md)** - Wazuh 4.14 Manager deployment, agent enrollment on Ubuntu, Kali, and Windows.
- [x] **[03 - Directory Monitoring & File Integrity (FIM)](docs/03_directory_monitoring_and_file_integrity.md)** - Real-time file integrity monitoring (`syscheck`) on `/etc`, `/var/www/html`, and Windows system folders.
- [x] **[04 - Telemetry Enrichment & Attack Simulation](docs/04_telemetry_and_attack_simulation.md)** - Sysmon deployment, HTTP brute-forcing on DVWA, encoded PowerShell payloads, and Nmap port scanning.
- [ ] **[05 - Custom Detection Rules & MITRE Mapping](docs/05_custom_rules_and_mitre_mapping.md)** - Custom XML rule creation (`local_rules.xml`), severity tuning, and mapping to MITRE ATT&CK techniques. *Ongoing.*
- [ ] **[06 - SOC Incident Investigation Report](docs/06_soc_incident_report.md)** - Real-world SOC triage report covering payload decoding, timeline, MITRE mapping, and containment. *Ongoing.*

## Architecture

![Lab Architecture Diagram](Images/topology_v3.png)

The lab uses a multi-VM architecture on an isolated NAT network:

| Host / VM            | IP Address        | OS            | Role & Services                                   |
|:-------------------- |:----------------- |:------------- |:------------------------------------------------- |
| **Wazuh Manager**    | `192.168.122.100` | Ubuntu Server | SIEM Indexer, Dashboard, Web Target (DVWA :8081)  |
| **Windows Endpoint** | `192.168.122.102` | Windows 10    | Wazuh Agent, Sysmon, Event Log Monitoring         |
| **Attacker Host**    | `192.168.122.103` | Kali Linux    | Attack Simulation (Nmap, Hydra, Payload Delivery) |
| **Gateway**          | `192.168.122.1`   | Fedora Host   | Isolated NAT Gateway                              |

---

## ⚡ Quick Start & Workflow

To follow along or recreate this lab:

1. Start with [docs/01_foundational_vm_and_networkin_setup.md](docs/01_foundational_vm_and_networkin_setup.md) to set up your KVM environment.
2. Follow [docs/02_WAZUH_Install.md](docs/02_WAZUH_Install.md) to deploy Wazuh.
3. Start hands-on testing with [docs/03_directory_monitoring_and_file_integrity.md](docs/03_directory_monitoring_and_file_integrity.md) for File Integrity Monitoring!