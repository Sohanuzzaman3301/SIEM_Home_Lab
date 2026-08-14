# SOC Incident Investigation Report

**Incident ID:** INC-2026-0729-01  
**Severity:** HIGH / CRITICAL  
**Status:** Closed / Resolved  
**Analyst:** Entry-Level SOC Analyst  
**Date/Time:** 2026-07-29 T15:45:00 UTC  

---

## 📌 1. Executive Summary

On July 29, 2026, at 15:45 UTC, the Wazuh SIEM platform generated high-severity alerts (`Rule 100003` - Level 12) indicating an encoded PowerShell command execution on internal endpoint **Windows 10 VM** (`192.168.122.102`). 

Subsequent investigation confirmed that an attacker machine (`192.168.122.103`) executed reconnaissance commands via Base64 obfuscated PowerShell. The activity was isolated, host compromise was mitigated, and endpoint isolation procedures were documented.

---

## 🔍 2. Incident Details & Telemetry Data

### Affected Assets

- **Host Name:** `WIN-TARGET-01`
- **IP Address:** `192.168.122.102`
- **OS:** Windows 10 Pro
- **User Account:** `WIN-TARGET-01\User`

### Attacker Information

- **Attacker IP Address:** `192.168.122.103` (Kali Linux VM)
- **Attack Vector:** Remote Command Execution / Encoded Payload

---

## ⏱️ 3. Timeline of Events

| Timestamp (UTC) | Source / Component       | Event Description                                                          |
|:--------------- |:------------------------ |:-------------------------------------------------------------------------- |
| `15:44:12`      | Kali (`192.168.122.103`) | Network port scan targeting Win10 (`192.168.122.102`)                      |
| `15:45:00`      | Sysmon Event ID 1        | `powershell.exe` spawned with argument `-e V2hvYW1pOyBpcGNvbmZpZyAvYWxs`   |
| `15:45:01`      | Wazuh SIEM               | `Rule 100003` triggered (Severity Level 12 - Encoded PowerShell Execution) |
| `15:47:30`      | SOC Analyst              | Alert acknowledged, triage started. Decoded payload string.                |
| `15:52:00`      | SOC Analyst              | Confirmed execution scope (`whoami`, `ipconfig /all`). Host isolated.      |

---

## 🧬 4. Forensics & Log Evidence Analysis

### Decoded Payload Analysis

The Sysmon process creation event logged the command string:
`powershell.exe -e V2hvYW1pOyBpcGNvbmZpZyAvYWxs`

Base64 Decoding:

```text
Encoded Input: V2hvYW1pOyBpcGNvbmZpZyAvYWxs
Decoded UTF-16LE Output: whoami; ipconfig /all
```

**Analyst Assessment:** The attacker attempted initial discovery (reconnaissance) to verify execution context and network interface configurations on the target host.

---

## 🏷️ 5. MITRE ATT&CK Mapping

| Tactic              | Technique                                   | ID                                                          | Description                                                   |
|:------------------- |:------------------------------------------- |:----------------------------------------------------------- |:------------------------------------------------------------- |
| **Execution**       | Command & Scripting Interpreter: PowerShell | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | Executed PowerShell binary to run script instructions         |
| **Defense Evasion** | Obfuscated Files or Information             | [T1027](https://attack.mitre.org/techniques/T1027/)         | Used Base64 encoding parameter (`-e`) to evade string filters |
| **Discovery**       | System Information Discovery                | [T1082](https://attack.mitre.org/techniques/T1082/)         | Executed `ipconfig /all` to map network settings              |

---

## 🛠️ 6. Containment & Remediation Actions

1. **Host Isolation**: Disconnected `192.168.122.102` from the internal network segment.
2. **Credential Reset**: Flagged user account `WIN-TARGET-01\User` for forced password reset.
3. **Process Termination**: Terminated parent and child PowerShell sessions.
4. **SIEM Rule Tuning**: Verified `Rule 100003` fired correctly and verified active response scripts can automatically isolate endpoints upon Level 12+ alerts.

---

## 💡 7. Lessons Learned & Recommendations

1. **Implement Script Block Logging**: Enable PowerShell Audit Policy (Event ID 4104) to capture full script blocks even if Base64 obfuscated.
2. **Constrained Language Mode**: Enforce PowerShell Constrained Language Mode via AppLocker/WDAC to prevent unauthenticated API calls.
3. **Automate Active Response**: Enable Wazuh Active Response to trigger firewall block rules automatically when rule severity >= 12.
