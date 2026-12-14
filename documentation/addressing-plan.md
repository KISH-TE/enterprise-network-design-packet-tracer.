# VLAN and IP addressing plan

## IPv4

| VLAN | Department / purpose | Network | Prefix | Default gateway |
|---:|---|---|---:|---|
| 10 | Accounts | 192.168.50.0 | /26 | 192.168.50.1 |
| 20 | HR | 192.168.50.64 | /27 | 192.168.50.65 |
| 30 | IT | 192.168.50.96 | /27 | 192.168.50.97 |
| 40 | Servers | 192.168.50.128 | /28 | 192.168.50.129 |
| 99 | Management | 192.168.50.144 | /28 | 192.168.50.145 |

### Server

| Setting | Value |
|---|---|
| IPv4 address | 192.168.50.131 |
| Prefix | /28 |
| Default gateway | 192.168.50.129 |
| DNS | 192.168.50.131 |

### Switch management addresses

| Device | Management address |
|---|---|
| MainRouter | 192.168.50.145 |
| S1 | 192.168.50.146 |
| S2 | 192.168.50.147 |

## IPv6

Documentation prefix: `2001:DB8:ACAD::/48`.

| VLAN | IPv6 subnet | Router gateway |
|---:|---|---|
| 10 | 2001:DB8:ACAD:10::/64 | 2001:DB8:ACAD:10::1 |
| 20 | 2001:DB8:ACAD:20::/64 | 2001:DB8:ACAD:20::1 |
| 30 | 2001:DB8:ACAD:30::/64 | 2001:DB8:ACAD:30::1 |
| 40 | 2001:DB8:ACAD:40::/64 | 2001:DB8:ACAD:40::1 |
| 99 | 2001:DB8:ACAD:99::/64 | 2001:DB8:ACAD:99::1 |

IPv6 routing is enabled on MainRouter. This addressing plan documents the configured router gateway subnets; it does not claim that IPv6 ACL-based segmentation was implemented.
