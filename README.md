# Northstar Two-Site Enterprise Network

A Cisco Packet Tracer capstone connecting a headquarters network, a remote branch, and an ISP test network.

**Project date:** December 18, 2026  
**Build time:** 38 minutes  
**Platform:** Cisco Packet Tracer  
**Status:** Configuration and testing reported complete by the author. Screenshots and the saved `.pkt` file are to be added by the author.

## Project overview

Northstar operates a headquarters site and a remote branch. The network provides segmented user and server networks, dynamic routing between sites, centralized IP addressing, external connectivity, and access restrictions between departments.

The project contains **11 devices**:

- 3 Cisco 2911 routers
- 3 Cisco 2960 switches
- 4 PCs
- 1 server

## Logical topology

```mermaid
flowchart TB
    R3["R3 — ISP Router"]
    EXT_SW["SW3 — ISP LAN Switch"]
    EXT_PC["External Test PC"]

    R1["R1 — HQ Router"]
    R2["R2 — Branch Router"]

    HQ_SW["SW1 — HQ Switch"]
    BR_SW["SW2 — Branch Switch"]

    ADMIN["Administration PC<br/>VLAN 10"]
    STAFF["Staff PC<br/>VLAN 20"]
    SERVER["Server<br/>VLAN 30<br/>DHCP / DNS / HTTP"]
    BRANCH_PC["Branch Staff PC<br/>VLAN 40"]

    R3 ---|"203.0.113.0/30"| R1
    R3 --- EXT_SW
    EXT_SW --- EXT_PC

    R1 ---|"10.255.0.0/30<br/>OSPF Area 0"| R2

    R1 ---|"HQ router-on-a-stick"| HQ_SW
    HQ_SW --- ADMIN
    HQ_SW --- STAFF
    HQ_SW --- SERVER

    R2 --- BR_SW
    BR_SW --- BRANCH_PC
```

This is a logical diagram, not an exact port-by-port cabling map. Use the Packet Tracer file and screenshots added by the author for the final physical layout and interface assignments.

## Sites and device roles

| Device | Model | Role |
|---|---|---|
| R1 | Cisco 2911 | HQ router; router-on-a-stick, OSPF, NAT/PAT, DHCP relay where needed |
| R2 | Cisco 2911 | Branch router; branch gateway, OSPF, DHCP relay |
| R3 | Cisco 2911 | ISP router and external test-network gateway |
| SW1 | Cisco 2960 | HQ access switching |
| SW2 | Cisco 2960 | Branch access switching |
| SW3 | Cisco 2960 | ISP-side external LAN |
| Server | Packet Tracer Server | Central DHCP, DNS, and HTTP |
| PCs | Packet Tracer PCs | Administration, Staff, Branch Staff, and external testing |

## VLANs and addressing

| VLAN | Name | Network | Default gateway |
|---:|---|---|---|
| 10 | Administration | `10.10.10.0/24` | `10.10.10.1` |
| 20 | Staff | `10.10.20.0/24` | `10.10.20.1` |
| 30 | Servers | `10.10.30.0/24` | `10.10.30.1` |
| 40 | Branch Staff | `10.10.40.0/24` | `10.10.40.1` |

Headquarters uses router-on-a-stick for VLANs 10, 20, and 30. The branch uses R2 as the gateway for VLAN 40.

### Routed links and external test LAN

| Link / network | Addressing |
|---|---|
| R1–R2 WAN | `10.255.0.0/30` — R1 `10.255.0.1`, R2 `10.255.0.2` |
| R1–R3 ISP link | `203.0.113.0/30` — R3 `203.0.113.1`, R1 `203.0.113.2` |
| ISP external LAN | `198.51.100.0/24` — R3 `198.51.100.1`, external PC `198.51.100.10` |

These are documentation ranges used for lab examples, not real public Internet service addresses.

### Central server

| Setting | Value |
|---|---|
| IPv4 address | `10.10.30.10/24` |
| Default gateway | `10.10.30.1` |
| DNS server | `10.10.30.10` |
| Services | DHCP, DNS, HTTP |

Client lease addresses are assigned by the DHCP pools. The exact leases should be recorded from the running Packet Tracer project rather than guessed.

## Technologies implemented

### Switching
- VLAN segmentation for Administration, Staff, Servers, and Branch Staff.
- Access-port assignment and trunking.
- Port Security on endpoint-facing ports.
- PortFast and BPDU Guard on endpoint-facing access ports.

### Routing
- Router-on-a-stick at headquarters.
- OSPF Area 0 between R1 and R2 across the WAN link.
- A default route from R1 toward the ISP.
- Default-route advertisement into OSPF for branch external reachability.

### Network services
- Centralized DHCP hosted on the server.
- DHCP relay for client networks that are not in the server's local subnet.
- Internal DNS record: `intranet.northstar.lab` → `10.10.30.10`.
- Internal HTTP service hosted on the server.

### External connectivity and access control
- NAT overload (PAT) on R1 for internal clients accessing the external test network.
- Extended ACLs restricting Staff and Branch Staff from initiating communication with the Administration network.
- Required access to the internal server and external test network preserved by the configured policy.

## Validation summary

The author reported completing the capstone and its required connectivity and policy tests in Packet Tracer. The evidence files have not yet been uploaded.

The test matrix and space for actual observations are in [docs/TEST-RESULTS.md](docs/TEST-RESULTS.md). Screenshot guidance is in [screenshots/README.md](screenshots/README.md).

## Repository structure

```text
03-northstar-two-site-enterprise/
├── README.md
├── docs/
│   ├── ADDRESSING-PLAN.md
│   ├── DESIGN-AND-CONFIGURATION.md
│   └── TEST-RESULTS.md
├── packet-tracer/
│   └── README.md
└── screenshots/
    └── README.md
```

## Files still to add

- The actual Packet Tracer `.pkt` project.
- Screenshots captured from the completed Packet Tracer project.

No screenshots or configuration exports have been fabricated or represented as uploaded evidence.

## Scope notes

This is a learning project built in a network simulator, not a production deployment. It uses simulated devices and documentation IP ranges. The project does **not** include EtherChannel or HSRP; those were not part of this two-site capstone.
