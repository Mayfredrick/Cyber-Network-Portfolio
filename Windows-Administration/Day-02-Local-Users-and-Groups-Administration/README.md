# Week 17 – Day 2: Local Users and Groups Administration

**Lab ID:** WIN-1702  
**Environment:** Windows workstation – WIN-11-PC1  
**Tools:** Windows PowerShell (Administrator), Local Users and Groups  
**Status:** Completed

## 1. Lab Objectives

The objective was to practice Windows local account administration and understand how group membership controls user permissions.

Skills practiced:
- Creating local Windows user accounts.
- Inspecting local account properties.
- Managing local group membership.
- Enabling and disabling user accounts.
- Updating account descriptions.
- Reviewing password-related settings.
- Applying the principle of least privilege.

## 2. Environment

- Computer: WIN-11-PC1
- Account used for administration: dogos
- Operating system: Windows workstation
- Administrative tool: PowerShell
- Lab account: HelpDeskLab

## 3. Create a Local User

Created a dedicated local account named `HelpDeskLab`.

```powershell
$Password = Read-Host "Enter a password for the lab account" -AsSecureString

New-LocalUser -Name "HelpDeskLab" `
-Password $Password `
-FullName "Help Desk Lab User" `
-Description "Week 17 Day 2 account administration lab"
```

The initial description exceeded the 48-character limit. A shorter description was used successfully.

Verified account creation:

```powershell
Get-LocalUser -Name "HelpDeskLab"
```

**Result:** Account created successfully and enabled.

## 4. Inspect Local Account Properties

```powershell
Get-LocalUser -Name "HelpDeskLab" | Format-List *
```

Verified:
- Username: HelpDeskLab
- Full name: Help Desk Lab User
- Account enabled: True
- Account source: Local
- Password last set: December 8, 2026
- User may change password: True

The account SID was retrieved successfully.

## 5. Local Group Membership

Inspected the local Users group:

```powershell
Get-LocalGroupMember -Group "Users"
```

Added the lab account:

```powershell
Add-LocalGroupMember -Group "Users" -Member "HelpDeskLab"
```

Verified membership:

```powershell
Get-LocalGroupMember -Group "Users"
```

**Result:** WIN-11-PC1\HelpDeskLab appeared in the Users group.

Inspected Administrators membership:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

**Result:** HelpDeskLab was not a member of the Administrators group.

This demonstrated the principle of least privilege.

## 6. Enable and Disable Local Accounts

Disabled the account:

```powershell
Disable-LocalUser -Name "HelpDeskLab"
```

Verified:

```powershell
Get-LocalUser -Name "HelpDeskLab" | Select-Object Name, Enabled
```

Result: Enabled = False.

Re-enabled the account:

```powershell
Enable-LocalUser -Name "HelpDeskLab"
```

Verified again.

Result: Enabled = True.

The account was preserved throughout the process; it was not deleted or recreated.

## 7. Modify Account Information

Updated the account description:

```powershell
Set-LocalUser -Name "HelpDeskLab" `
-Description "Standard user for IT support training"
```

Verified:

```powershell
Get-LocalUser -Name "HelpDeskLab" |
Select-Object Name, FullName, Description, Enabled
```

Final verified description:

`Standard user for IT support training`

## 8. Password Settings and Troubleshooting

Inspected password-related properties:

```powershell
Get-LocalUser -Name "HelpDeskLab" |
Format-List Name, PasswordRequired, PasswordLastSet, PasswordExpires, UserMayChangePassword
```

Observed:
- PasswordRequired: False
- PasswordLastSet: December 8, 2026
- PasswordExpires: January 19, 2027
- UserMayChangePassword: True

The account reported PasswordRequired = False despite a password having been supplied during creation.

Troubleshooting observations:
- `Set-LocalUser` on this system does not expose a `-PasswordRequired` parameter.
- `wmic` was unavailable.
- An ADSI attempt to update the property did not succeed.
- The discrepancy was not resolved during this lab.

No claim is made that the password-required setting was corrected.

## 9. Final Verification

Account verification:

```powershell
Get-LocalUser -Name "HelpDeskLab" |
Format-List Name, FullName, Enabled, Description, SID
```

Final account state:

| Property | Verified result |
|---|---|
| Username | HelpDeskLab |
| Full name | Help Desk Lab User |
| Enabled | True |
| Description | Standard user for IT support training |
| Account type | Local |
| Users group | Member |
| Administrators group | Not a member |

The account SID was retrieved and recorded in the lab console output.

## 10. Knowledge Check

**Result: 5/5 – 100%**

Successfully answered all five questions covering:
- Standard user group membership.
- Disabling local accounts.
- Enabling local accounts.
- Inspecting Administrators group membership.
- The principle of least privilege.

## 11. Skills Demonstrated

This lab provided practical experience with Windows account administration relevant to entry-level IT Support and Help Desk responsibilities.

Skills demonstrated:
- Local user provisioning.
- Account lifecycle management.
- Group membership administration.
- Permission verification.
- Basic account security troubleshooting.
- PowerShell administration.
- Least-privilege access management.

## 12. Conclusion

Successfully created and administered a dedicated local Windows account, managed its group memberships, tested account enablement and disablement, and verified its final configuration.

The password-required property discrepancy remains documented as an unresolved observation.

**Lab WIN-1702 completed.**
