# Lab Notes

Purple team home lab: Active Directory attacks, logging and detections, mapped to MITRE ATT&CK.

## Lab state

| Host  | IP           | OS                          | Role                           |
|-------|--------------|-----------------------------|--------------------------------|
| DC01  | 10.10.10.10  | Windows Server 2022 (eval)  | Domain controller (lab.local)  |
| WS01  | 10.10.10.20  | Windows 11 Enterprise (eval)| Domain-joined workstation      |
| Kali  | 10.10.10.50  | Kali Linux                  | Attacker                       |
| Wazuh | 10.10.10.100 | Ubuntu (planned)            | SIEM (Week 3)                  |

- Host: personal PC, 32 GB RAM, VirtualBox, VMs stored in `D:\Lab\VMs`
- Network: VirtualBox NAT Network `LabNet`, 10.10.10.0/24, DHCP off, gateway 10.10.10.1
- Domain: `lab.local`, NetBIOS `LAB`
- Start order: DC01 first, shut down last

---

## 2026-12-09: Lab setup (Week 1)

### Done
- Created isolated NAT Network `LabNet` (10.10.10.0/24, DHCP off)
- Moved Kali onto LabNet: IP 10.10.10.50/24, gateway 10.10.10.1
- Downloaded Windows Server 2022 and Windows 11 Enterprise evaluation ISOs (official Microsoft Evaluation Center)
- Installed DC01: Windows Server 2022 Standard Evaluation (Desktop Experience), 4 GB RAM, 2 CPU, 60 GB disk
- DC01: static IP 10.10.10.10, renamed to DC01
- Installed WS01: Windows 11 Enterprise Evaluation with EFI + TPM 2.0 + Secure Boot
- Installed Guest Additions on both
- Snapshots: `Clean install` on DC01 and WS01

### Commands
```
VBoxManage natnetwork add --netname LabNet --network "10.10.10.0/24" --enable --dhcp off
```
```
# Kali static IP
sudo nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 10.10.10.50/24 ipv4.gateway 10.10.10.1 ipv4.dns 1.1.1.1
sudo nmcli con up "Wired connection 1"
```
```
# DC01 static IP + rename
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.10.10 -PrefixLength 24 -DefaultGateway 10.10.10.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 1.1.1.1
Rename-Computer -NewName DC01 -Restart
```

### Tips
- Ctrl+Alt+Del inside a VM: Right Ctrl + Delete (or Input > Keyboard > Insert Ctrl-Alt-Del)
- Evaluation licences: check with `slmgr /dlv`, extend with `slmgr /rearm`

---

## 2026-12-10: Domain build (Week 2)

### Done
- Promoted DC01 to domain controller: domain `lab.local`, NetBIOS `LAB`, DNS installed
- Added DNS forwarder 1.1.1.1 on DC01
- WS01: IP 10.10.10.20, DNS 10.10.10.10, joined `lab.local`
- Kali: DNS pointed to DC01 (10.10.10.10)
- Snapshots: `Domain ready` on DC01, WS01, Kali

### Commands
```
# DC01
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB" -InstallDns -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM password") -Force
Add-DnsServerForwarder -IPAddress 1.1.1.1
```
```
# WS01
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.10.20 -PrefixLength 24 -DefaultGateway 10.10.10.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.10.10
Rename-Computer -NewName WS01 -Restart
Add-Computer -DomainName lab.local -Credential LAB\Administrator -Restart
```

### Problems and fixes
1. **Join + rename in one command failed** ("username or password is incorrect")
   - Fix: rename first, restart, then join the domain as separate steps
2. **"The specified network name is no longer available"** during the join
   - Cause: DC01 network profile was Private, so the firewall blocked SMB/LDAP
3. **DC01 network profile stuck on Private after promotion**
   - `Restart-Service NlaSvc -Force` failed: netprofm dependency could not stop
   - DC01 DNS was already correct (127.0.0.1)
   - Fix:
     ```
     Set-DnsClient -InterfaceAlias "Ethernet" -ConnectionSpecificSuffix "lab.local"
     Disable-NetAdapter -Name "Ethernet" -Confirm:$false
     Enable-NetAdapter -Name "Ethernet"
     ```
     Result: `DomainAuthenticated`
   - Made permanent:
     ```
     sc.exe config NlaSvc start= delayed-auto
     New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\NlaSvc\Parameters" -Name AlwaysExpectDomainController -PropertyType DWord -Value 1 -Force
     ```

---

## 2026-12-11: Kali DNS change

### Why
DNS through DC01 broke internet lookups when DC01 was off, and slowed internet PoC testing.

### Done
- Kali DNS set to 1.1.1.1 only
- Lab names resolved through `/etc/hosts`

### Commands
```
sudo nmcli con mod "Wired connection 1" ipv4.dns "1.1.1.1"
sudo nmcli con up "Wired connection 1"
echo "10.10.10.10 dc01.lab.local dc01 lab.local" | sudo tee -a /etc/hosts
echo "10.10.10.20 ws01.lab.local ws01" | sudo tee -a /etc/hosts
```

### Notes
- AD tools: pass the DC directly (Impacket `-dc-ip 10.10.10.10`)
- Need full AD DNS (SRV records)? Temporarily set Kali DNS back to 10.10.10.10
- WS01 and DC01 keep DC01 as their only DNS (domain members must use AD DNS only)

---

## Next
- [ ] Write-up: lab build + DC "Private profile" fix
- [ ] Add users, groups and a vulnerable service account (for Kerberoasting)
- [ ] Week 3: Wazuh SIEM + Sysmon on DC01 and WS01
