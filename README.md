# Cisco-CCNA-Enterprise-Network-Lab    
# Network Lab: 3 Routers, 2 PCs (Cisco Packet Tracer)

A CCNA lab connecting two LANs through three routers using static routing.

## Topology

- PC1 -> SW1 -> R1 (LAN 192.168.1.0/24)
- R1 <-> R2 (link 192.168.12.0/24)
- R2 <-> R3 (link 192.168.13.0/24)
- R3 -> SW2 -> PC2 (LAN 192.168.3.0/24)

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC1 | Fa0 | 192.168.1.1 | 255.255.255.0 | 192.168.1.254 |
| R1 | Gig0/1 | 192.168.1.254 | 255.255.255.0 | n/a |
| R1 | Gig0/0 | 192.168.12.1 | 255.255.255.0 | n/a |
| R2 | Gig0/1 | 192.168.12.2 | 255.255.255.0 | n/a |
| R2 | Gig0/0 | 192.168.13.1 | 255.255.255.0 | n/a |
| R3 | Gig0/1 | 192.168.13.2 | 255.255.255.0 | n/a |
| R3 | Gig0/0 | 192.168.3.254 | 255.255.255.0 | n/a |
| PC2 | Fa0 | 192.168.3.1 | 255.255.255.0 | 192.168.3.254 |

## Key Ideas

- **ip address**: gives an interface its own address. Each side of a link gets a different host number on the same network.
- **ip route**: tells a router how to reach a remote network. Format: `ip route <remote network> <subnet mask> <next hop>`.
- **Remote network**: any network the router is not directly connected to.
- **Next hop**: the neighbor router's address on the shared link, never the router's own address.
- If you change a host number, change it everywhere it is used, including in ip route commands.

## R1 Configuration

```
enable
configure terminal
hostname R1
interface gigabitEthernet 0/1
ip address 192.168.1.254 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/0
ip address 192.168.12.1 255.255.255.0
no shutdown
exit
ip route 192.168.13.0 255.255.255.0 192.168.12.2
ip route 192.168.3.0 255.255.255.0 192.168.12.2
end
write memory
```

R1 is directly connected to networks 1 and 12, so it only needs routes to networks 13 and 3, both reached through R2 (192.168.12.2).

## R2 Configuration

```
enable
configure terminal
hostname R2
interface gigabitEthernet 0/1
ip address 192.168.12.2 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/0
ip address 192.168.13.1 255.255.255.0
no shutdown
exit
ip route 192.168.1.0 255.255.255.0 192.168.12.1
ip route 192.168.3.0 255.255.255.0 192.168.13.2
end
write memory
```

R2 has two neighbors: R1 (192.168.12.1) leads to network 1, and R3 (192.168.13.2) leads to network 3.

## R3 Configuration

```
enable
configure terminal
hostname R3
interface gigabitEthernet 0/1
ip address 192.168.13.2 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/0
ip address 192.168.3.254 255.255.255.0
no shutdown
exit
ip route 192.168.1.0 255.255.255.0 192.168.13.1
ip route 192.168.12.0 255.255.255.0 192.168.13.1
end
write memory
```

R3 reaches networks 1 and 12 through R2 (192.168.13.1).

## Testing

1. From PC1, open Command Prompt and run `ping 192.168.3.1`.
2. From PC2, run `ping 192.168.1.1`.
3. On any router, run `show ip route` to see static routes marked with S.

## Troubleshooting Notes

- If a ping fails, check that every interface is up with `show ip interface brief`.
- If the router seems stuck after a typo, wait for the domain lookup to time out, or press Ctrl+Shift+6. Prevent it with `no ip domain-lookup`.
- Make sure each PC's default gateway matches its router interface address.

## Files

# VLSM & Static Routing over Fiber Optic (Cisco Packet Tracer)

## Topology Overview
- **Routers:** Cisco 2911 (`R1` and `RouterR2`) with `HWIC-1GE-SFP` and `GLC-LH-SMD` SFP modules connected via **Fiber Optic** on `GigabitEthernet0/0/0`.
- **Switches:** Cisco 2960-24TT (`SW1` and `SW2`).
- **Base Network:** `192.168.100.0/24`

## VLSM Subnetting Plan
| Segment | Subnet / Prefix | Subnet Mask | Usable Range | Assigned IPs |
| :--- | :--- | :--- | :--- | :--- |
| **LAN 1** | `192.168.100.0/26` | `255.255.255.192` | `.1` – `.62` | `R1` (`Gig0/0`): `.1` \| `PC1`: `.2` |
| **LAN 2** | `192.168.100.64/27` | `255.255.255.224` | `.65` – `.94` | `R2` (`Gig0/0`): `.65` \| `PC2`: `.66` |
| **WAN Link** | `192.168.100.96/30` | `255.255.255.252` | `.97` – `.98` | `R1` (`Gig0/0/0`): `.97` \| `R2` (`Gig0/0/0`): `.98` |

