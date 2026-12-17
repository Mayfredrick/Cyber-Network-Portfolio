# Week 18 – Day 4: Linux Package Management and Software Installation

## Lab Overview

**Lab ID:** IN-1804  
**Operating System:** CentOS Stream 10 (Coughlan)  
**Package Manager:** DNF  
**Package Management Database:** RPM  
**Environment:** VMware Workstation

## Objectives

- Identify the Linux distribution and package-management tools.
- Inspect enabled software repositories.
- Search for available packages.
- Inspect package information and dependencies.
- Install and verify software.
- Explore installed package files.
- Review package-management transaction history.
- Check for available updates.
- Remove software and verify its removal.

## 1. Operating System and Package Manager

Identified the operating system using:

```bash
cat /etc/os-release
```

Verified the package-management tools:

```bash
dnf --version
```

Observed:
- CentOS Stream 10 (Coughlan)
- DNF 4.20.0
- RPM 4.19.1.1-31.el10.x86_64

## 2. Repository Management

Listed enabled repositories:

```bash
dnf repolist
```

Enabled repositories included:
- CentOS Stream 10 - AppStream
- CentOS Stream 10 - BaseOS
- CentOS Stream 10 - Extras packages

## 3. Package Searching and Inspection

Searched for htop:

```bash
dnf search htop
```

The search returned `pcp-htop`, a Performance Co-Pilot interactive process viewer.

Inspected package details:

```bash
dnf info pcp-htop
```

Checked whether the package was installed:

```bash
rpm -q pcp-htop
```

The package was initially not installed.

## 4. Installing Software

Installed the package:

```bash
sudo dnf install pcp-htop
```

Verified installation:

```bash
rpm -q pcp-htop
```

Verified package information:

```bash
dnf info installed pcp-htop
```

Installed package:
- Name: pcp-htop
- Version: 7.2.3
- Release: 1.el10
- Architecture: x86_64
- Repository: AppStream

## 5. Package Dependencies and Files

Inspected declared dependencies:

```bash
dnf repoquery --requires pcp-htop
```

Dependencies included:
- GNU C library
- Math library
- ncurses terminal library
- Performance Co-Pilot libraries
- Terminal information library

Listed installed package files:

```bash
rpm -ql pcp-htop
```

Identified:
- `/usr/bin/pmtop`
- `/usr/libexec/pcp/bin/pcp-htop`
- `/etc/pcp/htop/`
- `/usr/share/pcp/htop/`
- Package manual pages

Tested the executable:

```bash
pmtop --help
pmtop --version
```

The executable successfully displayed its help information and version.

## 6. Package Integrity Verification

Checked package integrity:

```bash
rpm -V pcp-htop
```

Result: No output.

This indicated that RPM detected no differences in the installed package files it verifies against its recorded metadata.

## 7. Installed Package Inspection

Listed installed packages:

```bash
dnf list installed
```

Inspected the existing `tree` package:

```bash
dnf search tree
dnf info tree
tree --version
```

The package was already installed from the original Anaconda installation.

Used it to inspect the Day 1 practice directory:

```bash
tree ~/linux-day1-practice
```

Observed:

```text
/home/dogo/linux-day1-practice/
└── notes.txt

1 directory, 1 file
```

## 8. Package Transaction History

Reviewed package-management history:

```bash
sudo dnf history list
```

Inspected the installation transaction:

```bash
sudo dnf history info 15
```

Transaction 15 confirmed:
- Operation: Install
- Package: pcp-htop-7.2.3-1.el10.x86_64
- Repository: AppStream
- Result: Success

## 9. Checking for Updates

Checked whether package updates were available:

```bash
sudo dnf check-update
```

Checked the command's exit status:

```bash
echo $?
```

Result: `0`

No package updates were reported as available at the time of the check. No packages were updated during this exercise.

## 10. Removing Software

Practiced package removal:

```bash
sudo dnf remove pcp-htop
```

DNF displayed the proposed transaction:
- Package to remove: pcp-htop
- Version: 7.2.3-1.el10
- Packages removed: 1
- Space freed: 340 KB

The removal was approved and completed successfully.

Verified removal:

```bash
rpm -q pcp-htop
```

Result:

```text
package pcp-htop is not installed
```

## 11. Final Transaction Verification

Reviewed the final package history:

```bash
sudo dnf history list
```

Confirmed:
- Transaction 15: Installed pcp-htop.
- Transaction 16: Removed pcp-htop.
- Both operations completed successfully.

## Skills Practiced

- DNF package management
- RPM package queries
- Repository inspection
- Package installation and removal
- Dependency inspection
- Package file listing
- Package integrity verification
- Transaction history auditing
- Update availability checks
- Linux command-line utility usage

## Lab Conclusion

Successfully completed the CentOS Stream 10 package-management lab.

Practiced searching for, inspecting, installing, verifying, and removing software using DNF and RPM.

Also learned how to inspect package dependencies, locate installed files, check package integrity, and review transaction history.

No broad system upgrade was performed during this lab.
