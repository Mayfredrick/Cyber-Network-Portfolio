# Week 17 Day 4 – Active Directory User Management

**Lab ID:** WIN-1704  
**Category:** Windows Server Administration / Active Directory  
**Environment:** Windows Server 2022 Datacenter  
**Domain:** `homelab.local`  
**Domain Controller:** `WINSERV22`  
**Domain Controller IP:** `192.168.114.12`

## 1. Lab Objectives

The purpose of this lab was to develop practical Active Directory user administration skills using PowerShell.

Tasks included:

- Creating a domain user account.
- Configuring user account properties.
- Resetting a domain user's password.
- Enabling and disabling user accounts.
- Inspecting Active Directory group membership.
- Adding users to security groups.
- Verifying account configuration.

## 2. Environment Information

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2022 Datacenter |
| Domain | homelab.local |
| Domain Controller | WINSERV22 |
| Server IP | 192.168.114.12 |
| Target OU | Active Users |
| Test Account | LabUser01 |
| Department | IT |

Target OU distinguished name:

`OU=Active Users,DC=homelab,DC=local`

## 3. Check for an Existing User

Before creating the account, I checked whether `LabUser01` already existed.

```powershell
Get-ADUser -Filter "SamAccountName -eq 'LabUser01'" |
Select-Object Name, SamAccountName, Enabled, DistinguishedName
```

No existing account was returned.

## 4. Create an Active Directory User

Created a domain user named Lab User 01.

```powershell
New-ADUser `
-Name "Lab User 01" `
-GivenName "Lab" `
-Surname "User" `
-SamAccountName "LabUser01" `
-UserPrincipalName "LabUser01@homelab.local" `
-Path "OU=Active Users,DC=homelab,DC=local" `
-AccountPassword (Read-Host "Enter password for LabUser01" -AsSecureString) `
-Enabled $true `
-ChangePasswordAtLogon $true
```

### Password policy encountered

The initial password attempt failed because it did not meet the domain password policy.

The domain policy was inspected:

```powershell
Get-ADDefaultDomainPasswordPolicy |
Select-Object MinPasswordLength, ComplexityEnabled, PasswordHistoryCount, MinPasswordAge, MaxPasswordAge
```

Verified policy settings:

| Policy | Value |
|---|---|
| Minimum password length | 7 |
| Password complexity | Enabled |
| Password history | 24 |
| Minimum password age | 1 day |
| Maximum password age | 42 days |

The account object was subsequently found in Active Directory but was disabled and had no password set. Rather than deleting and recreating it, I recovered the existing account.

## 5. Reset the Account Password

Set a compliant password using a secure PowerShell prompt:

```powershell
$Password = Read-Host "Enter new password for LabUser01" -AsSecureString
```

Reset the password:

```powershell
Set-ADAccountPassword -Identity "LabUser01" -NewPassword $Password -Reset
```

Enabled the account:

```powershell
Enable-ADAccount -Identity "LabUser01"
```

Verified the account:

```powershell
Get-ADUser -Identity "LabUser01" -Properties Enabled, PasswordLastSet, PasswordExpired, PasswordNeverExpires, DistinguishedName |
Select-Object Name, SamAccountName, Enabled, PasswordLastSet, PasswordExpired, PasswordNeverExpires, DistinguishedName
```

Verified results:

- Enabled: True
- PasswordExpired: False
- PasswordNeverExpires: False
- PasswordLastSet: December 10, 2026

No actual passwords were included in the lab documentation.

## 6. Modify User Account Properties

Updated the user's department, description, and job title.

```powershell
Set-ADUser -Identity "LabUser01" `
-Department "IT" `
-Description "Week 17 Day 4 Active Directory training account" `
-Title "IT Support Trainee"
```

Verified the updated attributes:

```powershell
Get-ADUser -Identity "LabUser01" -Properties Department,Description,Title |
Select-Object Name, SamAccountName, Department, Description, Title
```

Verified results:

