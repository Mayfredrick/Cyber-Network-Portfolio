# Week 15 – Day 6: Windows Network Troubleshooting and Remote Connectivity

## Ticket Information

- **Ticket ID:** HD-1506
- **Priority:** Normal
- **Category:** Network and Remote Connectivity
- **Operating System:** Windows 11 Pro N, 26H2
- **Workstation:** WIN-11-PC1
- **Status:** Investigation completed; root cause not fully confirmed

## 1. Issue Description

A user reported being able to access some network resources but occasionally experiencing difficulty connecting to another computer on the network.

The goal of this lab was to inspect the workstation's network configuration and test basic network connectivity and DNS resolution.

## 2. Network Configuration

The following configuration was observed:

| Setting | Value |
|---|---|
| Network adapter | Intel(R) 82574L Gigabit Network Connection |
| IPv4 address | 192.168.114.11 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.114.2 |
| DHCP enabled | Yes |
| DHCP server | 192.168.114.253 |
| DNS server | 192.168.114.2 |
| Connection-specific DNS suffix | localdomain |

The workstation uses VMware VMnet8 NAT networking.

## 3. Troubleshooting Performed

### Step 1: Verify network configuration

Used:

```powershell
ipconfig /all
```

Confirmed the workstation's IPv4 configuration, gateway, DHCP server, DNS server, and connection-specific DNS suffix.

### Step 2: Test default gateway connectivity

Used:

```powershell
ping 192.168.114.2
```

**Result:** Replies received from the default gateway.

### Step 3: Test external IP connectivity

Used:

```powershell
ping 8.8.8.8
```

**Result:** Successful, with 0% packet loss.

### Step 4: Test DNS resolution

Used:

```powershell
nslookup google.com
```

The local DNS server returned:

```text
Server:  UnKnown
Address:  192.168.114.2

Name:    google.com.localdomain
Address: 142.250.31.139
```

The DNS lookup returned an IP address, but the returned name included an unexpected `localdomain` suffix.

### Step 5: Compare with Google Public DNS

Used:

```powershell
nslookup google.com 8.8.8.8
```

**Result:** Google Public DNS successfully returned the expected `google.com` name and multiple IP addresses.

### Step 6: Inspect Windows DNS configuration

Used:

```powershell
Get-DnsClient
```

Observed:
- Ethernet0 connection-specific DNS suffix: `localdomain`
- DNS suffix search list: empty
- Loopback adapter had no connection-specific suffix.

Also inspected the adapter using:

```powershell
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "IPEnabled=True" |
Select-Object Description, DHCPEnabled, DHCPServer, DNSDomain, DNSDomainSuffixSearchOrder
```

The adapter reported:
- DHCP enabled: True
- DHCP server: `192.168.114.253`
- DNS domain: `localdomain`
- DNS domain suffix search order: empty

### Step 7: Inspect VMware DHCP configuration

Opened VMware Workstation's Virtual Network Editor and inspected VMnet8.

Observed:
- Local DHCP service is enabled.
- DHCP Settings did not display a Domain Name field.

The Windows VM's DHCP lease was renewed using:

```powershell
ipconfig /release
ipconfig /renew
```

After renewal, the connection-specific DNS suffix remained `localdomain`.

## 4. Findings

| Test | Result |
|---|---|
| Default gateway connectivity | Successful |
| External IP connectivity | Successful |
| Local DNS lookup | Returned an IP with `localdomain` suffix |
| Google Public DNS lookup | Successful |
| DNS suffix inspection | `localdomain` configured on Ethernet0 |
| DHCP lease renewal | Suffix remained present |

The local DNS server returned `google.com.localdomain` rather than `google.com`.

The comparison with Google Public DNS showed that the public DNS server returned the expected hostname.

The source of the `localdomain` suffix has not been conclusively identified. Although VMware DHCP is enabled, the available results do not prove that VMware DHCP supplied the suffix.

## 5. Conclusion

Basic network connectivity was working during testing. The workstation successfully reached its default gateway and an external IP address.

DNS resolution also returned an IP address through the local DNS server, but the returned hostname included an unexpected `localdomain` suffix.

The issue was narrowed to a DNS suffix configuration or response difference. However, the original intermittent connectivity problem was not fully reproduced, and the root cause was not confirmed.

No permanent network configuration changes were made.

## 6. Skills Practiced

- Windows IP configuration troubleshooting
- DHCP and DNS configuration inspection
- Default gateway connectivity testing
- External network connectivity testing
- DNS lookup troubleshooting
- Comparing local and public DNS responses
- VMware NAT network inspection
- Recording findings and documenting unresolved issues

## 7. Commands Practiced

```powershell
ipconfig /all
ping 192.168.114.2
ping 8.8.8.8
nslookup google.com
nslookup google.com 8.8.8.8
Get-DnsClient
Get-DnsClientServerAddress -AddressFamily IPv4
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "IPEnabled=True"
ipconfig /release
ipconfig /renew
```

**Lab Outcome:** Completed basic Windows network troubleshooting and identified an unresolved DNS suffix behavior without making unnecessary configuration changes.
