# Windows Server 2025 Active Directory Home Lab (`homelab.local`)

A virtualized small-office enterprise network built from scratch in **VMware Workstation Pro** to demonstrate core Windows Server administration, identity management, networking services, and cross-platform Linux integration.

## Lab Architecture & Environment
- **Hypervisor:** VMware Workstation Pro (NAT Subnet: `192.168.242.0/24`, Gateway: `192.168.242.2`)
- **Domain Controller (`DC01`):** Windows Server 2025 Datacenter Evaluation — `192.168.242.10`
  - Roles: Active Directory Domain Services (AD DS), DNS Server, DHCP Server
  - Domain: `homelab.local`
- **Linux Server (`ubuntu-srv`):** Ubuntu 26.04.1 LTS — `192.168.242.130`
  - Remote Management: OpenSSH Server verified via PowerShell SSH client

## Key Tasks Completed
- Configured static IP addressing (`192.168.242.10/24`) and promoted `DC01` to a primary Domain Controller with integrated DNS.
- Created a departmental **Organizational Unit (OU)** hierarchy (`Company → IT, HR, Sales, Workstations`) via PowerShell.
- Provisioned domain user accounts (`alice.it`, `bob.hr`) and global security groups (`IT_Admins`).
- Created and linked a **Group Policy Object (GPO)** (`Block-Control-Panel`) to the `HR` OU to prohibit access to Control Panel and PC Settings.
- Installed, authorized, and configured the **DHCP** role with an active scope (`Homelab_LAN`: `192.168.242.50`–`192.168.242.120`) and scope options (router & DNS).
- Enabled Windows Defender Firewall **ICMPv4-In** rules to allow cross-platform ping monitoring from Ubuntu while keeping the firewall active.

## Screenshots

### 1. Active Directory Users and Computers (OUs, Users & Groups)
![Active Directory Users and Computers](01-ad-users-computers.png)

### 2. Group Policy Management (`Block-Control-Panel` GPO)
![Group Policy Management](02-gpo-management.png)

### 3. DHCP Manager (`Homelab_LAN` Scope Active)
![DHCP Manager](03-dhcp-manager.png)