| Attribute | Value |
|---|---|
| Name | Lab User 01 |
| SamAccountName | LabUser01 |
| Department | IT |
| Description | Week 17 Day 4 Active Directory training account |
| Title | IT Support Trainee |

## 7. Disable and Re-enable the Account

Practiced disabling the account:

```powershell
Disable-ADAccount -Identity "LabUser01"
```

Verified that the account was disabled:

```powershell
Get-ADUser -Identity "LabUser01" |
Select-Object Name, SamAccountName, Enabled
```

Result: `Enabled = False`

Re-enabled the account:

```powershell
Enable-ADAccount -Identity "LabUser01"
```

Verified that the account was enabled again.

Result: `Enabled = True`

## 8. Reset a Domain User's Password

Practiced a second password reset using a new secure prompt:

```powershell
$NewPassword = Read-Host "Enter replacement password for LabUser01" -AsSecureString
```

Reset the password:

```powershell
Set-ADAccountPassword -Identity "LabUser01" -NewPassword $NewPassword -Reset
```

Verified password properties:

```powershell
Get-ADUser -Identity "LabUser01" -Properties PasswordLastSet,PasswordExpired,PasswordNeverExpires |
Select-Object Name,SamAccountName,PasswordLastSet,PasswordExpired,PasswordNeverExpires
```

Verified results:

- PasswordLastSet: December 10, 2026, 9:18:01 PM
- PasswordExpired: False
- PasswordNeverExpires: False

## 9. Inspect Active Directory Group Membership

Checked the groups assigned to the test account:

```powershell
Get-ADPrincipalGroupMembership -Identity "LabUser01" |
Select-Object Name, GroupScope, GroupCategory
```

Initial membership:

| Group | Scope | Category |
|---|---|---|
| Domain Users | Global | Security |

This confirmed the account's membership in the standard Domain Users group.

## 10. Add the User to the IT_Support Security Group

Added LabUser01 to the existing IT_Support group:

```powershell
Add-ADGroupMember -Identity "IT_Support" -Members "LabUser01"
```

Verified group membership:

```powershell
Get-ADGroupMember -Identity "IT_Support" |
Select-Object Name, SamAccountName, objectClass
```

Verified members included:

- Alice Smith
- Bob Johnson
- Carol Davis
- Lab User 01

This demonstrated department-based access management through Active Directory security groups.

## 11. Final Account Verification

Performed a final inspection of the account:

```powershell
Get-ADUser -Identity "LabUser01" -Properties Department,Title,Description,Enabled,PasswordLastSet,PasswordExpired |
Select-Object Name,SamAccountName,Department,Title,Enabled,PasswordLastSet,PasswordExpired,DistinguishedName
```

### Final verified configuration

| Property | Verified value |
|---|---|
| Name | Lab User 01 |
| Username | LabUser01 |
| Department | IT |
| Title | IT Support Trainee |
| Enabled | True |
| PasswordExpired | False |
| PasswordLastSet | December 10, 2026, 9:18:01 PM |
| Organizational Unit | Active Users |
| Distinguished Name | CN=Lab User 01,OU=Active Users,DC=homelab,DC=local |

Group membership was separately verified in both Domain Users and IT_Support.

## 12. Skills Demonstrated

- Active Directory user account provisioning.
- PowerShell-based account administration.
- Domain password policy inspection.
- Secure password entry and password resets.
- User attribute management.
- Account enablement and disablement.
- Security group membership administration.
- Account verification and troubleshooting.
- Least-privilege access management.

## 13. Troubleshooting Notes

The initial account creation attempt encountered a password policy rejection. The account object was subsequently located in a disabled state without a password. I recovered the existing object by setting a compliant password and enabling the account.

This exercise reinforced the importance of checking account existence and state before attempting to recreate an account.

## 14. Lab Outcome

Successfully created and administered the `LabUser01` domain account in the existing `homelab.local` Active Directory environment.

Verified account attributes, password properties, enablement state, organizational unit placement, and security group membership.
