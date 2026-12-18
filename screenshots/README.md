# Screenshots

Add Packet Tracer screenshots captured from the completed Northstar project to this directory.

## Recommended evidence

| Filename | What to capture |
|---|---|
| `01-topology.png` | Full topology with HQ, branch, ISP, device names, and links visible |
| `02-vlans-and-trunking.png` | VLAN table and trunk status |
| `03-ospf-routing.png` | OSPF neighbor state and routing table |
| `04-dhcp-leases.png` | DHCP pool/binding information and client IP configuration |
| `05-nat-pat.png` | NAT translations and successful external connectivity |
| `06-acl-tests.png` | ACL configuration, blocked access to Administration, and permitted access to the server |
| `07-dns-http.png` | DNS resolution and the intranet HTTP page from HQ/branch |
| `08-layer2-security.png` | Port Security status and PortFast/BPDU Guard configuration |

## Capture guidance

- Show readable command output and the relevant device name.
- For ACL testing, include both denied traffic and permitted traffic. A blocked ping alone does not prove the rest of the network remains available.
- For DHCP, show the assigned address, subnet mask, default gateway, and DNS server.
- For routing, show the OSPF neighbor relationship and relevant learned routes.
- Do not include passwords, private keys, or other credentials.

No screenshots are included in this repository yet. Add only genuine captures from the Packet Tracer project.
