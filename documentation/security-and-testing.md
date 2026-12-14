# Security controls and verification

## Implemented controls

### IPv4 ACLs

Inbound IPv4 ACLs are applied to the router subinterfaces for:
- VLAN 10 — Accounts (`Accounts_IN`)
- VLAN 20 — HR (`HR_IN`)
- VLAN 99 — Management (`MANAGEMENT_IN`)

The tested policy blocks Accounts-to-HR and HR-to-Accounts communication. Accounts and HR clients can reach the central server, and IT clients can reach the tested networks.

The configured department ACLs include a broad permit rule after the explicit department restrictions. Therefore, the project demonstrates targeted network restrictions, not a comprehensive least-privilege firewall policy.

### Secure management

SSH version 2 access was tested to:
- MainRouter — `192.168.50.145`
- S1 — `192.168.50.146`
- S2 — `192.168.50.147`

### Switch port security

Port security was configured on access ports with sticky MAC learning and shutdown violation handling. A sticky address is learned when a device sends traffic through the relevant port; not every configured port necessarily has a learned address at all times.

Unused switch ports were administratively shut down.

## Verification carried out in Packet Tracer

| Test | Observed result |
|---|---|
| Accounts to HR | Blocked |
| HR to Accounts | Blocked |
| Accounts to server | Successful |
| HR to server | Successful |
| IT to tested networks | Successful |
| SSH to MainRouter | Successful |
| SSH to S1 | Successful |
| SSH to S2 | Successful |
| Server network services | Confirmed working in the simulation |

## Scope and accuracy notes

- IPv6 routing is enabled, but IPv6 ACL enforcement is not documented as implemented.
- Port security was configured; sticky MAC learning occurs as connected endpoints generate traffic.
- Do not interpret the tests above as a complete security audit or exhaustive validation of every possible traffic flow.
- Credentials are intentionally excluded from this repository.
