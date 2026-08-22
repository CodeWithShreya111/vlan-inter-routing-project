# VLAN Configuration with Inter-VLAN Routing

## Project Overview
Configured VLANs and Inter-VLAN Routing using Cisco Packet Tracer
to simulate a real-world office network divided into departments.

## Network Topology
- 1 Router (Cisco 1941)
- 1 Switch (Cisco 2960-24TT)
- 3 PCs (3 Departments)

## VLAN Design
| VLAN | Name    | Network        | Gateway      |
|------|---------|----------------|--------------|
| 10   | HR      | 192.168.10.0   | 192.168.10.1 |
| 20   | IT      | 192.168.20.0   | 192.168.20.1 |
| 30   | Finance | 192.168.30.0   | 192.168.30.1 |

## Configurations Done
- VLAN creation on Switch
- Access ports assigned to each VLAN
- Trunk port configured (Fa0/24)
- Sub-interfaces on Router for Inter-VLAN Routing
- Router-on-a-Stick configuration

## Results
- PC0 (HR) ping to Router - SUCCESS ✅
- PC0 (HR) ping to PC1 (IT) - SUCCESS ✅
- PC0 (HR) ping to PC2 (Finance) - SUCCESS ✅

## Tools Used
- Cisco Packet Tracer
