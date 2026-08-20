# Directory Monitoring & File Integrity Monitoring (FIM)

A SIEM is only useful if it notices when the files it is watching change. Wazuh's **File Integrity Monitoring (FIM)** module (`syscheck`) monitors designated directories and files for additions, deletions, and modifications, comparing cryptographic checksums against a baseline.

This document details how real-time FIM (`syscheck`) was configured across endpoints, how alerting was verified, and how the exported alert data was analyzed.

---

## What I Did

### Configured FIM (`syscheck`) Across Endpoints

`syscheck` runs on every Wazuh agent and continuously scans configured paths:

- Detects files **added**, **deleted**, or **modified**.
- Computes a cryptographic checksum (MD5/SHA1/SHA256) for each watched file.
- Flags **integrity checksum changes** against the stored baseline.
- Supports **real-time monitoring** using OS filesystem audit facilities (Linux inotify, Windows ReadDirectoryChangesW).

| Event Type                 | Rule ID | Default Level | Meaning                                  |
|:-------------------------- |:------- |:------------- |:---------------------------------------- |
| File added                 | `554`   | 5             | New file appeared in a watched directory |
| File deleted               | `553`   | 7             | A watched file was removed               |
| Integrity checksum changed | `550`   | 7             | File content changed since baseline      |

**Linux Agent (`/var/ossec/etc/ossec.conf`) — Ubuntu Server.** Monitor system configuration and the public web root (DVWA target):

```xml
<syscheck>
  <directories check_all="yes">/etc</directories>
  <directories check_all="yes">/var/www/html</directories>
  <directories check_all="yes">/bin, /sbin</directories>
</syscheck>
```

**Windows Agent (`C:\Program Files (x86)\ossec-agent\ossec.conf`) — Windows 10.** Monitor Windows system folders and a dedicated test directory:

```xml
<syscheck>
  <directories check_all="yes">C:\Windows\System32\drivers\etc</directories>
  <directories check_all="yes">C:\Users</directories>
  <directories check_all="yes">C:\Program Files</directories>
</syscheck>
```

After editing, restart the agent:

```bash
sudo systemctl restart wazuh-agent   # Linux
```

```powershell
Restart-Service wazuh-agent           # Windows
```

### Tested FIM Detection

**Windows 10 VM** (`192.168.122.102`) — simulate malware dropping/replacing scripts:

```powershell
New-Item -Path "C:\Users\win_lab_pc\test\new text document.txt" -ItemType File
# rename/recreate file to simulate staged malware dropper
```

**Ubuntu Server** (`192.168.122.100`) — simulate a web shell drop into the DVWA web root:

```bash
touch /var/www/html/DVWA/newbackdoor.test
```

Expected alert events in the Wazuh Dashboard within seconds:

- `Rule 554` — File added to the system.
- `Rule 553` — File deleted.
- `Rule 550` — Integrity checksum changed.

### Verified Alerts in the Dashboard

1. Open the **Discover** tab → `wazuh-alerts-*` index.
2. Filter by `agent.name: DESKTOP-CJD72P2` (Windows) or `agent.name: ubuntu-lab*` (Ubuntu).
3. Filter by `rule.id: 550, 553, 554`.
4. Review the `syscheck.path` field to confirm the exact file that triggered the event.

![FIM Alerts Dashboard](images/03_fim_alerts_dashboard.png)

![FIM Realtime Monitoring](images/03_fim_realtime_monitoring.png)

### Analyzed the Exported Alert Data

Alerts were exported from the Wazuh Dashboard as CSV for offline review. See
[`logs_and_files/file_integrity_exported_csv.csv`](logs_and_files/file_integrity_exported_csv.csv).

**Key observations from the exported data (2026-07-29):**

