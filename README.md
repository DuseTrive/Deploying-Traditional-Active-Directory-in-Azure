<p align="center">
  <img src="docs/assets/header.gif" alt="Active Directory in Azure: two domain controllers and a client on Azure virtual machines" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Azure-VMs-0078D4?logo=microsoftazure&logoColor=white" alt="Microsoft Azure virtual machines">
  <img src="https://img.shields.io/badge/Windows%20Server-AD%20DS-0078D4?logo=windows&logoColor=white" alt="Windows Server AD DS">
  <img src="https://img.shields.io/badge/type-guide-lightgrey" alt="Guide">
  <img src="https://img.shields.io/badge/reviewed-December%202026-blue" alt="Reviewed December 2026">
</p>

# Deploying Traditional Active Directory in Azure

A walkthrough (video and blog post) of building a classic **Active Directory Domain Services** lab on **Azure virtual machines**: one virtual network, two domain controllers (DC01 and DC02) and one client VM, then managing it with OUs, users, groups and Group Policy.

<p align="center">
  <img src="Active%20directory%20P1%20cover.png" width="60%" alt="Diagram of the Azure lab: virtual network with DC01, DC02 and a client VM"><br>
  <em>Virtual infrastructure of the deployed lab</em>
</p>

<p align="center">
  <img src="docs/assets/usage.gif" alt="PowerShell: Install-WindowsFeature AD-Domain-Services, Install-ADDSForest, Add-Computer" width="80%">
</p>

## Technologies

- Microsoft Azure (resource group, virtual network, virtual machines)
- Windows Server 2019 (as recorded in 2023)
- Active Directory Domain Services and DNS
- Group Policy

## Steps

1. Create a resource group and a virtual network.
2. Create the two domain controller VMs.
3. Configure IP and DNS settings for DC01 and DC02.
   - *Update:* give each domain controller a **static private IP on its Azure network interface** (NIC settings in the portal), and don't give a domain controller's NIC a public IP address. Both points are from Microsoft's guidance for domain controllers on Azure VMs.
4. Install Active Directory on DC01 and create a new forest and domain.
5. Install Active Directory on DC02 and add it as a second domain controller (replication).
6. Configure Active Directory Sites and Services.
7. Create a domain admin account for day-to-day administration.
8. Deploy a client VM in Azure.
9. Join the client VM to the domain.
10. Create users and groups.
11. Allow Remote Desktop for domain users with Group Policy and open the firewall for it.
    - *Update:* keep RDP (port 3389) closed to the internet. Reach the VMs through Azure Bastion or a VPN instead of a public IP with an open network security group rule.
12. Set the domain password policy.

### PowerShell equivalents

The video uses the Server Manager and portal screens. These standard cmdlets do the same core steps. They were **not run** as part of this review; replace `corp.contoso.com`, the OU and the user names with your own.

```powershell
# DC01: add the role, then create the forest (prompts for the DSRM password)
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName corp.contoso.com -InstallDns

# DC02: add the role, then join the existing domain as a domain controller
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSDomainController -DomainName corp.contoso.com -InstallDns -Credential (Get-Credential)

# Client: join the domain
Add-Computer -DomainName corp.contoso.com -Restart

# Users, groups and password policy
New-ADOrganizationalUnit -Name "Staff"
New-ADGroup -Name "Staff-RDP" -GroupScope Global -Path "OU=Staff,DC=corp,DC=contoso,DC=com"
New-ADUser -Name "Test User" -SamAccountName testuser -Path "OU=Staff,DC=corp,DC=contoso,DC=com" -AccountPassword (Read-Host -AsSecureString "Password") -Enabled $true
Set-ADDefaultDomainPasswordPolicy -Identity corp.contoso.com -MinPasswordLength 14
```

## Before you build it today

- **Windows Server 2019** left mainstream support in January 2024 and leaves extended support in January 2029. For a new lab, pick a Windows Server 2022 or 2025 image.
- Azure portal screens have changed since 2023, so menu names in the video may differ.
- Shut down or delete the VMs when you finish; they cost money while running.

## Walkthrough video

[![YouTube: Deploying Traditional Active Directory in Azure](https://img.youtube.com/vi/novMWrpmtEg/0.jpg)](https://www.youtube.com/watch?v=novMWrpmtEg)

## Read more

- Blog post: [Deploying Traditional Active Directory in Azure](https://medium.com/@sahanwije/deploying-traditional-active-directory-in-azure-9314166433a0) <img src="https://img.shields.io/badge/Medium-12100E?logo=medium&logoColor=white" alt="Medium">
- Next step: [Connecting this Active Directory to Microsoft Entra ID](https://github.com/DuseTrive/Azure-Active-Directory)

## Checked and not checked

Checked on 19 December 2026: Windows Server 2019 support dates (Microsoft lifecycle page) and the static private IP and no public IP advice for domain controllers on Azure (Microsoft Learn training module).

Not checked: the PowerShell block above (not run), current Azure portal screens, and the step-by-step detail in the video and blog post.

## Security notes

- Use placeholder names such as `corp.contoso.com` in notes and screenshots. Don't publish real domain names, IP addresses or admin accounts.
- Use a strong, unique password for the DSRM and domain admin accounts and don't store them in this repo.

## License

No licence file yet. Ask the owner before reusing the content.
