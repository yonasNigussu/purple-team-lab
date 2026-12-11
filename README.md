# Purple Team Lab

Home lab for practicing Active Directory attacks and building detections for them.
Every attack is run, logged, detected, and mapped to MITRE ATT&CK.

## Network (10.10.10.0/24, isolated VirtualBox NAT Network)

| Host  | IP           | Role                          |
|-------|--------------|-------------------------------|
| DC01  | 10.10.10.10  | Domain controller (lab.local) |
| WS01  | 10.10.10.20  | Windows 11 workstation        |
| Kali  | 10.10.10.50  | Attacker                      |
| Wazuh | 10.10.10.100 | SIEM                          |

## Roadmap

- [x] Week 1: Lab network and attacker machine
- [x] Week 2: Active Directory (DC01 + WS01)
- [ ] Week 3: Wazuh SIEM + Sysmon logging
- [ ] Week 4: Kerberoasting: attack + detection
- [ ] Weeks 5-6: Password spraying, AS-REP roasting, DCSync
- [ ] Weeks 7-8: Lateral movement and persistence
- [ ] Week 9: Cloud attack + detection
- [ ] Week 10: Sigma detection rule library
