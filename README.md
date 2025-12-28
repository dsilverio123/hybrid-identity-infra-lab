# Hybrid Identity Infrastructure Lab (VMware + Azure)

This repository documents a hands-on infrastructure lab that simulates how
systems and infrastructure teams support hybrid environments using VMware
and Microsoft Azure.

The lab focuses on Active Directory–based identity, virtual machine access,
and infrastructure-style troubleshooting across on-prem and cloud systems.

## Lab Overview
- VMware-hosted Windows Server (Active Directory domain controller)
- Azure-hosted Windows virtual machine joined to on-prem AD
- Group-based access control and identity troubleshooting

## Objectives
- Build and manage VMware-based Windows infrastructure
- Integrate Azure virtual machines with on-prem identity
- Simulate and resolve access issues using Active Directory tools
- Document root cause and resolution using infrastructure best practices

## Technologies Used
- VMware Workstation
- Windows Server 2022
- Active Directory
- Microsoft Azure (Windows VM)
- ADExplorer
- PowerShell (basic)

## Scenario Covered
A domain user is unable to access an Azure-hosted virtual machine due to
missing Active Directory group membership. The issue is identified, resolved,
and documented using infrastructure troubleshooting methods.

## Notes
This lab is intended for learning and demonstration purposes only.
No proprietary systems, data, or configurations are included.
