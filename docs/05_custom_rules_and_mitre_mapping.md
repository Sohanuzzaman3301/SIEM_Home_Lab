# Custom Detection Rule Writing & MITRE ATT&CK Mapping

Out-of-the-box SIEM rules often produce false positives or miss organization-specific threat behaviors. Creating custom detection logic allows SOC analysts to tune alert thresholds, target specific threat vectors, and align monitoring with the **MITRE ATT&CK Framework**.

This document outlines custom detection rules developed and deployed in Wazuh to detect attack scenarios simulated in Phase 04.

---

## 📍 Custom Rules Location

In Wazuh, user-defined rules are stored on the Wazuh Manager server in:
`/var/ossec/etc/rules/local_rules.xml`

---

## 🛡️ Custom Rule 1: High-Frequency Web Brute Force Detection

**Objective:** Detect rapid login attempts against DVWA/Apache web applications within a 30-second window.  
**MITRE ATT&CK Mapping:** [T1110.001 - Brute Force: Password Guessing](https://attack.mitre.org/techniques/T1110/001/)

### Rule Definition (`local_rules.xml`):

```xml
<group name="web,attack,custom_rules">
  <!-- Parent Rule: Match HTTP POST requests to login endpoint -->
  <rule id="100001" level="5">
    <if_sid>31100</if_sid>
    <url>/dvwa/login.php</url>
    <description>Custom: HTTP POST request to DVWA login page.</description>
  </rule>

  <!-- Child Rule: Alert on 10+ attempts from same IP within 30 seconds -->
  <rule id="100002" level="10" frequency="10" timeframe="30">
    <if_matched_sid>100001</if_matched_sid>
    <same_source_ip />
    <description>Custom: Potential HTTP Brute Force Attack detected against DVWA from $(srcip).</description>
    <mitre>
      <id>T1110.001</id>
      <id>T1110</id>
    </mitre>
  </rule>
</group>
```

---

## 🛡️ Custom Rule 2: Suspicious Encoded PowerShell Execution

**Objective:** Detect PowerShell invoked with Base64 encoding parameters (`-e`, `-encodedcommand`) on Windows endpoints.  
**MITRE ATT&CK Mapping:** [T1059.001 - Command and Scripting Interpreter: PowerShell](https://attack.mitre.org/techniques/T1059/001/)

### Rule Definition (`local_rules.xml`):

```xml
<group name="windows,powershell,custom_rules">
  <rule id="100003" level="12">
    <if_sid>92200</if_sid>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)-e|-encodedcommand|-enc</field>
    <description>Custom High Alert: Encoded PowerShell Command Execution Detected on $(win.system.computer)</description>
    <mitre>
      <id>T1059.001</id>
      <id>T1027</id> <!-- Obfuscated Files or Information -->
    </mitre>
  </rule>
</group>
```

---

## 🛡️ Custom Rule 3: Web Shell Creation Detection (FIM)

**Objective:** Trigger high-priority alert when executable `.php`, `.sh`, or `.py` files are added to public web directory `/var/www/html/`.  
**MITRE ATT&CK Mapping:** [T1505.003 - Server Software Component: Web Shell](https://attack.mitre.org/techniques/T1505/003/)

### Rule Definition (`local_rules.xml`):

```xml
<group name="syscheck,fim,web_shell">
  <rule id="100004" level="13">
    <if_sid>554</if_sid> <!-- Rule 554: File added to system -->
    <field name="file" type="pcre2">^/var/www/html/.*\.php$</field>
    <description>Custom Critical Alert: Possible Web Shell Dropped in Web Root: $(file)</description>
    <mitre>
      <id>T1505.003</id>
      <id>T1105</id>
    </mitre>
  </rule>
</group>
```

---

## 🔄 Applying & Testing Rules

1. Validate XML rule syntax on Wazuh Manager:
   ```bash
   sudo /var/ossec/bin/wazuh-logtest
   ```
2. Paste sample log message into `wazuh-logtest` prompt to verify rule matching phase.
3. Restart Wazuh Manager service:
   ```bash
   sudo systemctl restart wazuh-manager
   ```

---

## 📊 Summary Matrix of Custom Detections

| Rule ID | Severity | Event Trigger | MITRE ATT&CK ID | Tactic |
| :--- | :--- | :--- | :--- | :--- |
| `100002` | Level 10 (High) | >10 HTTP login attempts in 30s | T1110.001 | Credential Access |
| `100003` | Level 12 (Critical) | `powershell -enc` command | T1059.001 | Execution / Evasion |
| `100004` | Level 13 (Critical) | New `.php` file in `/var/www/html` | T1505.003 | Persistence |
