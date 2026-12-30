
# Campus Network Design & FortiGate Security Implementation

## 1. Project Overview

This project is a Campus Network designed and implemented in a lab environment using GNS3, Cisco devices, and FortiGate Firewall.

It demonstrates a hierarchical network architecture with **Core, Distribution, and Access layers**, VLAN-based segmentation, Layer 3 routing, gateway redundancy, spanning-tree protection, and firewall security policies.

The project includes:

- One Core switch/router.
- Two Distribution switches (DS1 and DS2).
- Four Access switches (AS1–AS4).
- Six VPCS end devices.
- One Windows 10 Virtual Machine.
- One Red Hat Enterprise Linux Virtual Machine.
- One FortiGate Firewall.

The main objective is to build a scalable and redundant campus network while implementing security policies to control access to specific external destinations.

## 2. Network Topology

<img src="Campus Network - FortiGate.png"
     alt="Campus Network Topology"
     width="100%"/>

The network follows a three-tier hierarchical architecture:

| Layer | Devices | Main Responsibility |
|---|---|---|
| Core | Core Switch/Router | Centralized connectivity and routing toward the firewall |
| Distribution | DS1, DS2 | VLAN gateways, Inter-VLAN Routing, HSRP, and STP |
| Access | AS1–AS4 | End-device connectivity and VLAN assignment |
| Security | FortiGate | Firewall policies, traffic filtering, and Internet access |

The Access switches are connected to both Distribution switches to provide redundant network paths.

## 3. VLAN Segmentation and End Devices

The campus network uses two VLANs to separate endpoint traffic.

| VLAN | Network | Connected Devices |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | PC1, PC3, PC5, Windows 10 VM |
| VLAN 20 | 192.168.20.0/24 | PC2, PC4, PC6, Red Hat Linux VM |

### End Devices

- **VLAN 10:** PC1, PC3, PC5, and Windows 10 VM.
- **VLAN 20:** PC2, PC4, PC6, and Red Hat Enterprise Linux VM.

The Windows 10 and Red Hat Linux virtual machines replace the original PC7 and PC8 respectively.

PC-facing interfaces are configured as Access Ports, while switch-to-switch connections use 802.1Q Trunking.

## 4. IP Addressing Plan

| Link / Interface | IP Address |
|---|---|
| Core ↔ DS1 | 192.168.1.0/24 |
| Core ↔ DS1 (Core) | 192.168.1.2 |
| Core ↔ DS1 (DS1) | 192.168.1.1 |
| Core ↔ DS2 | 192.168.2.0/24 |
| Core ↔ DS2 (Core) | 192.168.2.2 |
| Core ↔ DS2 (DS2) | 192.168.2.1 |
| Core ↔ FortiGate | 50.0.0.0/24 |
| Core (Ethernet2/0) | 50.0.0.1 |
| FortiGate | 50.0.0.2 |
| VLAN 10 SVI (DS1) | 192.168.10.100 |
| VLAN 10 HSRP Gateway | 192.168.10.150 |
| VLAN 20 SVI (DS1) | 192.168.20.100 |
| VLAN 20 HSRP Gateway | 192.168.20.150 |
| Access Switch Management | 192.168.10.110 (example) |

### Default Gateways

- VLAN 10: 192.168.10.150
- VLAN 20: 192.168.20.150

These addresses are the HSRP virtual gateways configured for the respective VLANs.

## 5. Technologies and Features

### 5.1 VLANs and Trunking

- Created VLAN 10 and VLAN 20.
- Separated endpoint traffic into different broadcast domains.
- Configured Access Ports for end devices.
- Configured 802.1Q Trunk Ports between switches.

### 5.2 Inter-VLAN Routing and HSRP

- Configured Layer 3 Switch Virtual Interfaces (SVIs).
- Implemented HSRP to provide gateway redundancy.
- Configured virtual IP addresses for both VLANs.
- Used HSRP priority and preemption to control the active gateway.

### 5.3 Spanning Tree Protocol

- Enabled Rapid-PVST.
- Configured VLAN-specific spanning-tree priorities.
- Adjusted spanning-tree path costs.
- Provided loop prevention and redundant Layer 2 paths.

