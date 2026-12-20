# Week 19 – Day 4: System Hardening and Security Configuration

**Lab ID:** CY-1904  
**Platform:** Windows 11 and CentOS Stream 10  
**Focus:** Operating System Hardening, Firewall Configuration, Endpoint Protection, SSH Security, and Security Assessment

## 1. Lab Objectives

- Understand operating system hardening principles.
- Inspect Microsoft Defender protection settings.
- Review Windows Defender Firewall profiles and inbound rules.
- Identify unnecessary network exposure.
- Verify SELinux enforcement.
- Review Linux SSH security configuration.
- Inspect Windows Remote Management (WinRM).
- Identify security improvement opportunities without disrupting existing services.

## 2. Windows Security Assessment

### Microsoft Defender

Verified the following settings using PowerShell:

| Protection Setting | Result |
|---|---|
| Antivirus Enabled | True |
| Real-Time Protection | True |
| Behavior Monitoring | True |
| IOAV Protection | True |
| Network Inspection System | True |

**Installed Defender versions:**

- Antivirus platform: 4.18.26100.4
- Antivirus service: 4.18.26100.4
- Security intelligence: 1.467.93.0
- Last security intelligence update: December 20, 2026

A Defender-initiated update installation was also confirmed in the Windows Update log.

### Windows Firewall

Verified all three firewall profiles:

| Profile | Enabled | Effective Inbound | Effective Outbound |
|---|---|---|---|
| Domain | True | Block | Allow |
| Private | True | Block | Allow |
| Public | True | Block | Allow |

The firewall was enabled on all profiles, with inbound traffic blocked by default.

### Inbound Application Exceptions

Identified four enabled inbound Allow rules:

| Application | Rules | Profile | Action |
|---|---:|---|---|
| PyCharm | 2 | Public | Allow |
| Aptana Studio | 2 | Public | Allow |

Verified executable paths:

- PyCharm: `C:\users\dogos\appdata\local\programs\pycharm\bin\pycharm64.exe`
- Aptana Studio: `C:\users\dogos\appdata\roaming\appcelerator\aptana studio\aptanastudio3.exe`

Neither application appeared in the TCP listening-port snapshot taken during the assessment. This does not establish whether either application uses UDP or may listen later.

**Security observation:** These Public-profile exceptions should be reviewed to determine whether inbound access is necessary. No firewall rules were removed or modified.

### Windows Listening Ports

Inspected TCP listening ports and identified services requiring security awareness, including:

- TCP 135 – RPC Endpoint Mapper
- TCP 139 – NetBIOS Session Service
- TCP 445 – SMB
- TCP 5985 – WinRM HTTP
- TCP 47001 – Windows service listener

Also observed dynamic RPC ports and loopback-only application listeners.

The presence of a listening port does not automatically establish a vulnerability. Each service should be assessed according to its purpose, exposure, and access controls.

### Windows Remote Management (WinRM)

Verified:

- WinRM service running.
- Startup type: Automatic.
- HTTP listener enabled on port 5985.
- `AllowUnencrypted`: False.
- Service authentication: Kerberos and Negotiate enabled.
- Basic authentication on the service: False.
- TrustedHosts: Empty.

**Security observation:** WinRM should be restricted to trusted management networks and protected through appropriate authentication and encryption.

No WinRM settings were changed.

## 3. Linux Security Assessment – CentOS Stream 10

### Firewall

Verified:

- firewalld running.
- Active zone: public.
- Network interface: ens33.
- Allowed services: cockpit, dhcpv6-client, ssh.

### SELinux

Verified:

`getenforce` returned:

`Enforcing`

This confirms that SELinux security policies are actively enforced.

### SSH Security

Verified:

- SSH service running and enabled.
- SSH listening on port 22.
- Public-key authentication enabled.
- Public-key-only login successfully tested.
- Password authentication remains enabled.
- Root login remains permitted.

**Security observation:** Consider disabling password-based SSH authentication and root login only after confirming alternative administrative access and recovery methods.

No SSH configuration changes were made.

## 4. Security Findings and Recommendations

| Finding | Recommendation |
|---|---|
| PyCharm Public inbound exceptions | Confirm whether inbound access is required; restrict if unnecessary. |
| Aptana Public inbound exceptions | Confirm whether inbound access is required; restrict if unnecessary. |
| WinRM HTTP listener | Restrict remote management access to trusted networks. |
| SSH password authentication enabled | Consider key-only authentication after validating recovery access. |
| SSH root login permitted | Consider disabling direct root login after validating administrative access. |
| Multiple Windows listening ports | Review service purpose and network exposure before changing anything. |

## 5. Practical Assessment

Completed three scenario-based questions.

1. Recommended restricting unnecessary inbound firewall exceptions.
2. Correctly explained SELinux Enforcing mode.
3. Identified appropriate security controls for WinRM.

**Assessment result: 3/3 correct.**

## 6. Key Lessons Learned

- System hardening reduces unnecessary attack surfaces.
- Microsoft Defender provides multiple layers of endpoint protection.
- Windows Firewall should follow least-privilege principles.
- Public-profile inbound exceptions deserve careful review.
- SELinux adds mandatory access control to Linux.
- SSH public-key authentication provides a stronger administrative access option than relying solely on passwords.
- Remote administration services should be protected and restricted.
- A listening port is not automatically a security vulnerability.
- Security assessment should precede configuration changes.

## 7. Lab Completion Summary

Successfully completed a security configuration assessment of Windows 11 and CentOS Stream 10.

Inspected endpoint protection, firewall policies, application exceptions, listening ports, WinRM, SELinux, and SSH.

Identified security improvement opportunities and documented recommendations.

**No Windows Firewall, WinRM, SSH, SELinux, or Linux service configuration changes were made during this lab.**