## Key CLI Commands Used
### R1
```cisco
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 description LAN1
 ip address 192.168.100.1 255.255.255.192
 no shutdown
exit
interface gigabitEthernet 0/0/0
 description WAN
 ip address 192.168.100.97 255.255.255.252
 no shutdown
exit
ip route 192.168.100.64 255.255.255.224 192.168.100.98
end
write memory
- `CCNA Lab 2.pkt`: the Packet Tracer project file.

enable
configure terminal
hostname R2
interface gigabitEthernet 0/0
 description LAN2
 ip address 192.168.100.65 255.255.255.224
 no shutdown
exit
interface gigabitEthernet 0/0/0
 description WAN
 ip address 192.168.100.98 255.255.255.252
 no shutdown
exit
ip route 192.168.100.0 255.255.255.192 192.168.100.97
end
write memory

# VLSM, Fiber WAN & Static Routing Lab (`vlsm-fiber-static-routing.pkt`)

A practical Cisco Packet Tracer enterprise network simulation designed to practice Variable Length Subnet Masking (VLSM), inter-LAN routing over a WAN link, end-host IP/subnet mask/default gateway alignment, and end-to-end ICMP connectivity troubleshooting.

---

## 1. Lab Objectives
- Design and apply **VLSM** subnets from an IPv4 address block to match host requirements per LAN segment and point-to-point WAN links without wasting IP addresses.
- Configure router interfaces (`GigabitEthernet`), switch access/trunk links (`FastEthernet` / `GigabitEthernet`), and end devices (`pc1`, `PC2`, `Pc3`, `PC4`, etc.).
- Implement **Static Routing** (`ip route`) across routers so isolated subnets can exchange traffic bidirectionally.
- Diagnose and resolve common Layer 2 / Layer 3 issues, specifically **Subnet Mask mismatches**, **ARP resolution behavior**, and **`Request timed out` / `Failed` ICMP** scenarios.

---

## 2. Network Topology Overview
The topology models a multi-segment enterprise network connected through routers and switches:
- **Core / Edge Routers:** `R1` and `R2` (`RouterR2`) interconnected via a dedicated **WAN Link** (`/30` subnet) on `Gig0/0/0`.
- **Access Switches:** Layer 2 switches (`2960-24TT` such as `Sw1`, `Sw2`, `Sw3`, `Sw4`) connecting end hosts to their respective router LAN interfaces.
- **LAN Segments & End Hosts:** Multiple LAN segments (`LAN 1` through `LAN 4` / `LAN1`–`LAN2` depending on the lab variant) containing host PCs (`pc1`, `PC2`, `Pc3`, `PC4`, etc.).

> **Note:** Two lab files were worked on during practice:
> - `vlsm-fiber-static-routing.pkt` (using `192.168.100.0` VLSM segments such as `/26` and `/27` across LANs and a WAN link)
> - The multi-LAN VLSM lab on `192.168.20.0/24` segmented into smaller subnets (`/26`, `/27`, `/28`, `/29`, `/30`).

---

## 3. Addressing & VLSM Design Reference
Replace the placeholder values below with the exact subnet IDs, usable host ranges, subnet masks, and default gateways used in your `.pkt` file:

| Segment / Link | Subnet / Prefix | Subnet Mask | Usable Host Range | Default Gateway / Interface IP | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LAN 1** | `<Subnet_1/26>` | `255.255.255.192` | `<First_Usable> – <Last_Usable>` | `<R1_LAN1_IP>` (`Gig0/1`) | High-host segment (e.g., up to ~50–62 hosts) |
| **LAN 2** | `<Subnet_2/27>` | `255.255.255.224` | `<First_Usable> – <Last_Usable>` | `<R2_LAN2_IP>` (`Gig0/1`) | Medium-host segment (e.g., up to ~20–30 hosts) |
| **LAN 3 / LAN 4** | `<Subnet_3/28 or /29>` | `255.255.255.240` / `.248` | `<First_Usable> – <Last_Usable>` | `<Router_LAN_IP>` | Smaller branch/department LANs |
| **WAN Link** | `<WAN_Subnet/30>` | `255.255.255.252` | `<R1_WAN_IP>` & `<R2_WAN_IP>` | Point-to-point (`Gig0/0/0`) | 2 usable IPs for router-to-router link |

---

## 4. Configuration Steps

### A. Router Interface Configuration (`R1` & `R2`)
On each router in global configuration mode:
```cisco
enable
configure terminal
interface GigabitEthernet0/1
 description LAN_Interface
 ip address <LAN_IP> <VLSM_Subnet_Mask>
 no shutdown
exit

interface GigabitEthernet0/0/0
 description WAN_Link
 ip address <WAN_IP> 255.255.255.252
 no shutdown
exit
end
write memory