### 5.4 EtherChannel

- Configured EtherChannel between Distribution switches.
- Used LACP (Link Aggregation Control Protocol).
- Combined multiple physical links into a logical Port-Channel.

### 5.5 Dynamic Routing

- Configured RIPv2 between the Core and Distribution layers.
- Enabled routing updates between connected networks.
- Configured a default route on the Core pointing toward FortiGate.

### 5.6 DHCP

Configured a DHCP pool on the Distribution layer.

Example configuration:

```cisco
ip dhcp excluded-address 192.168.10.0 192.168.10.20

ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.150
 domain-name NAWAR.com
 dns-server 8.8.8.8
```

This configuration provides dynamic IP addressing for VLAN 10 clients.

### 5.7 Virtual Machines Integration

Integrated two virtual machines into the campus network:

**Windows 10 Virtual Machine**
- Replaced PC7.
- Connected through VMnet4.
- Assigned to VLAN 10.

**Red Hat Enterprise Linux Virtual Machine**
- Replaced PC8.
- Connected through VMnet11.
- Assigned to VLAN 20.

These virtual machines extend the lab environment beyond VPCS and allow testing with real operating systems.

### 5.8 FortiGate Firewall and Security Policies

Integrated FortiGate Firewall with the Core layer through the 50.0.0.0/24 transit network.

The Core uses FortiGate as its next-hop gateway for external traffic.

Configured FortiGate firewall policies to control outbound traffic and restrict specific devices from accessing the external destination 8.8.8.8.

**Security Requirements:**

| Source Device | Destination | Action |
|---|---|---|
| Windows 10 VM | 8.8.8.8 | DENY |
| Red Hat Linux VM | 8.8.8.8 | DENY |
| Other authorized clients | Internet | ALLOW (subject to firewall policies) |

The blocking policies are intended to prevent the selected virtual machines from reaching 8.8.8.8 while allowing other authorized traffic according to the configured firewall rules.

## 6. Configuration Highlights

### 6.1 Access Switch Configuration

Example access-port configuration:

```cisco
spanning-tree mode rapid-pvst
spanning-tree extend system-id

interface Ethernet0/0
 switchport mode access
 switchport access vlan 10

interface Ethernet0/1
 switchport mode access
 switchport access vlan 20
```

The same VLAN assignment approach is applied across AS1, AS2, AS3, and AS4 according to the topology.

### 6.2 Distribution Switch Configuration

Example configuration:

```cisco
spanning-tree mode rapid-pvst
spanning-tree extend system-id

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

Additional configurations include:

- 802.1Q Trunking.
- EtherChannel with LACP.
- DHCP for VLAN 10.
- HSRP for gateway redundancy.
- Rapid-PVST tuning.

### 6.3 Core Switch Configuration

Core-to-Distribution connectivity:

```cisco
interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.0

interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.0
```

Core-to-FortiGate connectivity:

```cisco
interface Ethernet2/0
 ip address 50.0.0.1 255.255.255.0
```

RIPv2 Configuration:

```cisco
router rip
 version 2
 network 192.168.1.0
 network 192.168.2.0
 default-information originate
 no auto-summary
