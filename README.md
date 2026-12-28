# Secure Multi-Site Enterprise Network (Cisco Packet Tracer)

A headquarters, two branches, an ISP and a DMZ, built and tested in Cisco Packet Tracer.

## Features

| Area | What is configured |
|---|---|
| Switching | VLANs, 802.1Q trunks, LACP EtherChannel at HQ |
| Inter-VLAN routing | Router-on-a-stick at HQ, layer 3 switch at Branch A |
| Routing | OSPF (HQ, Branch A), RIPv2 (Branch B), redistribution, default route |
| Addressing | DHCP at HQ-R1 with relay for Branch A, local DHCP at Branch B |
| Wireless | WPA2-PSK access point at Branch B |
| Firewall | ASA 5506-X with inside, outside and DMZ zones |
| NAT | PAT for internal users, static NAT for the DMZ web server |
| Access control | ACL allowing only HTTP to the DMZ server from outside |
| Management | SSH v2 on HQ-R1, limited to the HQ IT VLAN |

## Addressing

| Network | Subnet |
|---|---|
| HQ Sales (VLAN 10) | 10.1.10.0/24 |
| HQ IT (VLAN 20) | 10.1.20.0/24 |
| HQ Management (VLAN 99) | 10.1.99.0/24 |
| DMZ | 10.1.50.0/24 |
| HQ-R1 to ASA | 10.1.254.0/30 |
| Branch A Sales and IT | 10.2.10.0/24, 10.2.20.0/24 |
| Branch A router to switch | 10.2.100.0/30 |
| Branch B LAN | 10.3.10.0/24 |
| WAN links to branches | 10.255.1.0/30, 10.255.2.0/30 |
| ASA to ISP | 203.0.113.0/30 |
| Internet server LAN | 198.51.100.0/24 |

## Tests

- Inter-VLAN and site-to-site pings succeed.
- Clients receive addresses through DHCP.
- The internet server loads the DMZ web page at `http://203.0.113.10`.
- SSH to HQ-R1 works from PC-IT and is refused from PC-Sales.

## Repository layout

- `enterprise-network.pkt`: the lab file
- `configs/`: device configurations with passwords removed
- `screenshots/`: test evidence

## Planned

Port security, DHCP snooping, site-to-site IPsec VPN, NTP and syslog.