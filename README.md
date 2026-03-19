# Inter-Networking-Routing-Lab
# Inter-Network Routing Lab — Cisco Packet Tracer

## Overview
Designed and configured two separate networks connected 
via a Cisco 1941 Router using Cisco Packet Tracer.

## Network Topology
- Type: Star topology per network, connected via Router
- Router: Cisco 1941 (Router0)
- 2 Switches: 2960-24TT (Switch0 and Switch1)
- 2 Servers, 4 PCs, 3 Laptops

## IP Addressing

### Network 1 — 192.168.1.x
| Device    | IP Address   |
|-----------|-------------|
| Server0   | 192.168.1.1 |
| PC0       | 192.168.1.2 |
| PC1       | 192.168.1.3 |
| Laptop0   | 192.168.1.4 |
| Laptop1   | 192.168.1.5 |

### Network 2 — 192.168.2.x
| Device    | IP Address   |
|-----------|-------------|
| Server1   | 192.168.2.x |
| PC2       | 192.168.2.2 |
| PC3       | 192.168.2.3 |
| Laptop2   | 192.168.2.4 |

## What I Configured
- Assigned static IP addresses to all end devices
- Configured router interfaces to connect both networks
- Tested connectivity between Network 1 and Network 2
- Used Simulation Mode to trace packet flow between devices

## What I Learned
- How routers connect different networks
- How to configure router interfaces in Cisco IOS
- Difference between a switch and a router
- How packets travel across networks (inter-network routing)

## Screenshot
![Network Topology](screenshot.png)
