# Addressing Plan

This document records the addressing plan for the Northstar two-site Packet Tracer capstone. Record observed DHCP leases in the client table after checking the saved project.

## Internal VLANs

| VLAN | Name | Subnet | Default gateway |
|---:|---|---|---|
| 10 | Administration | `10.10.10.0/24` | `10.10.10.1` |
| 20 | Staff | `10.10.20.0/24` | `10.10.20.1` |
| 30 | Servers | `10.10.30.0/24` | `10.10.30.1` |
| 40 | Branch Staff | `10.10.40.0/24` | `10.10.40.1` |

## Central server

| Parameter | Value |
|---|---|
| IPv4 address | `10.10.30.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.10.30.1` |
| DNS server | `10.10.30.10` |
| Services | DHCP, DNS, HTTP |

## Routed links

| Link | Network | Endpoint A | Endpoint B |
|---|---|---|---|
| HQ–Branch WAN | `10.255.0.0/30` | R1: `10.255.0.1` | R2: `10.255.0.2` |
| HQ–ISP | `203.0.113.0/30` | R1: `203.0.113.2` | R3: `203.0.113.1` |

OSPF Area 0 runs between R1 and R2 across the HQ–Branch WAN link.

## ISP external test LAN

| Device | Address | Default gateway |
|---|---|---|
| R3 external LAN interface | `198.51.100.1/24` | — |
| External test PC | `198.51.100.10/24` | `198.51.100.1` |

The `203.0.113.0/24` and `198.51.100.0/24` ranges are reserved documentation ranges used for lab examples.

## Client DHCP leases

Fill in the actual assigned addresses from Packet Tracer. Do not assume the first available address was assigned.

| Client | VLAN | Assigned IPv4 address | Gateway | DNS |
|---|---:|---|---|---|
| Administration PC | 10 | _Record observed lease_ | `10.10.10.1` | `10.10.30.10` |
| Staff PC | 20 | _Record observed lease_ | `10.10.20.1` | `10.10.30.10` |
| Branch Staff PC | 40 | _Record observed lease_ | `10.10.40.1` | `10.10.30.10` |

## DNS record

| Name | Record type | Value |
|---|---|---|
| `intranet.northstar.lab` | A | `10.10.30.10` |