```

Default Route:

```cisco
ip route 0.0.0.0 0.0.0.0 50.0.0.2
```

The Core forwards external traffic toward the FortiGate firewall.

## 7. Verification and Testing

The following commands can be used to verify the network configuration.

### 7.1 Switching Verification

```cisco
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree vlan 10
show spanning-tree vlan 20
```

### 7.2 HSRP and Routing Verification

```cisco
show standby brief
show ip route
show ip protocols
```

### 7.3 DHCP Verification

```cisco
show ip dhcp binding
show ip dhcp pool
```

### 7.4 Connectivity Testing

Perform the following tests:

- Verify that all devices receive IP addresses from their assigned VLANs.
- Ping the HSRP virtual gateway.
- Test communication between VLANs.
- Verify connectivity between the Core and Distribution switches.
- Test Internet connectivity from authorized clients.
- Verify that Windows 10 and Red Hat Linux cannot access 8.8.8.8.

### 7.5 FortiGate Security Verification

- Verify firewall policies and their order.
- Verify source and destination address objects.
- Verify that the blocking policies match the intended VM IP addresses.
- Check firewall traffic logs.
- Confirm that traffic to 8.8.8.8 is denied for the selected VMs.
- Confirm that other authorized clients can access the Internet.

## 8. Important Configuration Considerations

The following points should be considered when reviewing the complete lab configuration:

1. **DHCP for VLAN 20:**
   The supplied Distribution configuration includes a DHCP pool for VLAN 10 only. A separate DHCP pool is required if VLAN 20 devices should receive addresses dynamically.

2. **DHCP Redundancy:**
   Define a clear DHCP ownership and redundancy plan if both Distribution switches are expected to provide DHCP services.

3. **HSRP on DS2:**
   Configure unique real SVI addresses on DS1 and DS2 while keeping the same HSRP virtual IP per VLAN. Verify priorities and preemption settings.

4. **Core NAT Configuration:**
   The supplied Core configuration includes NAT overload on Serial1/0, although the shown topology uses Ethernet2/0 to connect to FortiGate. If FortiGate performs outbound NAT, review whether Core NAT is necessary.

5. **FortiGate Return Routing:**
   Ensure FortiGate has routes to 192.168.10.0/24 and 192.168.20.0/24 through the Core at 50.0.0.1.

6. **Firewall Policy Matching:**
   Ensure the Windows 10 and Red Hat Linux source IP addresses are correctly identified in the FortiGate address objects. Place the specific DENY policies before any broader ALLOW policy that could otherwise match the traffic.

7. **Trunk and EtherChannel Consistency:**
   Ensure that both ends of every trunk and EtherChannel use compatible configurations and allow the required VLANs.

8. **Access Switch Management:**
   Consider using a dedicated management VLAN and restricting administrative access.

## 9. Project Learning Outcomes

Through this project, I gained practical experience in:

- Designing a hierarchical campus network.
- Implementing VLAN segmentation and trunking.
- Configuring Inter-VLAN Routing.
- Implementing HSRP for high availability.
- Configuring Rapid-PVST and EtherChannel.
- Implementing dynamic routing using RIPv2.
- Configuring DHCP services.
- Integrating Windows 10 and Red Hat Linux virtual machines.
- Implementing FortiGate firewall policies.
- Controlling and filtering network traffic.
- Troubleshooting connectivity across different network layers.

## 10. Tools and Technologies

| Category | Technologies |
|---|---|
| Network Simulation | GNS3 |
| Switching | Cisco IOS |
| Network Segmentation | VLANs, 802.1Q |
| Redundancy | HSRP, Rapid-PVST |
| Link Aggregation | EtherChannel, LACP |
| Routing | RIPv2, Static Routing |
| IP Services | DHCP, DNS |
| Firewall | FortiGate |
| Operating Systems | Windows 10, Red Hat Enterprise Linux |
| Network Security | Firewall Policies, Traffic Filtering |

## 11. Repository Structure

```text
Campus-Network-Project/
│
├── README.md
│
├── Topology/
│   └── Campus Network - FortiGate.png
│
├── Configurations/
│   ├── Access-Switches/
│   ├── Distribution-Switches/
│   ├── Core/
│   └── FortiGate/
│
└── Documentation/
    └── Network-Design.md
```

## 12. Conclusion

This project demonstrates the implementation of a hierarchical campus network combining switching, routing, high availability, virtualization, and firewall security.

It provided valuable hands-on experience in designing, configuring, and troubleshooting enterprise network infrastructure using Cisco technologies and FortiGate Firewall.

---

## Author

**Ahmed Nawar**

Networking | NOC | Network Automation

- **GitHub:** [AhmedNawar2003](https://github.com/AhmedNawar2003)
- **LinkedIn:** [Ahmed Nawar](https://www.linkedin.com/in/ahmed-nawar-246513243)

---

*This documentation describes the project topology and the configuration details provided. Features and connectivity should be validated in the lab before being considered fully operational.*
