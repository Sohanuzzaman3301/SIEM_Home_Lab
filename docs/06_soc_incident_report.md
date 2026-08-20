# SOC Incident Investigation Report

**Incident ID:** INC-2026-0729-01  
**Severity:** HIGH / CRITICAL  
**Status:** Closed / Resolved  
**Analyst:** Entry-Level SOC Analyst  
**Date/Time:** 2026-07-29 T15:45:00 UTC  

---

## What I Did

### Alert & Initial Scope

At 15:45 UTC on July 29, 2026, the Wazuh SIEM platform generated high-severity alerts (`Rule 100003` - Level 12) indicating an encoded PowerShell command execution on internal endpoint **Windows 10 VM** (`192.168.122.102`).

### Affected Assets

- **Host Name:** `WIN-TARGET-01`
- **IP Address:** `192.168.122.102`
- **OS:** Windows 10 Pro
- **User Account:** `WIN-TARGET-01\User`

### Attacker Information

- **Attacker IP Address:** `192.168.122.103` (Kali Linux VM)
- **Attack Vector:** Remote Command Execution / Encoded Payload

### Investigation Timeline

| Timestamp (UTC) | Source / Component       | Event Description                                                          |
|:--------------- |:------------------------ |:-------------------------------------------------------------------------- |
| `15:44:12`      | Kali (`192.168.122.103`) | Network port scan targeting Win10 (`192.168.122.102`)                      |
| `15:45:00`      | Sysmon Event ID 1        | `powershell.exe` spawned with argument `-e V2hvYW1pOyBpcGNvbmZpZyAvYWxs`   |
| `15:45:01`      | Wazuh SIEM               | `Rule 100003` triggered (Severity Level 12 - Encoded PowerShell Execution) |
| `15:47:30`      | SOC Analyst              | Alert acknowledged, triage started. Decoded payload string.                |
| `15:52:00`      | SOC Analyst              | Confirmed execution scope (`whoami`, `ipconfig /all`). Host isolated.      |

### Forensics & Log Evidence

The Sysmon process creation event logged the command string:
`powershell.exe -e V2hvYW1pOyBpcGNvbmZpZyAvYWxs`

Base64 Decoding:

```text
Encoded Input: V2hvYW1pOyBpcGNvbmZpZyAvYWxs
Decoded UTF-16LE Output: whoami; ipconfig /all
```

**Analyst Assessment:** The attacker attempted initial discovery (reconnaissance) to verify execution context and network interface configurations on the target host.

### MITRE ATT&CK Mapping

| Tactic              | Technique                                   | ID                                                          | Description                                                   |
|:------------------- |:------------------------------------------- |:----------------------------------------------------------- |:------------------------------------------------------------- |
| **Execution**       | Command & Scripting Interpreter: PowerShell | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | Executed PowerShell binary to run script instructions         |
| **Defense Evasion** | Obfuscated Files or Information             | [T1027](https://attack.mitre.org/techniques/T1027/)         | Used Base64 encoding parameter (`-e`) to evade string filters |
| **Discovery**       | System Information Discovery                | [T1082](https://attack.mitre.org/techniques/T1082/)         | Executed `ipconfig /all` to map network settings              |

---

## What Broke

- An attacker machine (`192.168.122.103`) performed a **network port scan** on the Windows 10 endpoint, then executed **reconnaissance commands via Base64-obfuscated PowerShell** (`whoami; ipconfig /all`).
- The obfuscation bypassed basic string-based filters — the payload had to be decoded from Base64 to understand what ran on the host.
- Scope: discovery only (no lateral movement, data exfiltration, or persistence observed). Host compromise was confirmed as the execution succeeded on the endpoint.

---

## How I Fixed It

Containment & Remediation:

1. **Host Isolation**: Disconnected `192.168.122.102` from the internal network segment.
2. **Credential Reset**: Flagged user account `WIN-TARGET-01\User` for forced password reset.
3. **Process Termination**: Terminated parent and child PowerShell sessions.
4. **SIEM Rule Tuning**: Verified `Rule 100003` fired correctly and verified active response scripts can automatically isolate endpoints upon Level 12+ alerts.

---

## What I Learned

1. **Implement Script Block Logging**: Enable PowerShell Audit Policy (Event ID 4104) to capture full script blocks even if Base64 obfuscated.
2. **Constrained Language Mode**: Enforce PowerShell Constrained Language Mode via AppLocker/WDAC to prevent unauthenticated API calls.
3. **Automate Active Response**: Enable Wazuh Active Response to trigger firewall block rules automatically when rule severity >= 12.

---

## SOC Relevance

- **Full incident lifecycle in one report**: alert → acknowledge → triage → decode → scope → contain → remediate → learn. This is the exact loop a Tier-1 SOC analyst runs on every escalation.
- **Decoding obfuscation is core triage**: Base64 payload decoding turned an opaque `-e` argument into a clear `whoami; ipconfig /all` — recon, not exfiltration.
- **Correlating the chain**: the port scan at `15:44:12` followed by process creation at `15:45:00` shows attacker methodology (recon → exploit → discover), which is how SOC analysts connect events into a story.
- **The MITRE mapping** (T1059.001 execution, T1027 evasion, T1082 discovery) is how the incident gets communicated to the wider team in a standard language.
- **Active response automation** (auto-isolate on Level 12+) is the difference between a SOC that observes and a SOC that responds.
- **Written report as the deliverable**: a closed-out incident with timeline, evidence, and lessons is the artifact a junior SOC analyst produces — and this is that artifact.