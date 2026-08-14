# Wazuh Installation

## Quick Start Install (Central Components)

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

## Issues Encountered

Apache2 running on port 443

Disabled Apache2 by editing the ports configuration:

```bash
sudo nano /etc/apache2/ports.conf
```

![Apache2 ports.conf configuration](images/02_apache2_ports_conf.png)

```bash
sudo systemctl restart apache2
```

The admin password is displayed after the installation script completes:

## Access Dashboard

- URL: `https://192.168.122.100`
- User: `admin`
- Password: (shown at end of install script)

![Default Wazuh dashboard](images/02_wazuh_dashboard.png)

## Lab Network Reference

From the foundational VM setup ([./01_foundational_vm_and_networkin_setup.md](01_foundational_vm_and_networkin_setup.md)):

| VM            | Role                | IP Address      |
| ------------- | ------------------- | --------------- |
| Ubuntu Server | Wazuh Server + DVWA | 192.168.122.100 |
| Windows 10    | Wazuh Agent         | 192.168.122.102 |
| Kali Linux    | Attacker            | 192.168.122.103 |
| Gateway       | NAT Network         | 192.168.122.1   |

---

## Agent Installation

### Linux Agent (Ubuntu/Debian/Kali)

**Method 1: Direct .deb install (tested on Kali)**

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

### Windows Agent

1. Download MSI from https://packages.wazuh.com/4.14/windows/

2. Install via GUI or command line:
   
   ```powershell
   msiexec /i wazuh-agent-4.14.0-1.msi /qn WAZUH_MANAGER=192.168.122.100 WAZUH_REGISTRATION_PASSWORD=<ENROLLMENT_PASSWORD>
   ```

3. Start service:
   
   ```powershell
   net start wazuh-agent
   ```

### Kali Linux Agent (Attacker VM)

```bash
# On Kali (192.168.122.103) - install agent to monitor attacker activity
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.6-1_amd64.deb
sudo WAZUH_MANAGER='192.168.122.100' dpkg -i ./wazuh-agent_4.14.6-1_amd64.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

### Verify Agent Connection

```bash
sudo /var/ossec/bin/agent_control -l
```

![Agent list verification](images/02_agent_control.png)
