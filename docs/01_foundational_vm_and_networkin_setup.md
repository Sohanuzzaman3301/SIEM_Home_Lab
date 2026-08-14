# Building My SIEM Home Lab: VM Infrastructure and Network Setup

This writeup documents how I built the foundational virtual machine infrastructure for my SIEM home lab using QEMU/KVM with virt-manager on a Fedora host system. The lab runs in an isolated environment with three virtual machines that form the core of my security monitoring and testing setup.

## Infrastructure Foundation: QEMU/KVM and virt-manager

I chose QEMU/KVM as my virtualization platform because it provides excellent performance on Linux and integrates seamlessly with the Fedora host system. The setup process was straightforward:

### KVM Installation on Fedora

```bash
# Check if virtualization is supported
lscpu | grep Virtualization

# Install KVM and related packages
sudo dnf install -y qemu-kvm libvirt virt-install virt-manager

# Add user to libvirt group
sudo usermod -aG libvirt $(whoami)
sudo usermod -aG kvm $(whoami)
```

### Starting the Services

```bash
# Enable and start libvirtd service
sudo systemctl enable libvirtd
sudo systemctl start libvirtd

# Verify installation
virsh list --all
```

### Network Configuration

I used a NAT network configuration for the lab to keep the VMs isolated while still allowing them to communicate with each other and access the internet through the Fedora host. The default libvirt network provides this functionality out of the box:

```bash
# Check default network
virsh net-list --all

# Start default network if not running
sudo virsh net-start default
sudo virsh net-autostart default
```

The NAT network approach worked well for my needs because it:

- Provides network isolation from my physical network
- Allows VMs to communicate with each other
- Enables internet access through the Fedora host
- Simplifies network configuration without needing additional hardware
- Creates a truly isolated lab environment

## Virtual Machine Creation with virt-manager

I used virt-manager as the graphical interface for managing my virtual machines. It provides an intuitive GUI for creating and configuring VMs, making the process much more manageable than using command-line tools alone.

### VM Creation Process

For each virtual machine, I followed a consistent workflow:

1. Download the ISO image for the operating system
2. Open virt-manager and create a new VM
3. Configure hardware resources (CPU, RAM, disk)
4. Set up the network interface using the NAT network
5. Install the operating system
6. Perform post-installation configuration

## The Lab Architecture

![Lab Architecture Diagram](../Images/topology_v3.png)

### Ubuntu Server VM (Wazuh Server + DVWA Target)

I created an Ubuntu Server virtual machine to serve as the foundation for my Wazuh SIEM platform and also host the vulnerable web application. This VM acts as the central monitoring point and attack target.

**Configuration:**

- 4 CPU cores allocated for adequate processing power
- 8GB RAM to handle the SIEM workload
- 100GB virtual disk for logs, databases, and system files
- Connected to the NAT network for internal communication

**Wazuh Server Setup:**

- Installed Wazuh server components on this VM
- Configured the Wazuh dashboard for monitoring and analysis
- Set up to receive logs from other agents

**DVWA Installation:**

- Installed Damn Vulnerable Web Application (DVWA) on this VM
- Configured DVWA to run on port 8081
- This serves as the attack target for my Kali Linux VM
- Allows testing of web application attack detection rules

The installation process was standard - I selected the minimal server installation, enabled SSH server during setup, and configured a user account with sudo privileges. After installation, I updated the system and installed basic networking tools.

### Kali Linux VM

For the attacker machine, I set up a Kali Linux virtual machine. Kali provides a comprehensive collection of security testing tools that I'll use for simulating attacks against the DVWA instance and testing the SIEM's detection capabilities.

**Configuration:**

- 2 CPU cores sufficient for security testing tools
- 4GB RAM for running multiple security tools
- 50GB virtual disk for the OS and tools
- Connected to the same NAT network

During installation, I chose the graphical install option and configured the system with a standard user account. Post-installation, I updated the system and ensured the SSH service was enabled for remote management.

### Windows 10 VM

The Windows virtual machine serves as a realistic endpoint that will run the Wazuh agent, allowing me to monitor Windows-specific security events and test agent-based detection.

**Configuration:**

- 2 CPU cores for Windows operation
- 4GB RAM to meet Windows requirements
- 80GB virtual disk for Windows and applications
- Connected to the NAT network

The Windows installation followed the standard process - I installed Windows 10 Pro, configured the initial settings, and performed post-installation updates. I also enabled Remote Desktop for easier management and configured the firewall to allow the necessary Wazuh agent communication.

## Static IP Configuration

To ensure consistent network configuration and simplify the management of the SIEM environment, I configured static IP addresses for all virtual machines. Using fixed IPs makes agent configuration clearer and documentation more precise.

**IP Address Assignment:**

- Ubuntu Server (Wazuh Server): 192.168.122.100
- Windows 10 VM: 192.168.122.102
- Kali Linux VM: 192.168.122.103
- Gateway: 192.168.122.1

I configured the static IP addresses by modifying the network settings within each operating system, changing from DHCP to manual/static configuration. For Ubuntu Server and Kali Linux, I used the system network settings to assign the static IP addresses, gateway, and DNS configuration.

![Static IP Configuration](../Images/static_ip_configuration.png)

This static IP configuration ensures that:

- Wazuh agents can reliably connect to the server at a known address
- Network documentation remains accurate across reboots
- Troubleshooting is simplified with predictable addressing
- The setup mirrors production environment best practices

## Network Connectivity and Verification

After setting up the lab architecture and static IP configuration, I verified network connectivity between the three VMs. The NAT network configuration allowed all VMs to communicate with each other while maintaining isolation from my physical network.

I tested connectivity by having each VM ping the others using their static IP addresses, ensuring they could all reach each other. I specifically verified that the Kali VM could access the DVWA instance running on the Ubuntu Server VM at port 8081 using the configured IP 192.168.122.100. This was crucial for the next phase where the Kali machine would need to attack the DVWA application and the Wazuh server would need to communicate with the Windows agent for monitoring.

The isolated NAT network environment ensured that all attack traffic and monitoring data stayed within the lab environment, providing a safe and controlled testing ground.

## Lessons Learned

The process taught me several important lessons about building a home lab on a Fedora host:

1. **Fedora Virtualization**: Fedora provides excellent support for KVM virtualization, and the installation process was smooth with the dnf package manager.

2. **Network Isolation**: Using a NAT network kept my lab completely isolated from my physical network while still allowing internet access for updates and package downloads through the Fedora host.

3. **VM Resource Planning**: Allocating the right amount of CPU and RAM for each VM was crucial. I found that 4 cores and 8GB RAM for the Ubuntu server provided good performance for running both Wazuh and DVWA.

4. **Static IP Configuration**: Configuring static IP addresses within each operating system simplified agent configuration and made documentation more reliable. This approach provided consistent addressing across reboots and mirrored production environment best practices.

5. **virt-manager Usability**: The graphical interface made VM management much more approachable than pure command-line tools, especially for initial setup and configuration.

6. **Lab Isolation**: Running the entire lab in an isolated NAT network on the Fedora host provided a safe environment for security testing without risking my production network.

## Next Steps

With the foundational infrastructure in place, the next phase involved installing Wazuh on the Ubuntu Server VM, deploying the Wazuh agent to the Windows VM, and then using the Kali VM to attack the DVWA instance running on port 8081 on the Ubuntu Server VM. This isolated three-VM architecture provides a realistic environment for testing web application security monitoring, detection rules, and incident response procedures.