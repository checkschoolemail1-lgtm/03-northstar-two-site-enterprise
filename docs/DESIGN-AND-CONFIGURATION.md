# Design and Configuration Notes

## Site roles

- **Headquarters:** R1, SW1, Administration (VLAN 10), Staff (VLAN 20), and the central server (VLAN 30).
- **Branch:** R2, SW2, and Branch Staff (VLAN 40).
- **ISP / external test network:** R3, SW3, and the external test PC.

## Layer 2 switching

- SW1 provides access switching at headquarters.
- SW2 provides access switching at the branch.
- SW3 connects the ISP-side external test LAN.
- Access ports are assigned to their intended VLANs.
- Trunking carries the required VLAN traffic between the HQ router and HQ switch.
- Port Security is configured on endpoint-facing access ports.
- PortFast and BPDU Guard are configured on endpoint-facing access ports.

PortFast and BPDU Guard belong on edge/endpoint ports, not ordinary switch-to-switch uplinks.

## Layer 3 and routing

- R1 provides headquarters router-on-a-stick connectivity for VLANs 10, 20, and 30.
- R2 provides the branch gateway for VLAN 40.
- R1 and R2 exchange routes using OSPF Area 0 over `10.255.0.0/30`.
- R1 uses a default route toward R3 over the ISP-facing link.
- R1 advertises the default route into OSPF so the branch can reach external networks.

## Centralized DHCP

The server at `10.10.30.10` provides DHCP service for the Administration, Staff, and Branch Staff subnets.

DHCP clients initially send local broadcasts. Configure DHCP relay on routed client interfaces that must forward those requests to the central server on another subnet. The server itself should retain its static address.

Verify the exact DHCP pool names, ranges, options, and observed client leases against the saved Packet Tracer project.

## NAT/PAT

R1 performs NAT overload for internal networks accessing the external test network through the ISP-facing interface.

Use the external PC to verify actual end-to-end connectivity, and inspect NAT translations on R1.

## Access control

Extended ACLs enforce the policy that Staff and Branch Staff cannot initiate communication with the Administration network. The project also requires ordinary access to the server and external test network to remain available.

ACLs are stateless. Rule order, interface placement, direction, and return traffic matter. The exact ACL syntax and interface assignment should be taken from the working Packet Tracer configuration rather than reconstructed from this summary.

## DNS and HTTP

The server provides DNS and HTTP services.

- DNS record: `intranet.northstar.lab` → `10.10.30.10`.
- Verify that the name resolves from both HQ and the branch.
- Verify that the internal HTTP page opens from both locations.

## Useful verification commands

Use the commands supported by the Packet Tracer device model and simulated IOS version:

```text
show ip interface brief
show ip route
show ip ospf neighbor
show ip protocols
show ip nat translations
show access-lists
show vlan brief
show interfaces trunk
show port-security
show running-config
```

Do not add passwords, private keys, shared secrets, or other credentials to this repository.
