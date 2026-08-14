# Telemetry Enrichment & Attack Simulation

To transform a basic log collector into an effective Security Operations Center (SOC) monitoring platform, endpoints must collect rich telemetry, and security analysts must test detections against realistic attack techniques.

This document details how telemetry (Sysmon, Syslog, Web server logs) was configured across endpoints and how three distinct attack scenarios were executed from Kali Linux to test Wazuh detection capabilities.

---

## Step 1: Telemetry Enrichment Configuration

### Windows Endpoint Telemetry (Sysmon)

Standard Windows Event Logs miss process command-line arguments and network connections. **Sysmon (System Monitor)** fills this gap.

1. Download Sysmon on the Windows 10 VM (`192.168.122.102`).

2. Download SwiftOnSecurity’s optimized Sysmon configuration XML:
   
   ```powershell
   Invoke-WebRequest -Uri "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml" -OutFile "sysmonconfig.xml"
   ```

3. Install Sysmon:
   
   ```powershell
   .\Sysmon64.exe -accepteula -i sysmonconfig.xml
   ```

4. Configure Wazuh Windows Agent (`C:\Program Files (x86)\ossec-agent\ossec.conf`) to forward Sysmon logs:
   
   ```xml
   <localfile>
     <location>Microsoft-Windows-Sysmon/Operational</location>
     <log_format>eventchannel</log_format>
   </localfile>
   ```

5. Restart the Wazuh Agent service.

---

### Linux Web & System Telemetry (Ubuntu Server)

Ensure Apache/DVWA logs and Auth logs are ingested by Wazuh (`/var/ossec/etc/ossec.conf`):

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

---

## Step 2: Attack Simulations (Executed from Kali Linux)

### Scenario 1: Web Application Brute-Force & Attack (MITRE T1110 / T1190)

**Target:** DVWA running on Ubuntu Server (`http://192.168.122.100:8081`)  
**Attacker:** Kali Linux (`192.168.122.103`)

1. **Hydra HTTP POST Brute Force**:
   
   ```bash
   hydra -l admin -P /usr/share/wordlists/rockyou.txt 192.168.122.100 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=login.php" -V
   ```

2. **Nikto Web Vulnerability Scan**:
   
   ```bash
   nikto -h http://192.168.122.100:8081/dvwa/
   ```

**Expected Telemetry in Wazuh:**

- Multiple HTTP 200/401 status codes in Apache access logs.
- High rate of failed login requests triggering Wazuh Rule `31101` or `5712`.

---

### Scenario 2: Malicious PowerShell Encoded Command Execution (MITRE T1059.001)

**Target:** Windows 10 VM (`192.168.122.102`)

Attackers often obscure payloads using Base64 encoded PowerShell commands to bypass basic signature filters.

1. Generate encoded string on Kali:
   
   ```bash
   echo "Whoami; ipconfig /all" | iconv -t UTF-16LE | base64 -w 0
   # Output e.g.: V2hvYW1pOyBpcGNvbmZpZyAvYWxs
   ```

2. Execute command on Windows 10 PowerShell:
   
   ```powershell
   powershell.exe -e V2hvYW1pOyBpcGNvbmZpZyAvYWxs
   ```

**Expected Telemetry in Wazuh:**

- Sysmon Event ID 1 (Process Creation).
- Windows Event ID 4688.
- Wazuh alert for `powershell.exe` invoked with `-e` or `-encodedcommand`.

---

### Scenario 3: Network Reconnaissance Scan (MITRE T1046)

**Target:** Entire Subnet (`192.168.122.0/24`)

1. Run Nmap SYN stealth scan from Kali:
   
   ```bash
   sudo nmap -sS -p 21,22,80,443,8081 -T4 192.168.122.0/24
   ```

**Expected Telemetry in Wazuh:**

- System firewall/packet logs or multiple connection attempts within short interval.

---

## 📈 Step 3: SOC Triage & Alert Verification

After running simulations, verify alerts in Wazuh Dashboard:

1. Filter events by `agent.ip: 192.168.122.102` (Windows) or `agent.ip: 192.168.122.100` (Ubuntu).
2. Note event timelines, process execution chains (`parent_process_name` -> `process_name`), and IP addresses.
3. Use observed gaps to feed into **Phase 04: Custom Detection Rule Writing**.
