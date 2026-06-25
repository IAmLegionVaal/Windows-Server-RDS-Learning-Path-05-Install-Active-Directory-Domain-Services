# Windows Server RDS Learning Path 05 — Install Active Directory Domain Services

**Level:** Beginner · **Module:** 5/70

## Goal
Install AD DS binaries and management tools on `DC01` without promoting it yet.

## Prerequisites
- Patched DC01
- Static IP `10.30.30.10`
- Pre-role checkpoint

## Setup
1. Confirm computer name, IP, time and free disk space.
2. Install `AD-Domain-Services` with management tools.
3. Load `ADDSDeployment`.
4. Review available promotion cmdlets and restart requirements.
5. Do not promote until Module 06.

```powershell
$Result=Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
$Result | Format-List Success,RestartNeeded,FeatureResult
Import-Module ADDSDeployment
Get-WindowsFeature AD-Domain-Services,RSAT-AD-Tools
Get-Command -Module ADDSDeployment
```

## Evidence
Save feature state, module availability, restart requirement and Server Manager screenshots under `evidence/`. Record failures and corrective actions in `findings.md`.

## Troubleshooting
If feature source files are missing, mount matching Windows Server media and use a valid source. Restart before promotion when required.

## Security
Installing AD DS increases attack surface; keep the server patched and isolated. Never hardcode DSRM passwords.

## Rollback
Before promotion only, remove the role with `Uninstall-WindowsFeature AD-Domain-Services -IncludeManagementTools`.

## Next
`Windows-Server-RDS-Learning-Path-06-Create-the-RDS-Lab-Forest`
