# University Campus Network Design

An enterprise-style university campus network designed and implemented using **Cisco Packet Tracer**. The project focuses on network segmentation, inter-VLAN routing, redundancy concepts, network security, and fault diagnosis.

## Project Overview

The network simulates a university environment consisting of multiple departments, including Faculty, Research Labs, Student Classrooms, and a Server Farm.

The design uses a hierarchical network topology with multilayer switches and access switches to provide connectivity, segmentation, and efficient traffic management.

## Network Topology

The network consists of:
- 1 Cisco ISR4321 Router
- 2 Cisco Catalyst 3650 Multilayer Switches
- 3 Cisco Catalyst 2960 Access Switches
- End devices and servers distributed across four VLANs.

## Technologies & Implementations

- **VLANs:** Network segmentation across Faculty, Research Labs, Students, and Servers.
- **Inter-VLAN Routing:** Switch Virtual Interfaces (SVIs) on multilayer switches.
- **EtherChannel:** Link aggregation using LACP for increased bandwidth and link redundancy.
- **Spanning Tree:** PVST+ configuration to prevent Layer 2 switching loops.
- **Port Security:** Sticky MAC address learning and violation handling.
- **DHCP:** Centralized IP address allocation with DHCP relay using `ip helper-address`.
- **Static Routing:** Connectivity between the router and campus VLANs.
- **Network Security:** SSH management access, password configuration, and unused port shutdown.

## Troubleshooting & Fault Simulation

Several network failures were deliberately introduced to investigate their impact and practice troubleshooting:

1. **Broadcast Storm:** Simulated a Layer 2 loop by disabling Spanning Tree and disrupting EtherChannel.
2. **SVI Misconfiguration:** Identified and restored an administratively disabled VLAN interface.
3. **EtherChannel Protocol Mismatch:** Demonstrated a failure caused by incompatible LACP and PAgP configurations.
4. **DHCP Failure:** Diagnosed APIPA addressing caused by a missing DHCP relay configuration.
5. **Suboptimal Switching:** Explored the impact of Spanning Tree root bridge changes and convergence behavior.

Each scenario involved identifying the root cause, applying corrective configurations, and validating network recovery.


## Project Files

| File | Description |
|---|---|
| `PartA.pkt` | Campus network design and configuration |
| `PartB.pkt` | Network troubleshooting and fault simulations |
| `Network-Design-Report.pdf` | Full technical documentation, configurations, diagrams, and testing evidence |

## How to Open

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Download the `.pkt` files from this repository.
3. Open them using Cisco Packet Tracer.
4. Explore the network topology, device configurations, and troubleshooting scenarios.


## Tools

- Cisco Packet Tracer
- Cisco IOS CLI
