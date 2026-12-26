# Campus Network Design & FortiGate Internet Access

## 1. Project Overview

This project is a small campus network designed in a lab environment. It demonstrates a hierarchical network architecture with **Core, Distribution, and Access layers**, VLAN-based segmentation, Layer 3 routing, gateway redundancy, spanning-tree protection, and Internet access through a FortiGate firewall.

The topology contains:
- One Core switch/router.
- Two Distribution switches (DS1 and DS2).
- Four Access switches (AS1–AS4).
- Eight PCs distributed across two VLANs.
- A FortiGate firewall connected to the Core over the `50.0.0.0/24` transit network.

## 2. Network Topology

<img src="Campus Network - FortiGate.png"
     alt="Campus Network - FortiGate.png"
     width="100%"/>

The design follows a three-tier campus model:

| Layer | Devices | Main responsibility |
|---|---|---|
| Core | Core switch/router | Interconnects the distribution layer and forwards traffic toward the firewall |
| Distribution | DS1, DS2 | VLAN gateways, inter-VLAN routing, HSRP, and spanning-tree control |
| Access | AS1–AS4 | Connects end devices and assigns them to the required VLAN |

The Access switches are dual-homed to the Distribution layer to provide redundant paths.

## 3. VLAN Segmentation and End Devices

Two user VLANs are used in the topology:

| VLAN | Subnet | Connected PCs |
|---|---|---|
| VLAN 10 | `192.168.10.0/24` | PC1, PC3, PC5, PC7 |
| VLAN 20 | `192.168.20.0/24` | PC2, PC4, PC6, PC8 |

PC-facing ports are configured as access ports in the appropriate VLAN. Uplinks between Access and Distribution switches, and the inter-switch links used for the distribution interconnection, are intended to carry the required VLANs using 802.1Q trunks.

## 4. IP Addressing Plan

| Link / Interface | Addressing |
|---|---|
| Core ↔ DS1 | `192.168.1.0/24` — Core: `192.168.1.2`, DS1: `192.168.1.1` |
| Core ↔ DS2 | `192.168.2.0/24` — Core: `192.168.2.2`, DS2: `192.168.2.1` (as shown in the topology) |
| Core ↔ FortiGate | `50.0.0.0/24` — Core: `50.0.0.1`, FortiGate: `50.0.0.2` |
| VLAN 10 SVI | DS1: `192.168.10.100`; HSRP virtual gateway: `192.168.10.150` |
| VLAN 20 SVI | DS1: `192.168.20.100`; HSRP virtual gateway: `192.168.20.150` |
| Access switch management | Example shown: AS1 `192.168.10.110/24` |

The gateway configured on clients should be the relevant HSRP virtual IP:
- VLAN 10: `192.168.10.150`
- VLAN 20: `192.168.20.150`

## 5. Technologies and Features

### VLANs and Trunking
- VLAN 10 and VLAN 20 separate the endpoint groups.
- Access ports place PCs into their assigned VLAN.
- 802.1Q trunk links carry VLAN traffic between switches.

### Inter-VLAN Routing and HSRP
- Distribution Layer 3 switch virtual interfaces provide the VLAN gateways.
- HSRP provides a virtual default gateway for each VLAN.
- DS1 is configured with HSRP priority `105` for group 10 and `preempt`; group 20 is also configured with a virtual gateway.
- The second Distribution switch is intended to provide gateway redundancy.

### Spanning Tree
- Rapid-PVST is enabled.
- VLAN-specific spanning-tree priorities and costs are configured to influence the preferred Layer 2 paths and help prevent loops.

### Routing
- RIPv2 is configured between the Core and Distribution layer.
- The Core has a default route pointing to `50.0.0.2`, the FortiGate transit address.

### DHCP
- A DHCP pool named `VLAN10` is shown on the Distribution configuration.
- It provides addresses from `192.168.10.0/24`, with default gateway `192.168.10.150` and DNS server `8.8.8.8`.

### FortiGate Firewall and Internet Access
- The FortiGate is connected to the Core through the `50.0.0.0/24` transit network.
- The Core's default route points to the FortiGate (`50.0.0.2`).
- FortiGate is configured to permit the campus clients' outbound Internet traffic, including connectivity testing to `8.8.8.8`.

## 6. Configuration Highlights

### Access Switch — example access-port configuration

```cisco
spanning-tree mode rapid-pvst

interface Ethernet0/0
 switchport mode access
 switchport access vlan 10

interface Ethernet0/1
 switchport mode access
 switchport access vlan 20
```

Repeat the endpoint VLAN assignment on the other Access switches according to the topology. Configure switch-to-switch uplinks as trunks and allow the VLANs required by the design.