| Timestamp  | Agent           | Path                                                   | Event    | Rule  | Level |
|:---------- |:--------------- |:------------------------------------------------------ |:-------- |:----- |:----- |
| `23:01:50` | DESKTOP-CJD72P2 | `c:\windows\system32\drivers\etc\hosts`                | modified | `550` | 7     |
| `20:56:46` | DESKTOP-CJD72P2 | `c:\users\win_lab_pc\test\test_widows_malware.ps1.txt` | added    | `554` | 5     |
| `20:56:46` | DESKTOP-CJD72P2 | `c:\users\win_lab_pc\test\test_widows_malware.ps.txt`  | deleted  | `553` | 7     |
| `20:56:36` | DESKTOP-CJD72P2 | `c:\users\win_lab_pc\test\test_widows_malware.ps.txt`  | added    | `554` | 5     |
| `20:56:27` | DESKTOP-CJD72P2 | `c:\users\win_lab_pc\test\test_widows_malware.p.txt`   | added    | `554` | 5     |
| `20:56:27` | DESKTOP-CJD72P2 | `c:\users\win_lab_pc\test\new text document.txt`       | deleted  | `553` | 7     |
| `20:56:13` | DESKTOP-CJD72P2 | `c:\users\win_lab_pc\test\new text document.txt`       | added    | `554` | 5     |
| `17:09:21` | ubuntu-lab      | `/var/www/html/DVWA/newbackdoor.test`                  | added    | `554` | 5     |
| `17:03:53` | ubuntu-lab      | `/var/www/html/DVWA/newbackdoor.pl`                    | added    | `554` | 5     |

---

## What Broke & How I Fixed It

1. **Default FIM scan interval (12h) was too slow for incident response.** FIM alerts appeared within seconds only after switching to **real-time monitoring**. Fix: use real-time mode for watched paths.

2. **Level 5 noise from routine file additions.** Ordinary file activity in watched directories produced baseline noise. Fix: pair FIM with higher-severity custom rules (see Phase 04: Custom Detection Rules) that react to *specific* paths and file types (e.g. `.php` web shells in `/var/www/html`).

3. **The hosts file modification (`550`, Level 7) was the one event worth reviewing.** `C:\Windows\System32\drivers\etc\hosts` is a classic persistence/hijacking target, and it was the highest-severity event in the export. Unlike the test artifacts, this change was *not* confirmed as deliberate — it is the one event an analyst must verify was authorized.

> **Note:** The analyzed events were deliberate test artifacts used to validate FIM alerting. The `hosts` file modification, however, is the one event worth reviewing to confirm it was an authorized change.

---

## What I Learned

1. **Real-time vs scheduled**: FIM alerts appeared within seconds using real-time monitoring; the default scheduled interval (every 12h) is too slow for incident response.

2. **Coverage gaps matter**: The `hosts` file event shows that default Windows agent config already watches critical paths; extending watches to `C:\Users` surfaces dropper staging activity.

3. **Baseline noise**: Expect Level 5 noise from routine file additions — pair FIM with higher-severity custom rules (see Phase 04: Custom Detection Rules) that react to *specific* paths and file types.

4. **Recognizing attacker patterns in FIM data**:

   - The **malware-style file naming on Windows** (`554`/`553`) — the rapid add/delete cycle of `test_widows_malware.*` files in `C:\Users\win_lab_pc\test\` matches a **dropper staging pattern**: a file is written, renamed, and removed in quick succession. FIM caught each stage.
   - **Suspicious files in the web root** (`554`) — `newbackdoor.pl` and `newbackdoor.test` appearing in `/var/www/html/DVWA/` are characteristic of **web shell reconnaissance**. While not immediately executable (`.test` extension), presence in the public web root is a red flag.

---

## SOC Relevance

- **Dropper staging detection**: FIM caught a write → rename → delete cycle that matches how malware droppers stage payloads on disk — visibility a SOC needs on endpoints.
- **Persistence/hijack detection**: the hosts file change (Level 7) is a classic persistence technique; FIM flags the tampering a SOC must investigate.
- **Web shell visibility**: files appearing in the public web root are the earliest sign of web shell reconnaissance, before any execution.
- **The triage filter workflow** (by `agent.name` + `rule.id` + `syscheck.path`) is exactly how a Tier-1 SOC pivots from an alert to the specific file on a specific host.

---

## Next Steps

FIM provides raw visibility into file changes; the next phase (**04 - Telemetry Enrichment & Attack Simulation**) extends endpoint telemetry with Sysmon, executes realistic attack scenarios from Kali, and then **05** turns the observed FIM gaps into custom detection rules with MITRE ATT&CK mapping.
