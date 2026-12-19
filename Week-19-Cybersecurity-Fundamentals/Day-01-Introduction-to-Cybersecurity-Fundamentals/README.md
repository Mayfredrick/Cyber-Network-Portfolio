# Week 19 – Day 1: Introduction to Cybersecurity Fundamentals

## Lab ID
CY-1901

## Objective

Understand foundational cybersecurity concepts and inspect existing security controls on a CentOS Stream 10 Linux system.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | CentOS Stream 10 (Coughlan) |
| Linux User | dogo |
| Network Interface | ens33 |
| IP Address | 192.168.114.20 |
| Firewall | firewalld |
| Security Framework | SELinux |
| SSH | OpenSSH |

## 1. Introduction to Cybersecurity

Cybersecurity is the practice of protecting computer systems, networks, applications, and information against unauthorized access, damage, disruption, and theft.

### The CIA Triad

- **Confidentiality:** Protecting information from unauthorized access.
- **Integrity:** Ensuring information remains accurate and has not been improperly modified.
- **Availability:** Ensuring systems and information remain accessible when needed.

## 2. Threats, Vulnerabilities, Exploits and Risks

- **Threat:** Something capable of causing harm to a system.
- **Vulnerability:** A weakness that could be exploited.
- **Exploit:** A technique or method used to take advantage of a vulnerability.
- **Risk:** The potential impact and likelihood of a threat exploiting a vulnerability.

## 3. Linux Account and Privilege Assessment

Commands executed:

```bash
whoami
id
sudo -l
```

Verified findings:

- Current account: `dogo`
- UID: 1000
- Primary group: dogo
- Supplementary group: wheel
- Account has full sudo administrative privileges through `(ALL) ALL`.

**Security observation:** Full sudo access provides administrative capabilities. Administrative privileges should be restricted to authorized users.

## 4. Firewall Security Assessment

Commands executed:

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-services
sudo systemctl is-active firewalld
```

Verified findings:

- Firewall service: Active
- Active zone: public
- Network interface: ens33
- Permitted services:
  - cockpit
  - dhcpv6-client
  - ssh

**Security observation:** Administrative services should be accessible only to trusted users and networks where practical.

## 5. SSH Security Assessment

Command executed:

```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|permitemptypasswords)'
```

Verified configuration:

| Setting | Value |
|---|---|
| PermitRootLogin | yes |
| PubkeyAuthentication | yes |
| PasswordAuthentication | yes |
| PermitEmptyPasswords | no |

**Security observation:** Direct root SSH login and password authentication are enabled. These settings represent potential hardening opportunities.

Recommended improvements include disabling direct root SSH login and considering key-only authentication after verifying access and recovery methods.

No SSH settings were changed during this lab.

## 6. Sensitive File Permissions

Command executed:

```bash
ls -l /etc/shadow
```

Verified output:

```text
----------. 1 root root 1264 Dec 15 08:07 /etc/shadow
```

The file is owned by root and has no traditional read, write, or execute permission bits set.

**Security observation:** The `/etc/shadow` file contains protected account authentication information. Its contents were not displayed or included in this documentation.

## 7. SELinux Security Assessment

Command executed:

```bash
sestatus
```

Verified findings:

| Setting | Result |
|---|---|
| SELinux | Enabled |
| Current mode | Enforcing |
| Configured mode | Enforcing |
| Policy | Targeted |

**Security observation:** SELinux provides mandatory access controls as an additional security layer beyond traditional Linux permissions.

## 8. Automatic Security Updates

Commands executed:

```bash
systemctl is-active dnf-automatic.timer
systemctl is-enabled dnf-automatic.timer
rpm -q dnf-automatic
```

Verified findings:

- DNF automatic timer: Inactive
- Timer unit: Not found
- Package: Not installed

**Security observation:** Automatic updates through this DNF mechanism are not configured. Regular security patch management remains important.

## 9. Operating System Identification

Command executed:

```bash
cat /etc/os-release
```

Verified operating system:

- Distribution: CentOS Stream
- Version: 10
- Release: Coughlan
- Release type: Stable

## 10. Security Update Check

Command executed:

```bash
sudo dnf check-update --security
```

The enabled BaseOS, AppStream and Extras repositories responded successfully.

The command returned exit code `0`, and no security-update package list appeared in the captured output.

**Observation:** No available security updates were listed in that check. This does not establish that every installed package is free of vulnerabilities.

## 11. Security Priorities Identified

Based on the assessment, three improvement priorities were identified:

1. **Automatic security updates:** Establish a reliable process for identifying and applying security patches to reduce exposure to known vulnerabilities.
2. **SSH administrative access:** Strengthen authentication by restricting direct root access and preferring verified public-key authentication.
3. **Firewall protection:** Review permitted services and restrict unnecessary network exposure.

## 12. Defense in Depth

Defense in depth means using multiple complementary security controls rather than relying on a single protective measure.

Examples observed in this lab:

- Linux user and sudo permissions.
- Firewalld network filtering.
- SSH authentication.
- Protected system-file permissions.
- SELinux mandatory access controls.
- Security patch management.

## 13. Lab Conclusion

This lab provided practical experience identifying and assessing existing cybersecurity controls on a CentOS Stream 10 system.

I verified Linux administrative privileges, firewall configuration, SSH authentication settings, protected file permissions, SELinux enforcement, and automatic update configuration.

I also identified opportunities to improve SSH security, update management, and firewall restrictions.

**Important:** This was an assessment-only lab. No firewall, SSH, SELinux, package, or system-wide security configuration changes were made.

