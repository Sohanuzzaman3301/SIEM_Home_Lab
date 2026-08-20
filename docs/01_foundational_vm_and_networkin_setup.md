# Building My SIEM Home Lab: VM Infrastructure and Network Setup

This writeup documents how I built the foundational virtual machine infrastructure for my SIEM home lab using QEMU/KVM with virt-manager on a Fedora host system. The lab runs in an isolated environment with three virtual machines that form the core of my security monitoring and testing setup.

---

## What I Did

### Infrastructure Foundation: QEMU/KVM and virt-manager

I chose QEMU/KVM as my virtualization platform because it provides excellent performance on Linux and integrates seamlessly with the Fedora host system.

**KVM Installation on Fedora:**

```bash
# Check if virtualization is supported
lscpu | grep Virtualization

# Install KVM and related packages
sudo dnf install -y qemu-kvm libvirt virt-install virt-manager

# Add user to libvirt group
sudo usermod -aG libvirt $(whoami)
sudo usermod -aG kvm $(whoami)
```

**Starting the Services:**

```bash
# Enable and start libvirtd service
sudo systemctl enable libvirtd
sudo systemctl start libvirtd

# Verify installation
virsh list --all
```

**Network Configuration:**

I used a NAT network configuration for the lab to keep the VMs isolated while still allowing them to communicate with each other and access the internet through the Fedora host. The default libvirt network provides this out of the box:

```bash
# Check default network
virsh net-list --all

# Start default network if not running
sudo virsh net-start default
sudo virsh net-autostart default
```

The NAT network approach worked well because it:

- Provides network isolation from my physical network
- Allows VMs to communicate with each other
- Enables internet access through the Fedora host
- Simplifies network configuration without needing additional hardware
- Creates a truly isolated lab environment

### Virtual Machine Creation with virt-manager

For each VM I followed a consistent workflow:

1. Download the ISO image for the operating system
2. Open virt-manager and create a new VM
3. Configure hardware resources (CPU, RAM, disk)
4. Set up the network interface using the NAT network
5. Install the operating system
6. Perform post-installation configuration

### The Lab Architecture

![Lab Architecture Diagram](../Images/topology_v3.png)

| Host / VM            | IP Address        | OS            | Role & Services                                   |
|:-------------------- |:----------------- |:------------- |:------------------------------------------------- |
| **Wazuh Manager**    | `192.168.122.100` | Ubuntu Server | SIEM Indexer, Dashboard, Web Target (DVWA :8081)  |
| **Windows Endpoint** | `192.168.122.102` | Windows 10    | Wazuh Agent, Sysmon, Event Log Monitoring         |
| **Attacker Host**    | `192.168.122.103` | Kali Linux    | Attack Simulation (Nmap, Hydra, Payload Delivery) |
| **Gateway**          | `192.168.122.1`   | Fedora Host   | Isolated NAT Gateway                              |

**Ubuntu Server VM (Wazuh Server + DVWA Target)** — 4 CPU cores, 8GB RAM, 100GB disk. Installed Wazuh server components, configured the Wazuh dashboard, and installed DVWA on port 8081 to serve as the attack target for Kali.

**Kali Linux VM (Attacker)** — 2 CPU cores, 4GB RAM, 50GB disk. Chose the graphical install option, configured a standard user account, updated the system, and enabled SSH for remote management.

**Windows 10 VM (Endpoint)** — 2 CPU cores, 4GB RAM, 80GB disk. Installed Windows 10 Pro, enabled Remote Desktop, and configured the firewall to allow Wazuh agent communication.

### Static IP Configuration

To keep agent configuration and documentation consistent across reboots, I configured static IP addresses for all VMs:

- Ubuntu Server (Wazuh Server): 192.168.122.100
- Windows 10 VM: 192.168.122.102
- Kali Linux VM: 192.168.122.103
- Gateway: 192.168.122.1

I changed each OS from DHCP to manual/static configuration. For Ubuntu Server and Kali I used the system network settings to assign IP, gateway, and DNS.

![Static IP Configuration](../Images/static_ip_configuration.png)

### Network Connectivity and Verification

I verified connectivity by having each VM ping the others. I specifically confirmed that Kali could reach the DVWA instance on Ubuntu at `192.168.122.100:8081` — critical for the next phase, where Kali attacks DVWA and Wazuh communicates with the Windows agent. All attack traffic and monitoring data stayed inside the isolated NAT network.

---

## What Broke & How I Fixed It

Nothing broke this phase. The KVM installation and VM builds went smoothly on the Fedora host — the `dnf` package manager handled the virtualization stack without friction, and the default libvirt NAT network gave me isolation and internet access with zero extra configuration.

The one risk I planned around up front was **resource allocation** — under-provisioning the SIEM box would have crippled the lab later. I allocated 4 cores and 8GB RAM to the Ubuntu server so it could run both Wazuh and DVWA comfortably.

---

## What I Learned

1. **Fedora Virtualization**: Fedora provides excellent support for KVM virtualization, and the installation process was smooth with the dnf package manager.

2. **Network Isolation**: A NAT network kept the lab completely isolated from my physical network while still allowing internet access for updates and package downloads through the Fedora host.

3. **VM Resource Planning**: Allocating the right amount of CPU and RAM for each VM was crucial. 4 cores and 8GB RAM for the Ubuntu server gave good performance for running both Wazuh and DVWA.

4. **Static IP Configuration**: Static IPs simplified agent configuration and made documentation more reliable — consistent addressing across reboots and mirrors production environment best practices.

5. **virt-manager Usability**: The graphical interface made VM management much more approachable than pure command-line tools, especially for initial setup.

6. **Lab Isolation**: Running the entire lab in an isolated NAT network on the Fedora host provided a safe environment for security testing without risking my production network.

---

## SOC Relevance

- **Safe attack testing**: The NAT isolation means the Kali attack traffic (port scans, brute force, payloads) never touches my production network — exactly how a lab SOC should run.
- **Realistic, multi-OS telemetry**: Three different OSes (Ubuntu server, Windows endpoint, Kali attacker) mirror the heterogeneous environments a SOC actually monitors.
- **Predictable addressing**: Static IPs mean agent configs and documentation stay accurate across reboots, which simplifies triage when an alert references a host IP.
- **Foundation for everything downstream**: This VM/network layer is what the Wazuh deployment, FIM, attack simulation, and custom rules in the later phases all run on.

---

## Next Steps

With the foundational infrastructure in place, the next phase involved installing Wazuh on the Ubuntu Server VM, deploying the Wazuh agent to the Windows VM, and then using the Kali VM to attack the DVWA instance running on port 8081. This isolated three-VM architecture provides a realistic environment for testing web application security monitoring, detection rules, and incident response procedures.
