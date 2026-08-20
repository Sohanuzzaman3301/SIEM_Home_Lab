# Telemetry Enrichment & Attack Simulation

To transform a basic log collector into an effective Security Operations Center (SOC) monitoring platform, endpoints must collect rich telemetry, and security analysts must test detections against realistic attack techniques.

This document details how telemetry (Sysmon, Syslog, Web server logs) was configured across endpoints and how three distinct attack scenarios were executed from Kali Linux to test Wazuh detection capabilities.

---

## What I Did

### Step 1: Enriched Telemetry Across Endpoints

**Windows Endpoint Telemetry (Sysmon).** Standard Windows Event Logs miss process command-line arguments and network connections — **Sysmon (System Monitor)** fills this gap.

1. Downloaded Sysmon on the Windows 10 VM (`192.168.122.102`).
2. Downloaded SwiftOnSecurity's optimized Sysmon configuration XML:

   ```powershell
   Invoke-WebRequest -Uri "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml" -OutFile "sysmonconfig.xml"
   ```

3. Installed Sysmon:

   ```powershell
   .\Sysmon64.exe -accepteula -i sysmonconfig.xml
   ```

4. Configured the Wazuh Windows Agent (`C:\Program Files (x86)\ossec-agent\ossec.conf`) to forward Sysmon logs:

   ```xml
   <localfile>
     <location>Microsoft-Windows-Sysmon/Operational</location>
     <log_format>eventchannel</log_format>
   </localfile>
   ```

5. Restarted the Wazuh Agent service.

**Linux Web & System Telemetry (Ubuntu Server).** Ensured Apache/DVWA logs and Auth logs are ingested by Wazuh (`/var/ossec/etc/ossec.conf`):

```xml
<localfile>
  <location>/var/log/apache2/access.log</location>
  <log_format>apache</log_format>
</localfile>

<localfile>
  <location>/var/log/apache2/error.log</location>
  <log_format>apache</log_format>
</localfile>

<localfile>
  <location>/var/log/auth.log</location>
  <log_format>syslog</log_format>
</localfile>
```

### Step 2: Executed Attack Simulations from Kali Linux

**Scenario 1: Web Application Brute-Force & Attack (MITRE T1110 / T1190)**
Target: DVWA on Ubuntu Server (`http://192.168.122.100:8081`) · Attacker: Kali (`192.168.122.103`)

1. **Hydra HTTP POST Brute Force:**

   ```bash
   hydra -l admin -P /usr/share/wordlists/rockyou.txt 192.168.122.100 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=login.php" -V
   ```

2. **Nikto Web Vulnerability Scan:**

   ```bash
   nikto -h http://192.168.122.100:8081/dvwa/
   ```

Expected telemetry: multiple HTTP 200/401 status codes in Apache access logs; high rate of failed login requests triggering Wazuh Rule `31101` or `5712`.

**Scenario 2: Malicious PowerShell Encoded Command Execution (MITRE T1059.001)**
Target: Windows 10 VM (`192.168.122.102`)

Attackers often obscure payloads using Base64 encoded PowerShell commands to bypass basic signature filters.

1. Generated encoded string on Kali:

   ```bash
   echo "Whoami; ipconfig /all" | iconv -t UTF-16LE | base64 -w 0
   # Output e.g.: V2hvYW1pOyBpcGNvbmZpZyAvYWxs
   ```

2. Executed command on Windows 10 PowerShell:

   ```powershell
   powershell.exe -e V2hvYW1pOyBpcGNvbmZpZyAvYWxs
   ```

Expected telemetry: Sysmon Event ID 1 (Process Creation); Windows Event ID 4688; Wazuh alert for `powershell.exe` invoked with `-e` or `-encodedcommand`.

**Scenario 3: Network Reconnaissance Scan (MITRE T1046)**
Target: Entire Subnet (`192.168.122.0/24`)

1. Ran Nmap SYN stealth scan from Kali:

   ```bash
   sudo nmap -sS -p 21,22,80,443,8081 -T4 192.168.122.0/24
   ```

Expected telemetry: system firewall/packet logs or multiple connection attempts within short interval.

### Step 3: SOC Triage & Alert Verification

1. Filtered events by `agent.ip: 192.168.122.102` (Windows) or `agent.ip: 192.168.122.100` (Ubuntu).
2. Noted event timelines, process execution chains (`parent_process_name` -> `process_name`), and IP addresses.
3. Used observed gaps to feed into **Phase 04: Custom Detection Rule Writing**.

---

## What Broke & How I Fixed It

Nothing broke infrastructure-wise this phase, but the simulations surfaced **detection coverage gaps** — which is exactly the point of testing detections against real attack techniques:

1. **Standard Windows Event Logs missed process command-line arguments and network connections.** Fix: deployed Sysmon to fill that gap, and configured the Wazuh agent to forward the Sysmon channel.

2. **Base64-obfuscated PowerShell bypassed basic signature filters.** The encoded payload (Scenario 2) is the kind of thing string-matching detections miss. Fix: this gap fed directly into custom rule writing in Phase 05 (see the `-e`/`-encodedcommand` detection rule).

3. **Gaps observed in alert coverage** (e.g. brute-force correlation, web-shell path detection) became the input for custom detection rules in **Phase 04: Custom Detection Rule Writing**.

---

## What I Learned

1. **Standard Windows logs are not enough** — process command-line arguments and network connections only appear with Sysmon enrichment.
2. **Obfuscation defeats signature filters** — Base64-encoded PowerShell (`-e`) evades basic string matching, so detections must look at the encoding *flags*, not the payload content.
3. **The triage loop** — filter by `agent.ip`, trace `parent_process_name` -> `process_name` chains, and correlate timestamps across endpoints. That chain tells the story of an attack.
4. **Generate your own alerts** — simulating attacks (Hydra, Nikto, Nmap, encoded PowerShell) is the only way to know what your SIEM actually sees before a real attacker does it.

---

## SOC Relevance

- **Realistic attack telemetry**: Hydra brute force, obfuscated PowerShell, and Nmap scanning map to real MITRE ATT&CK techniques (T1110, T1190, T1059.001, T1046) a SOC analyst will actually triage.
- **Detection validation**: running attacks proves whether the SIEM fires — before a real adversary. Gaps found here are exactly what drives rule tuning in Phase 05.
- **Endpoint + network + web telemetry together** give the SOC multiple angles to reconstruct an attack chain.
- **Obfuscation awareness**: encoded PowerShell is a standard evasion technique; knowing it fires Sysmon Event ID 1 and needs detection on encoding flags is core SOC knowledge.
