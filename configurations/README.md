# Device configurations

This folder is reserved for sanitized IOS configuration exports from the Packet Tracer project.

Recommended files:
- `MainRouter.txt` — router hostname, VLAN subinterfaces, IPv4/IPv6 gateway addressing, DHCP pools, routing and IPv4 ACLs.
- `S1.txt` — VLAN database, trunk/access port assignments, management SVI, SSH and port security.
- `S2.txt` — VLAN database, trunk/access port assignments, management SVI, SSH and port security.

## Publishing configuration files safely

Before committing a running configuration, remove or replace:
- Enable secrets and passwords.
- Local user secrets.
- Any private keys, tokens or other credentials.

Keep the sanitized configuration aligned with the actual Packet Tracer file. Do not publish credentials in this repository.