### Distribution Switch — example

```cisco
vlan 10
vlan 20

spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 24576
spanning-tree vlan 20 priority 28672

interface Vlan10
 ip address 192.168.10.100 255.255.255.0
 standby 10 ip 192.168.10.150
 standby 10 priority 105
 standby 10 preempt

interface Vlan20
 ip address 192.168.20.100 255.255.255.0
 standby 20 ip 192.168.20.150
 standby 20 preempt

router rip
 version 2
 no auto-summary
```

The supplied configuration also includes a DHCP pool for VLAN 10 and an EtherChannel using LACP (`channel-group 1 mode active`) on the two member interfaces.

### Core — key routing and transit configuration

```cisco
interface Ethernet2/0
 ip address 50.0.0.1 255.255.255.0

router rip
 version 2
 network 192.168.1.0
 network 192.168.2.0
 no auto-summary

ip route 0.0.0.0 0.0.0.0 50.0.0.2
```

The supplied Core configuration also contains a NAT ACL for the two campus subnets. Review the NAT note below before using that portion in the final working design.

## 7. Verification Checklist

Use these checks to validate the lab:

**Switching**
```cisco
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree vlan 10
show spanning-tree vlan 20
```

**Gateway redundancy and routing**
```cisco
show standby brief
show ip route
show ip protocols
```

**DHCP and client connectivity**
```cisco
show ip dhcp binding
show ip dhcp pool
```
- Confirm each PC receives an address from its own VLAN subnet.
- Ping the VLAN's HSRP virtual gateway.
- Test communication between VLANs.
- Test `8.8.8.8` from a client.

**FortiGate**
- Verify the WAN interface has a valid upstream address and default route.
- Verify the route back to the campus subnets.
- Verify the firewall policy permits the required outbound traffic and has NAT enabled where appropriate.
- Check the FortiGate traffic logs while testing from a PC.

## 8. Important Configuration Checks

The configurations shared with this project contain a few items that should be validated before treating the lab as fully complete:

1. **DHCP scope for VLAN 20:** Only a VLAN 10 DHCP pool is present in the supplied Distribution configuration. Add a separate pool for `192.168.20.0/24` if VLAN 20 clients are also expected to receive addresses dynamically.
2. **DHCP ownership and redundancy:** The pool is shown on a Distribution switch. If both Distribution switches are intended to provide DHCP, define a deliberate DHCP redundancy/ownership plan and avoid overlapping address pools.
3. **HSRP on DS2:** The DS2 configuration was described as similar, but its exact SVI addresses, HSRP priorities, and preemption settings were not supplied. Ensure DS1 and DS2 use different real SVI addresses and the same virtual IP per HSRP group. Set priorities intentionally to select the preferred active switch.
4. **Core NAT configuration:** The Core configuration applies NAT overload to `Serial1/0`, but that interface has no IP address and is shut neither explicitly nor shown connected in the topology. The shown path to the FortiGate is `Ethernet2/0` (`50.0.0.1/24`). If FortiGate is performing outbound NAT, the Core NAT overload configuration may not be needed. If NAT is intended on the Core, the outside interface and upstream design must be corrected and clearly defined.
5. **Routing return path:** Confirm the FortiGate has routes back to `192.168.10.0/24` and `192.168.20.0/24` through the Core (`50.0.0.1`), unless the routing design provides those routes another way.
6. **Trunk and EtherChannel consistency:** Ensure both ends of every trunk and EtherChannel have matching settings, VLAN allowances, and compatible member interfaces. The topology labels should match the actual GNS3 interface connections.
7. **Access-switch management:** The example management SVI is in VLAN 10. For a production-style design, consider a dedicated management VLAN and restrict management access.

## 9. Project Learning Outcomes

- Built a hierarchical campus topology with Core, Distribution, and Access layers.
- Segmented users with VLANs and 802.1Q trunks.
- Practiced Layer 3 gateway configuration and HSRP concepts.
- Implemented Rapid-PVST tuning and EtherChannel with LACP.
- Configured dynamic routing with RIPv2.
- Integrated a FortiGate firewall as the campus Internet gateway.
- Practiced end-to-end troubleshooting across switching, routing, DHCP, and firewall policy.

---

**Note:** This document is based on the topology and configuration excerpts provided. It describes the intended design and calls out configuration gaps that need validation; it does not claim that every feature has been fully verified in a live end-to-end test.

---

## 👨‍💻 Author

**Ahmed Nawar**

Networking | NOC | Network Automation

- **GitHub:** [AhmedNawar2003](https://github.com/AhmedNawar2003)
- **LinkedIn:** [Ahmed Nawar](https://www.linkedin.com/in/ahmed-nawar-246513243)
