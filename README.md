# Windows Server & Active Directory Homelab

## Overview

I built this homelab to gain hands-on experience with Windows Server, Active Directory and the infrastructure commonly used in business IT environments.

The lab simulates a small company with four departments: IT, HR, Finance and Sales. I configured a domain controller, joined a Windows 11 workstation to the domain and worked through common administration and troubleshooting tasks.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 |
| Domain Controller | LAB-DC01 |
| Workstation | LAB-WIN11-02 |
| Domain | jefflab.local |
| Internal Network | JEFFLAB |
| Server IP | 192.168.50.10 |
| Subnet | 192.168.50.0/24 |
| DHCP Range | 192.168.50.100–192.168.50.200 |

### Network Architecture

```mermaid
graph TD
    A[VirtualBox] --> B[Internal Network - JEFFLAB]
    B --> C[Windows Server 2022 - LAB-DC01]
    B --> D[Windows 11 - LAB-WIN11-02]
    C --> E[Active Directory]
    C --> F[DNS and DHCP]
    C --> G[Group Policy]
    C --> H[SMB File Shares]
```

## 1. Windows Server and Active Directory

Installed Windows Server 2022, configured a static IP address and promoted the server to a domain controller.

Created the jefflab.local domain and organised users into departmental organisational units (OUs).

- Installed Active Directory Domain Services (AD DS).
- Created domain users and security groups.
- Configured departmental OUs.
- Joined a Windows 11 workstation to the domain.
- Tested domain user authentication.

![Windows Server](screenshots/01-server-manager.png)

![Active Directory Organisational Units](screenshots/06-organisational-units.png)

![Domain Join](screenshots/09-joined-domain.png)

## 2. User and Account Administration

Practised common service desk tasks using Active Directory Users and Computers (ADUC).

- Reset user passwords.
- Disabled and re-enabled accounts.
- Configured and tested account lockout policies.
- Unlocked user accounts.
- Managed security group memberships.

I tested these changes from the Windows 11 workstation to confirm that account restrictions were working as expected.

![Account Lockout](screenshots/15-account-locked-out.webp)

## 3. File Sharing and NTFS Permissions

Created a shared CompanyData folder containing separate folders for each department.

Access was managed using Active Directory security groups rather than assigning permissions to individual users.

| Department | Security Group |
|---|---|
| IT | IT_Users |
| HR | HR_Users |
| Finance | Finance_Users |
| Sales | Sales_Users |

During testing, I encountered an issue with inherited NTFS permissions that allowed broader access than intended. I reviewed the permissions, corrected the inheritance settings and retested access using a standard domain account.

This confirmed that the IT user could access the IT folder but was denied access to restricted departmental folders.

![NTFS Permissions](screenshots/20-hr-ntfs-permissions.png)

![Access Denied](screenshots/21-permission-based-files.png)

## 4. Group Policy

Created and linked Group Policy Objects (GPOs) to manage users and apply company policies.

Configured the following:

- Password and account lockout policies.
- Control Panel restrictions.
- Company desktop wallpaper.
- Department-specific network drive mappings.

Tested the policies on the Windows 11 workstation to confirm that they were being applied correctly.

![Group Policy Management](screenshots/23-gpo-created-and-linked.png)

![Control Panel Blocked](screenshots/25-control-panel-blocked.png)

![Desktop Wallpaper Applied](screenshots/28-desktop-wallpaper-policy-applied.webp)

![Successful Drive Mapping](screenshots/30-drive-map-success.webp)

## 5. DNS and DHCP

Configured DNS and DHCP on the domain controller to support the internal lab network.

- Configured a static IPv4 address on the server.
- Installed the DHCP Server role.
- Created and activated an IPv4 scope.
- Configured DHCP options for internal DNS.
- Verified automatic IP address allocation on the client.

During testing, the client initially retained a manually configured IP address. After changing the adapter settings to obtain an IP address automatically, the client successfully received a DHCP lease.

I also investigated a DNS resolution issue caused by the client having both NAT and internal network adapters. Further DNS troubleshooting is planned.

![DHCP Scope](screenshots/32-dhcp-scope-range.webp)

![Active DHCP Scope](screenshots/33-dhcp-scope-active.webp)

## 6. PowerShell

Used the Active Directory PowerShell module to retrieve domain information, list users, check account status and query security group memberships.

Some of the commands I practised:

```powershell
Import-Module ActiveDirectory

Get-ADDomain

Get-ADUser -Filter *

Get-ADUser -Filter * | Select-Object Name, Enabled

Get-ADGroupMember "IT_Users"

Get-ADGroupMember "HR_Users"

Search-ADAccount -AccountDisabled

Search-ADAccount -LockedOut
```

![PowerShell Active Directory Queries](screenshots/36-list-users.webp)

## Testing and Troubleshooting

| Test | Result |
|---|---|
| Domain user authentication | Passed |
| Disabled account login | Blocked as expected |
| Account lockout | Passed |
| Departmental folder access | Passed |
| Unauthorised folder access | Blocked as expected |
| Group Policy restrictions | Passed |
| Desktop wallpaper deployment | Passed |
| Network drive mapping | Passed |
| DHCP address allocation | Passed |
| PowerShell AD queries | Passed |
| Multi-adapter DNS resolution | Further investigation required |

## What I Learned

- How Windows Server and Active Directory work together in a domain environment.
- How to manage users, computers and security groups centrally.
- The difference between SMB share permissions and NTFS permissions.
- How permission inheritance can affect access to shared resources.
- How Group Policy can automate workstation and user configuration.
- How DNS and DHCP support domain-connected devices.
- How to use PowerShell for basic Active Directory administration.
- The importance of testing configurations from a standard user's perspective.

## Future Improvements

I plan to continue developing this lab by exploring:

- Hyper-V
- Windows LAPS
- BitLocker
- Windows Server monitoring and troubleshooting
- PowerShell automation
- Microsoft Entra ID
- Microsoft Intune
- Microsoft Azure

## Technologies

Windows Server 2022 | Windows 11 | Active Directory | Group Policy | DNS | DHCP | SMB | NTFS | PowerShell | VirtualBox

## Screenshots

Additional screenshots documenting the configuration and testing process are available in the [screenshots folder](screenshots/).

All configurations and testing were carried out within my personal virtual lab.

## Author

Jeffrey Prabaharan

BSc (Hons) Computer Science — University of Portsmouth

[LinkedIn](https://linkedin.com/in/jeffrey-prabaharan) | [GitHub](https://github.com/jeffp8912)
