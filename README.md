# CCNA 15 Lab – VLSM Subnetting & Static Routing Across a Multi-LAN Topology

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat&logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/Study-CCNA-green?style=flat)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Domain](https://img.shields.io/badge/Domain-Networking%20%7C%20CCNA%20%7C%20VLSM%20%7C%20Subnetting-blueviolet)

---

## Overview

This lab applies Variable Length Subnet Masking (VLSM) to efficiently divide a single `192.168.5.0/24` address space into multiple subnets sized exactly to each LAN's host requirement. Rather than assigning the same size subnet to every network, VLSM allows each subnet to be carved to fit — no wasted addresses, no overlapping ranges. After designing the subnets, router interfaces were configured with the correct gateway addresses, each PC was assigned a static IP and default gateway, static routes were added on both routers for full inter-LAN reachability, and end-to-end connectivity was verified with a ping across the full topology.

---

## Environment

| Tool | Purpose |
|------|---------|
| Cisco Packet Tracer | Network simulation — topology build, CLI configuration, and connectivity testing |
| Cisco Routers (x2) | R1, R2 — inter-LAN routing via static routes |
| Cisco Switches (x4) | SW1, SW2, SW3, SW4 — Layer 2 access switching per LAN |
| PCs (x4) | PC1, PC2, PC3, PC4 — static IP end hosts, one per LAN |
| Cisco IOS CLI | Interface configuration, static route entry, and verification via `show` commands |
| GitHub | Documentation and version control |

---

## Network Topology

![Lab Topology](topology-vlsm-lab.png)
*Four-LAN topology with R1 and R2 connected over a point-to-point WAN link. Each LAN has a defined host requirement that drives the VLSM subnet design.*

---

## VLSM Subnet Design

Subnets were allocated largest to smallest to avoid wasting address space. The `192.168.5.0/24` block was divided as follows:

| Subnet | Network Address | Mask | Prefix | Hosts Needed | Usable Hosts | Used For |
|---|---|---|---|---|---|---|
| 1 | 192.168.5.0 | 255.255.255.128 | /25 | 64 | 126 | LAN2 — R1 G0/1 |
| 2 | 192.168.5.128 | 255.255.255.192 | /26 | 45 | 62 | LAN1 — R1 G0/0 |
| 3 | 192.168.5.192 | 255.255.255.240 | /28 | 14 | 14 | LAN3 — R2 G0/0 |
| 4 | 192.168.5.208 | 255.255.255.240 | /28 | 9 | 14 | LAN4 — R2 G0/1 |
| 5 | 192.168.5.224 | 255.255.255.252 | /30 | 2 | 2 | WAN — R1 G0/0/0 to R2 G0/0/0 |

---

## IP Address Assignment

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 (LAN1) | 192.168.5.190 | 255.255.255.192 | N/A |
| R1 | G0/1 (LAN2) | 192.168.5.126 | 255.255.255.128 | N/A |
| R1 | G0/0/0 (WAN) | 192.168.5.225 | 255.255.255.252 | N/A |
| R2 | G0/0 (LAN3) | 192.168.5.206 | 255.255.255.240 | N/A |
| R2 | G0/1 (LAN4) | 192.168.5.222 | 255.255.255.240 | N/A |
| R2 | G0/0/0 (WAN) | 192.168.5.226 | 255.255.255.252 | N/A |
| PC1 | FastEthernet0 | 192.168.5.129 | 255.255.255.192 | 192.168.5.190 |
| PC2 | FastEthernet0 | 192.168.5.1 | 255.255.255.128 | 192.168.5.126 |
| PC3 | FastEthernet0 | 192.168.5.193 | 255.255.255.240 | 192.168.5.206 |
| PC4 | FastEthernet0 | 192.168.5.209 | 255.255.255.240 | 192.168.5.222 |

---

## Build Walkthrough

---

### ✅ Step 1 — Designed VLSM Subnets Largest to Smallest

Reviewed the four LAN host requirements (64, 45, 14, 9) and the WAN point-to-point link before touching any configuration. Allocated subnets in descending order of size to avoid carving a large block out of space that a smaller subnet would have covered. LAN2 (64 hosts) required a /25, LAN1 (45 hosts) required a /26, LAN3 and LAN4 (14 and 9 hosts) each required a /28, and the WAN link required only a /30.

---

### ✅ Step 2 — Configured R1 LAN and WAN Interfaces

Entered global configuration mode on R1 and assigned IP addresses to G0/1 (LAN2 gateway), G0/0 (LAN1 gateway), and G0/0/0 (WAN). Used `no shutdown` on each interface and verified with `do sh ip int` to confirm the interface came up and the correct address and mask were applied.

![R1 G0/1 Configuration and Verification](r1-g0-1-config-verify.png)
*R1 G0/1 configured with 192.168.5.126/25 and verified up — this is the default gateway for LAN2.*

![R1 G0/0 Configuration and Verification](r1-g0-0-config-verify.png)
*R1 G0/0 configured with 192.168.5.190/26 and verified up — this is the default gateway for LAN1.*

---

### ✅ Step 3 — Configured PC1 and PC2 Static IPs and Gateways

Opened the Config tab on PC1 and PC2, set static IPv4 addresses within their respective subnets, and pointed each host's default gateway to the correct R1 interface address confirmed in Step 2.

![PC2 IP Configuration](pc2-ip-config.png)
*PC2 assigned 192.168.5.1/25 with default gateway 192.168.5.126 — R1's LAN2-facing interface.*

![PC1 IP Configuration](pc1-ip-config.png)
*PC1 assigned 192.168.5.129/26 with default gateway 192.168.5.190 — R1's LAN1-facing interface.*

---

### ✅ Step 4 — Configured R2 LAN and WAN Interfaces

Entered global configuration mode on R2 and assigned IP addresses to G0/0 (LAN3 gateway), G0/1 (LAN4 gateway), and G0/0/0 (WAN). Verified each interface came up connected with the correct subnet confirmed via `do sh ip int`.

![R2 G0/0 Configuration and Verification](r2-g0-0-config-verify.png)
*R2 G0/0 configured with 192.168.5.206/28 and verified up — this is the default gateway for LAN3.*

![R2 G0/1 Configuration and Verification](r2-g0-1-config-verify.png)
*R2 G0/1 configured with 192.168.5.222/28 and verified up — this is the default gateway for LAN4.*

---

### ✅ Step 5 — Configured PC3 and PC4 Static IPs and Gateways

Opened the Config tab on PC3 and PC4, assigned static IPs within their respective /28 subnets, and set each host's default gateway to the correct R2 interface address.

![PC3 IP Configuration](pc3-ip-config.png)
*PC3 assigned 192.168.5.193/28 with default gateway 192.168.5.206 — R2's LAN3-facing interface.*

![PC4 IP Configuration](pc4-ip-config.png)
*PC4 assigned 192.168.5.209/28 with default gateway 192.168.5.222 — R2's LAN4-facing interface.*

---

### ✅ Step 6 — Configured WAN Link Between R1 and R2

Assigned the /30 WAN subnet addresses to R1 G0/0/0 (192.168.5.225) and R2 G0/0/0 (192.168.5.226). Verified both interfaces came up connected, confirming the point-to-point link between the two routers was active.

![R2 WAN Interface Configuration and Verification](r2-wan-config-verify.png)
*R2 G0/0/0 configured with 192.168.5.226/30 and verified up — the WAN-facing interface connecting R2 to R1.*

---

### ✅ Step 7 — Added Static Routes on Both Routers

Added static routes on R1 pointing to R2's remote subnets via the WAN next-hop address, and mirrored the process on R2 pointing back to R1's subnets. Verified both routing tables with `do sh ip route` to confirm all subnets appeared as either directly connected (C/L) or static (S) routes with the correct next-hop.

![R2 Routing Table](r2-routing-table.png)
*R2's full routing table showing directly connected LAN3 and LAN4 subnets and static routes pointing to R1's LAN1 and LAN2 subnets via 192.168.5.225.*

![R1 Routing Table](r1-routing-table.png)
*R1's full routing table showing directly connected LAN1 and LAN2 subnets and static routes pointing to R2's LAN3 and LAN4 subnets via 192.168.5.226.*

---

### ✅ Step 8 — Verified End-to-End Connectivity

Sent a ping from PC1 to PC4 — the furthest possible path across the topology, traversing R1, the WAN link, and R2 before reaching PC4's subnet. First attempt showed partial loss while ARP resolved; second attempt returned 0% loss across all four replies, confirming full end-to-end reachability across all subnets.

![PC1 Ping to PC4 — Connectivity Verified](pc1-ping-pc4.png)
*PC1 successfully pings PC4 at 192.168.5.209 with 0% loss, confirming correct VLSM design, interface configuration, and static routing across the full topology.*

---

## Skills Demonstrated

| Skill | How It Was Applied |
|-------|--------------------|
| VLSM Subnet Design | Divided 192.168.5.0/24 into five subnets of varying sizes, allocated largest to smallest to avoid address waste |
| IP Address Planning | Identified correct network address, subnet mask, usable host range, and broadcast for each subnet before configuring any device |
| Cisco IOS CLI | Configured IP addresses on five router interfaces across two routers using interface configuration mode |
| Static Routing | Added static routes on R1 and R2 to enable full inter-LAN reachability without a dynamic routing protocol |
| Route Verification | Used `show ip route` to confirm all subnets appeared in the routing table with correct next-hop addresses |
| End-Host Configuration | Assigned static IPs and default gateways to four PCs via the Packet Tracer Config GUI |
| Connectivity Testing | Used ping from PC1 to PC4 to verify the full path traversing both routers and the WAN link |

---

## Lessons Learned

**VLSM is about discipline before configuration.** The temptation is to open Packet Tracer and start typing IP addresses, but the entire lab depends on getting the subnet math right first. Allocating subnets largest to smallest is not a preference — it is the only approach that guarantees you do not accidentally overlap ranges or back yourself into a corner where a large subnet needs space that a smaller one already consumed. Doing the design on paper before touching the CLI is what makes VLSM work.

**The /30 WAN subnet is easy to overlook and critical to get right.** With only two usable host addresses, the point-to-point link between R1 and R2 leaves no room for error. Assigning the wrong address or mask to either router's WAN interface breaks the static routes on both sides simultaneously, since neither router can reach the other's next-hop. Verifying the WAN link came up before adding static routes saved debugging time that would otherwise have been spent chasing a routing problem that was actually a physical layer issue.

**Static routes and routing tables tell you the whole story.** Running `show ip route` after adding static routes was the clearest moment of the lab — seeing each subnet appear as either directly connected or reachable via the correct next-hop address made the entire VLSM design visible in a single output. A missing subnet, a wrong next-hop, or a misconfigured mask all show up immediately in the routing table, which is exactly the same place a network engineer looks first when troubleshooting a reachability problem on production gear.

---

## 💼 Real-World Application

VLSM is standard practice in any network that serves multiple sites or departments with different size requirements. Assigning a /24 to every subnet regardless of how many hosts it needs wastes address space that IPv4 cannot spare, and creates unnecessarily large broadcast domains. Every enterprise network, campus deployment, and service provider topology uses some form of variable length subnetting to allocate addresses efficiently. The process of designing subnets, configuring router interfaces with the correct gateway addresses, and verifying reachability via routing tables and pings is exactly what a junior network engineer does when bringing up a new site or adding a new VLAN to an existing network.

---

## References

- [Jeremy's IT Lab — Subnetting (Part 3 - VLSM) | Day 15 | CCNA 200-301](https://www.youtube.com/watch?v=z-JqCedc9EI)
- [Jeremy's IT Lab — Subnetting (VLSM) Day 15 Lab | CCNA 200-301](https://www.youtube.com/watch?v=Rn_E1Qv8--I)
- [Jeremy's IT Lab — Full CCNA Course](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ)
- [Cisco — IP Addressing and Subnetting for New Users](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)
- [Cisco — Configuring Static Routing](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/configuration/xe-16/irp-xe-16-book/irp-static-route.html)
- [Cisco Networking Academy — Packet Tracer](https://www.netacad.com/courses/packet-tracer)
- [IETF RFC 1519 — Classless Inter-Domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc1519)
