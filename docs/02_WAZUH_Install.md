# Wazuh SIEM Installation

Deploying the Wazuh 4.14 Manager and enrolling agents on Ubuntu, Windows, and Kali.

---

## What I Did

### Central Components (All-in-One Install)

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

The admin password is displayed after the installation script completes.

### Access Dashboard

- URL: `https://192.168.122.100`
- User: `admin`
- Password: (shown at end of install script)

![Default Wazuh dashboard](images/02_wazuh_dashboard.png)

### Lab Network Reference

From the foundational VM setup ([./01_foundational_vm_and_networkin_setup.md](01_foundational_vm_and_networkin_setup.md)):

| VM            | Role                | IP Address      |
| ------------- | ------------------- | --------------- |
| Ubuntu Server | Wazuh Server + DVWA | 192.168.122.100 |
| Windows 10    | Wazuh Agent         | 192.168.122.102 |
| Kali Linux    | Attacker            | 192.168.122.103 |
| Gateway       | NAT Network         | 192.168.122.1   |

### Agent Deployment

**Linux Agent (Ubuntu/Debian/Kali) — Method 1: Direct .deb install (tested on Kali)**

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.6-1_amd64.deb
sudo WAZUH_MANAGER='192.168.122.100' dpkg -i ./wazuh-agent_4.14.6-1_amd64.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

**Method 2: Repository install (Ubuntu/Debian)**

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

**Method 3: Manual enrollment**

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-agent-4.14.0-1.x86_64.deb && sudo dpkg -i wazuh-agent-4.14.0-1.x86_64.deb
sudo /var/ossec/bin/agent-auth -m 192.168.122.100
sudo systemctl start wazuh-agent
```

**Windows Agent**

1. Download MSI from https://packages.wazuh.com/4.14/windows/
2. Install via GUI or command line:

   ```powershell
   msiexec /i wazuh-agent-4.14.0-1.msi /qn WAZUH_MANAGER=192.168.122.100 WAZUH_REGISTRATION_PASSWORD=<ENROLLMENT_PASSWORD>
   ```

3. Start service:

   ```powershell
   net start wazuh-agent
   ```

**Kali Linux Agent (Attacker VM)** — install agent on Kali (192.168.122.103) to monitor attacker activity:

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.6-1_amd64.deb
sudo WAZUH_MANAGER='192.168.122.100' dpkg -i ./wazuh-agent_4.14.6-1_amd64.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

**Verify Agent Connection**

```bash
sudo /var/ossec/bin/agent_control -l
```

![Agent list verification](images/02_agent_control.png)

---

## What Broke & How I Fixed It

**Apache2 was running on port 443** and blocked the Wazuh dashboard's HTTPS endpoint during installation.

I disabled Apache2 by editing its ports configuration:

```bash
sudo nano /etc/apache2/ports.conf
```

![Apache2 ports.conf configuration](images/02_apache2_ports_conf.png)

```bash
sudo systemctl restart apache2
```

---

## What I Learned

1. **Capture the admin password at the end of the install script** — it's printed once and is easy to miss if you walk away from the terminal.
2. **There are multiple agent enrollment paths** — direct `.deb` install (tested on Kali), repository install, and manual `agent-auth` enrollment. The direct `.deb` with the `WAZUH_MANAGER` env var is the fastest for a single test box.
3. **The lab network reference table pays for itself** — keeping the IP/role mapping handy makes agent config and later triage much faster.
4. **Install the agent on the attacker box too** — monitoring Kali gives visibility into attack tool activity, not just the targets.

---

## SOC Relevance

- **Asset visibility**: `agent_control -l` confirms which endpoints are actually reporting. A SOC's first job is knowing what it sees.
- **Agent on the attacker**: telemetry from Kali means the SOC can correlate *who attacked* with *what the target saw* — both sides of the story.
- **A down dashboard = blind SOC**: the Apache/port 443 conflict taught me that a port clash on the SIEM host can take the whole platform offline, and that service conflicts are a real-world ops problem to watch for.
