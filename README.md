# Enterprise Network Design and Security

A Cisco Packet Tracer project demonstrating a segmented enterprise network using router-on-a-stick inter-VLAN routing, DHCP, centralized server services, access control lists (ACLs), SSH management, and switch port security.

## Project overview

The network is built around:
- **1 × Cisco 2911 router** (MainRouter)
- **2 × Cisco Catalyst 2960 switches** (S1 and S2)
- **1 × Server-PT**
- End devices representing Accounts, HR, IT and management users

The router provides inter-VLAN routing through 802.1Q subinterfaces on its GigabitEthernet 0/0 link. S1 connects to the router and to S2; the switches extend the VLANs to the end devices and server.

## Network objectives

- Separate departments using VLANs.
- Provide IPv4 addressing through DHCP for client networks.
- Route between VLANs using router-on-a-stick.
- Host shared network services on a central server.
- Apply IPv4 ACLs to restrict selected interdepartmental traffic.
- Secure device administration using SSH version 2.
- Apply switch port security on access ports and shut down unused ports.

## VLAN and IPv4 addressing plan

| VLAN | Name | Network | Default gateway |
|---:|---|---|---|
| 10 | Accounts | 192.168.50.0/26 | 192.168.50.1 |
| 20 | HR | 192.168.50.64/27 | 192.168.50.65 |
| 30 | IT | 192.168.50.96/27 | 192.168.50.97 |
| 40 | Servers | 192.168.50.128/28 | 192.168.50.129 |
| 99 | Management | 192.168.50.144/28 | 192.168.50.145 |

The server uses the static IPv4 address **192.168.50.131/28**, with gateway **192.168.50.129** and DNS address **192.168.50.131**.

## IPv6 addressing

The project uses the documentation prefix `2001:DB8:ACAD::/48`, with a /64 subnet for each VLAN:
- VLAN 10: `2001:DB8:ACAD:10::/64`
- VLAN 20: `2001:DB8:ACAD:20::/64`
- VLAN 30: `2001:DB8:ACAD:30::/64`
- VLAN 40: `2001:DB8:ACAD:40::/64`
- VLAN 99: `2001:DB8:ACAD:99::/64`

The router's VLAN gateway address is `::1` in each subnet. IPv6 routing is enabled on MainRouter. IPv6 ACL enforcement is not represented as a completed feature in this project documentation.

## VLAN placement and switching

| Switch | Port | Assignment |
|---|---|---|
| S1 | Fa0/1 | Trunk to MainRouter |
| S1 | Fa0/5 | Trunk to S2 |
| S1 | Fa0/2 | VLAN 10 – Accounts |
| S1 | Fa0/3 | VLAN 20 – HR |
| S1 | Fa0/4 | VLAN 30 – IT |
| S1 | Fa0/6 | VLAN 99 – Management |
| S2 | Fa0/1 | Trunk to S1 |
| S2 | Fa0/2 | VLAN 20 – HR |
| S2 | Fa0/3 | VLAN 40 – Servers |
| S2 | Fa0/4 | VLAN 30 – IT |
| S2 | Fa0/5 | VLAN 10 – Accounts |

Trunk links carry VLANs 10, 20, 30, 40 and 99.

## Network services

The central Server-PT is configured to provide network services including DHCP, DNS, web (HTTP/HTTPS) and file services. DHCP pools are configured on MainRouter for the client VLANs and the management VLAN; the server uses a static address.

## Security configuration

- **Inter-VLAN filtering:** IPv4 ACLs are applied inbound on the router subinterfaces for Accounts, HR and Management.
- **Department separation:** tests confirmed that Accounts-to-HR and HR-to-Accounts communication is blocked.
- **Shared server access:** tests confirmed that Accounts and HR clients can reach the server.
- **IT access:** tests confirmed that IT clients can reach the tested networks.
- **Management access:** SSH version 2 was tested to MainRouter (`192.168.50.145`), S1 (`192.168.50.146`) and S2 (`192.168.50.147`).
- **Switch access-port protection:** port security with sticky MAC learning and shutdown violation mode was configured on access ports. Sticky MAC learning depends on a device having transmitted through the port.
- **Unused ports:** unused switch ports were administratively shut down.

The ACL policy includes explicit department-to-department restrictions, while other traffic is permitted by the configured rules. This should not be interpreted as a fully restrictive, least-privilege firewall policy.

## Verification performed

The following connectivity and management checks were performed in Packet Tracer:
- Accounts and HR communication was blocked in both directions.
- Accounts and HR clients could reach the central server.
- IT clients could reach the tested networks.
- SSH version 2 access to the router and both switches was successful.

## Repository contents

```text
.
├── README.md
├── packet-tracer/
│   └── enterprise-network.pkt
├── configurations/
│   └── README.md
└── documentation/
    ├── addressing-plan.md
    └── security-and-testing.md
```

## Opening the project

1. Install Cisco Packet Tracer.
2. Clone or download this repository.
3. Open `packet-tracer/enterprise-network.pkt` in Packet Tracer.
4. Inspect the topology and device configurations.

## Notes

- This is a learning and portfolio project built in Cisco Packet Tracer.
- Device passwords and other secrets are intentionally not published.
- The Packet Tracer file is the primary runnable project artifact.
- Configuration documentation records the design and verified behavior; it is not a substitute for inspecting the device configurations in the Packet Tracer file.

## Technologies

Cisco Packet Tracer · Cisco IOS · VLANs · 802.1Q trunking · Router-on-a-stick · IPv4 · IPv6 · DHCP · DNS · ACLs · SSH · Switch port security
