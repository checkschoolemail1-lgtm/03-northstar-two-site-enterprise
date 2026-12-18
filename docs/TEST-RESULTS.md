# Test Results

The author reported completing the Northstar two-site capstone in Cisco Packet Tracer in approximately **38 minutes on December 18, 2026**.

The author reported finishing the configuration and tests. Screenshots have not yet been uploaded, so this file separates the reported completion from the evidence still to be attached.

## Test matrix

| Test | Expected behavior | Reported status | Evidence to add |
|---|---|---|---|
| DHCP – Administration | Receives address, mask, gateway, and DNS from central DHCP | Completed by author | `../screenshots/04-dhcp-leases.png` |
| DHCP – Staff | Receives address, mask, gateway, and DNS from central DHCP | Completed by author | `../screenshots/04-dhcp-leases.png` |
| DHCP – Branch Staff | Receives lease through DHCP relay | Completed by author | `../screenshots/04-dhcp-leases.png` |
| OSPF adjacency | R1 and R2 become neighbors | Completed by author | `../screenshots/03-ospf-routing.png` |
| Branch to HQ server | Branch client reaches `10.10.30.10` | Completed by author | `../screenshots/07-dns-http.png` |
| Staff to Administration | Staff cannot initiate access to Administration | Completed by author | `../screenshots/06-acl-tests.png` |
| Branch Staff to Administration | Branch Staff cannot initiate access to Administration | Completed by author | `../screenshots/06-acl-tests.png` |
| NAT/PAT | Internal clients reach the external test PC | Completed by author | `../screenshots/05-nat-pat.png` |
| DNS | `intranet.northstar.lab` resolves to `10.10.30.10` | Completed by author | `../screenshots/07-dns-http.png` |
| HTTP | Internal page opens from HQ and branch | Completed by author | `../screenshots/07-dns-http.png` |
| Layer 2 access protection | Port Security, PortFast, and BPDU Guard are configured on endpoint-facing ports | Completed by author | `../screenshots/08-layer2-security.png` |

> “Completed by author” records the user's report. It is not an independently reproduced test. Add the corresponding Packet Tracer screenshots to provide visible evidence.

## Suggested screenshot filenames

1. `01-topology.png` — complete two-site topology.
2. `02-vlans-and-trunking.png` — VLAN assignments and trunk status.
3. `03-ospf-routing.png` — OSPF neighbor state and routing table.
4. `04-dhcp-leases.png` — DHCP server pools/bindings and client lease details.
5. `05-nat-pat.png` — NAT translations and external connectivity test.
6. `06-acl-tests.png` — ACL configuration plus blocked and allowed traffic tests.
7. `07-dns-http.png` — DNS resolution and internal HTTP page, preferably viewed from the branch.
8. `08-layer2-security.png` — Port Security status and PortFast/BPDU Guard configuration.

## Evidence quality

- Capture the actual Packet Tracer output.
- Include both allowed and denied ACL tests.
- Keep device names and command output readable.
- Do not fabricate test output or screenshots.
- Do not expose credentials or private information.
