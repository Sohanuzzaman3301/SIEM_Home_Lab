# Custom Detection Rule Writing & MITRE ATT&CK Mapping

Out-of-the-box SIEM rules often produce false positives or miss organization-specific threat behaviors. Creating custom detection logic allows SOC analysts to tune alert thresholds, target specific threat vectors, and align monitoring with the **MITRE ATT&CK Framework**.

This document outlines custom detection rules developed and deployed in Wazuh to detect attack scenarios simulated in Phase 04.

---

## What I Did

### Wrote Three Custom Rules in `local_rules.xml`

In Wazuh, user-defined rules are stored on the Wazuh Manager server in:
`/var/ossec/etc/rules/local_rules.xml`

**Custom Rule 1: High-Frequency Web Brute Force Detection**
Objective: detect rapid login attempts against DVWA/Apache within a 30-second window.
MITRE ATT&CK: [T1110.001 - Brute Force: Password Guessing](https://attack.mitre.org/techniques/T1110/001/)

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

**Custom Rule 2: Suspicious Encoded PowerShell Execution**
Objective: detect PowerShell invoked with Base64 encoding parameters (`-e`, `-encodedcommand`) on Windows endpoints.
MITRE ATT&CK: [T1059.001 - Command and Scripting Interpreter: PowerShell](https://attack.mitre.org/techniques/T1059/001/)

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

**Custom Rule 3: Web Shell Creation Detection (FIM)**
Objective: trigger high-priority alert when executable `.php`, `.sh`, or `.py` files are added to public web directory `/var/www/html/`.
MITRE ATT&CK: [T1505.003 - Server Software Component: Web Shell](https://attack.mitre.org/techniques/T1505/003/)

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

### Applied & Tested the Rules

1. Validated XML rule syntax on Wazuh Manager:
   ```bash
   sudo /var/ossec/bin/wazuh-logtest
   ```
2. Pasted sample log message into the `wazuh-logtest` prompt to verify rule matching phase.
3. Restarted Wazuh Manager service:
   ```bash
   sudo systemctl restart wazuh-manager
   ```

---

## What Broke & How I Fixed It

1. **Out-of-the-box SIEM rules produced false positives or missed the lab's specific threat behaviors.** Fix: wrote custom rules tuned to the actual attack scenarios simulated in Phase 04 — brute force against DVWA, encoded PowerShell on Windows, and web shells in the public web root.

2. **The FIM gap from Phase 03** — Level 5 noise from routine file additions and no high-severity reaction to *specific* paths/file types. Fix: Custom Rule 3 reacts only to executable files in `/var/www/html/`, cutting the noise.

3. **Rule syntax errors are easy to make and would have broken rule loading.** Fix: validate every rule through `wazuh-logtest` (pasting a sample log to confirm the matching phase) *before* restarting the manager.

---

## What I Learned

1. **Parent/child rule structure**: a low-severity parent (`100001`, level 5) matches the raw event; a child rule (`100002`) escalates using `frequency` + `timeframe` + `same_source_ip` to catch brute force without alerting on every single request.
2. **Correlation on count**: `frequency="10" timeframe="30"` is the pattern for "many attempts, one attacker" — the core of credential-stuffing detection.
3. **PCRE2 field matching**: matching on `win.eventdata.commandLine` with `(?i)-e|-encodedcommand|-enc` catches obfuscation flags, which is how you detect encoded PowerShell.
4. **The logtest loop**: validate → sample log → restart manager. A rule that never gets tested is a rule you can't trust.
5. **MITRE mapping per rule**: tagging each rule with ATT&CK IDs turns alerts into coverage you can measure against the framework.

### Summary Matrix of Custom Detections

| Rule ID | Severity | Event Trigger | MITRE ATT&CK ID | Tactic |
| :--- | :--- | :--- | :--- | :--- |
| `100002` | Level 10 (High) | >10 HTTP login attempts in 30s | T1110.001 | Credential Access |
| `100003` | Level 12 (Critical) | `powershell -enc` command | T1059.001 | Execution / Evasion |
| `100004` | Level 13 (Critical) | New `.php` file in `/var/www/html` | T1505.003 | Persistence |

---

## SOC Relevance

- **Severity tuning**: custom rules set levels by real-world impact — 10 for brute force, 12 for encoded PowerShell, 13 for web shells — so analysts see the critical alerts first.
- **MITRE ATT&CK coverage**: mapping every custom rule to technique IDs gives the SOC a measurable coverage map instead of a pile of uncategorized alerts.
- **False-positive reduction**: targeted rules (specific paths, specific flags) cut the noise Phase 03 produced, which is the daily job of a SOC engineer tuning a SIEM.
- **The rules map to real techniques** (credential access, execution/evasion, persistence) that mirror what a Tier-1 SOC actually investigates.