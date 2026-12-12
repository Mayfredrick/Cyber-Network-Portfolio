# Week 17 – Day 5: Group Policy Management

**Lab ID:** WIN-1705  
**Topic:** Windows Group Policy Management and Security Configuration  
**Environment:** Windows Server 2022 Datacenter  
**Domain:** `homelab.local`  
**Domain Controller:** `WINSERV22`  
**Server IP:** `192.168.114.12`

## 1. Lab Objectives

The objectives of this lab were to:

- Understand Group Policy Objects (GPOs).
- Inventory existing domain GPOs.
- Inspect domain and Organizational Unit (OU) policy links.
- Create a dedicated test GPO.
- Configure password and account-lockout policies.
- Review GPO security filtering and delegation.
- Generate and inspect a GPO report.
- Verify that existing domain policies remained unchanged.

## 2. Environment Assessment

The lab used an existing Active Directory environment.

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2022 Datacenter |
| Computer name | WINSERV22 |
| Domain | homelab.local |
| Domain Controller IP | 192.168.114.12 |
| Target OU | Active Users |
| Administrative tool | Group Policy Management Console |

## 3. Existing GPO Inventory

Command used:

```powershell
Get-GPO -All |
Select-Object DisplayName, Id, GpoStatus, CreationTime |
Format-Table -AutoSize
```

Six existing GPOs were identified:

1. Default Domain Policy
2. Sales Desktop Policy
3. Default Domain Controllers Policy
4. test1
5. test3
6. IT Desktop Policy

The existing policies were inspected without modifying them.

## 4. Domain and OU GPO Link Inspection

The domain-level GPO links were inspected using:

```powershell
(Get-ADObject -Identity "DC=homelab,DC=local" -Properties gPLink).gPLink
```

Two linked policies were identified:

- test1
- Default Domain Policy

The Active Users OU was inspected using:

```powershell
(Get-ADObject -Identity "OU=Active Users,DC=homelab,DC=local" -Properties gPLink).gPLink
```

The existing linked policy was:

- test3

The test GPO created during this lab was not linked to the domain or Active Users OU.

## 5. Create a Dedicated Test GPO

Created a separate GPO to avoid changing existing domain policies.

```powershell
New-GPO -Name "WIN17-Day5-IT-Security-Policy"
```

Verified the GPO:

```powershell
Get-GPO -Name "WIN17 Day5-IT-Security-Policy" |
Select-Object DisplayName, Id, GpoStatus, CreationTime
```

**Verified GPO details:**

- Display name: WIN17 Day5-IT-Security-Policy
- GPO ID: `2660c105-3157-41e4-b0c5-7c9cbcd02508`
- Status: AllSettingsEnabled

The GPO was configured but deliberately left unlinked.

## 6. Configure Account Lockout Policy

Navigated through Group Policy Management Editor:

Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy

Configured the following settings:

| Policy | Configured value |
|---|---:|
| Account lockout threshold | 5 invalid attempts |
| Account lockout duration | 15 minutes |
| Reset account lockout counter after | 15 minutes |

These settings were saved in the dedicated test GPO.

## 7. Configure Password Policy

Navigated to:

Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy

Configured the following settings:

| Password policy | Configured value |
|---|---:|
| Minimum password length | 8 characters |
| Enforce password history | 10 passwords |
| Minimum password age | 1 day |
| Maximum password age | 42 days |
| Password complexity | Enabled |

The settings were saved in the test GPO.

## 8. Generate and Verify the GPO Report

Generated an HTML report:

```powershell
Get-GPOReport -Name "WIN17 Day5-IT-Security-Policy" -ReportType Html -Path "C:\WIN17-Day5-GPO.html"
```

Opened the report:

```powershell
Invoke-Item "C:\WIN17-Day5-GPO.html"
```

**Verification result:**

The report displayed all five configured password policy settings and all three account-lockout settings.

## 9. Review GPO Security Filtering and Delegation

Inspected the GPO's Scope and Delegation tabs in Group Policy Management Console.

### Security Filtering

The Security Filtering section displayed:

- Authenticated Users

### Delegation Permissions

The following entries and permissions were observed:

| Account or group | Observed permission |
|---|---|
| Authenticated Users | Read |
| Domain Admins | Edit settings, delete, modify security |
| Enterprise Admins | Edit settings, delete, modify security |
| Enterprise Domain Controllers | Read |
| SYSTEM | Edit settings, delete, modify security |

The permissions were reviewed without making changes.

## 10. Verify GPO Linking and Policy Preservation

Checked domain inheritance:

```powershell
Get-GPInheritance -Target "DC=homelab,DC=local" |
Select-Object GpoInheritanceBlocked
```

Result:

```text
False
```

This confirmed that Group Policy inheritance was not blocked at the domain root.

Inspected the domain's `gPLink` attribute and confirmed that the test GPO GUID was absent.

Also inspected the Active Users OU's `gPLink` attribute and confirmed that the test GPO was absent there.

**Final verification:**

- The test GPO exists.
- Its configured settings were verified in the HTML report.
- Its security filtering and delegation were reviewed.
- It was not linked to the domain.
- It was not linked to the Active Users OU.
- Existing domain and OU GPO links were preserved.
- No existing domain policy was modified.

## 11. Important Active Directory Security Lesson

In Active Directory environments, password and account-lockout policies for domain user accounts are normally controlled through domain-level Group Policy or Fine-Grained Password Policies.

Simply linking a password policy GPO to an ordinary OU does not make it the domain password policy for users in that OU.

For this reason, the test GPO was intentionally left unlinked. This allowed policy configuration and inspection without unintentionally changing domain-wide security behavior.

## 12. Skills Practiced

- Group Policy Management Console (GPMC)
- PowerShell Group Policy administration
- GPO creation and inventory
- Domain and OU GPO link inspection
- Password policy configuration
- Account-lockout policy configuration
- Security filtering
- GPO delegation and permissions
- HTML GPO reporting
- Active Directory policy scope and inheritance
- Least-privilege administration
- Change control and configuration verification

## 13. Lab Conclusion

Successfully created and configured a dedicated Group Policy Object for IT security training.

Configured and verified five password policy settings and three account-lockout settings. Reviewed GPO security filtering and delegation permissions and inspected existing domain and OU policy links.

The test GPO remained unlinked throughout the exercise, preserving the existing Active Directory policy configuration.

