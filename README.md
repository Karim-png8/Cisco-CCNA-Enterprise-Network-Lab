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
# VLSM Subnetting with Static Routing over Fiber

A Cisco Packet Tracer lab that divides `192.168.20.0/24` into right-sized subnets using VLSM and connects two sites over a single-mode fiber link with static routing.

## Topology

```
PC1 — Sw1 — G0/1 ┐                      ┌ G0/1 — Sw3 — PC3
                 R1 == G0/0/0 fiber == R2
PC2 — Sw2 — G0/0 ┘                      └ G0/0 — Sw4 — PC4
```

Devices: 2 × Cisco 2911 routers, 4 × Cisco 2960-24TT switches, 4 PCs.

## Addressing plan

| Segment | Subnet | Mask | Usable hosts | Gateway | PC address |
|---|---|---|---|---|---|
| LAN 1 (R1 G0/1) | 192.168.20.0/26 | 255.255.255.192 | 62 | .62 | PC1: .1 |
| LAN 2 (R1 G0/0) | 192.168.20.64/27 | 255.255.255.224 | 30 | .94 | PC2: .65 |
| LAN 3 (R2 G0/1) | 192.168.20.96/28 | 255.255.255.240 | 14 | .110 | PC3: .97 |
| LAN 4 (R2 G0/0) | 192.168.20.112/29 | 255.255.255.248 | 6 | .118 | PC4: .113 |
| R1–R2 fiber link | 192.168.20.120/30 | 255.255.255.252 | 2 | R1: .121, R2: .122 | — |

## Static routes

**R1**
```
ip route 192.168.20.96 255.255.255.240 192.168.20.122
ip route 192.168.20.112 255.255.255.248 192.168.20.122
```

**R2**
```
ip route 192.168.20.0 255.255.255.192 192.168.20.121
ip route 192.168.20.64 255.255.255.224 192.168.20.121
```

## How to run

1. Open the `.pkt` file in Cisco Packet Tracer 9.0 or later.
2. Wait for the links to come up.
3. From PC1, test connectivity to the other LANs:
   ```
   ping 192.168.20.65
   ping 192.168.20.97
   ping 192.168.20.113
   ```

## Skills demonstrated

VLSM subnet design, router interface configuration, static routing, and fiber connectivity between routers.


# Inter-VLAN Routing (Router-on-a-Stick)

A Cisco Packet Tracer lab that separates three departments into VLANs and routes between them using 802.1Q sub-interfaces on a single router link.

## Topology

- 1 × Cisco 2911 router (R1)
- 1 × Cisco 2960-24TT switch (SW1)
- 6 PCs, two in each VLAN
- Trunk link: SW1 G0/1 — R1 G0/0

## VLANs and addressing

| VLAN | Department | Switch ports | Subnet | Gateway | PCs |
|---|---|---|---|---|---|
| 10 | HR | Fa0/1–2 | 192.168.30.0/27 | 192.168.30.1 | .2, .3 |
| 20 | IT | Fa0/3–4 | 192.168.30.32/27 | 192.168.30.33 | .34, .35 |
| 30 | Sales | Fa0/5–6 | 192.168.30.64/27 | 192.168.30.65 | .66, .68 |

## Router sub-interfaces

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.30.1 255.255.255.224
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.30.33 255.255.255.224
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.65 255.255.255.224
```

## How to run

1. Open the `.pkt` file in Cisco Packet Tracer 9.0 or later.
2. Wait for the links to come up.
3. From a PC in VLAN 10, test routing to the other VLANs:
   ```
   ping 192.168.30.34
   ping 192.168.30.66
   ```

## Skills demonstrated

VLAN configuration, access and trunk ports, 802.1Q encapsulation, inter-VLAN routing and /27 subnetting.

# Inter-VLAN Routing with Two Switches (Router-on-a-Stick)

A Cisco Packet Tracer lab with two VLANs spread across two switches. A single router link routes between the VLANs using 802.1Q sub-interfaces, and the switches are connected by a trunk with a custom native VLAN.

## Topology

```
Pc1, Pc2 — Sw1 ══ trunk ══ Sw2 — PC3, PC4
                            ║
                          trunk
                            ║
                           R1
```

Devices: 1 × Cisco 2911 router, 2 × Cisco 2960-24TT switches, 4 PCs.

| Link | Ports |
|---|---|
| Sw1 — Sw2 | G0/1 — G0/1 (trunk) |
| Sw2 — R1 | G0/2 — G0/0 (trunk, allowed VLANs 10 and 20) |

## VLANs and addressing

| VLAN | Name | Subnet | Gateway | Hosts |
|---|---|---|---|---|
| 10 | HR | 192.168.1.0/27 | 192.168.1.1 | Pc1: .5, Pc2: .6 (on Sw1) |
| 20 | IT | 192.168.1.32/27 | 192.168.1.34 | PC3: .37, PC4: .38 (on Sw2) |

## Router sub-interfaces

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.224
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.1.34 255.255.255.224
```

## Switch notes

- Both VLANs are created on **both** switches.
- Trunk ports use native VLAN 1000 instead of the default VLAN 1.
- Access ports: Fa0/1–2 on each switch.

## How to run

1. Open the `.pkt` file in Cisco Packet Tracer 9.0 or later.
2. Wait for the links to come up.
3. Test inter-VLAN connectivity between hosts:
   - From PC3 (VLAN 20) to Pc1 (VLAN 10):
     ```
     ping 192.168.1.5
     ```
   - From Pc1 (VLAN 10) to PC3 (VLAN 20):
     ```
     ping 192.168.1.37
     ```
   - Optionally, ping each gateway: `192.168.1.1` (VLAN 10) and `192.168.1.34` (VLAN 20).

   The first ping may time out once while ARP resolves.

## Troubleshooting

**Problem:** PCs in VLAN 10 could not ping their gateway.

**Cause:** VLAN 10 existed only on Sw1 and VLAN 20 only on Sw2, so each switch dropped the other VLAN's traffic.

**Fix:** Created both VLANs on both switches, then verified with:
```
show vlan brief
show interfaces trunk
```

## Skills demonstrated

VLANs across multiple switches, 802.1Q trunking, native VLAN configuration, Router-on-a-Stick, /27 subnetting and troubleshooting with show commands.

# Inter-VLAN Routing with a Layer 3 Switch (SVI)

A Cisco Packet Tracer lab where a Layer 3 switch routes between four VLANs using SVIs, and connects to a router through a routed port with a /30 link and a default route.

## Topology

```
Pc1, Pc2, Pc3, Pc4 — SW1 ══ trunk ══ SW2 (L3) — Pc5, Pc6, PC7
                                       ║
                                  routed link /30
                                       ║
                                      R1
```

Devices: 1 × Cisco 3560-24PS (SW2, Layer 3), 1 × Cisco 2960-24TT (SW1, Layer 2), 1 × Cisco 2911 router (R1), 7 PCs.

## VLANs and addressing

| VLAN | Name | Subnet | SVI (gateway) | Hosts | Switch ports |
|---|---|---|---|---|---|
| 10 | HR | 192.168.1.0/27 | 192.168.1.30 | Pc1: .1, Pc2: .2 | SW1 Fa0/1–2 |
| 20 | SALES | 192.168.1.32/27 | 192.168.1.62 | Pc3: .33, Pc4: .34 | SW1 Fa0/3–4 |
| 30 | ENGINEERING | 192.168.1.64/27 | 192.168.1.94 | Pc5: .65 | SW2 Fa0/1 |
| 40 | IT | 192.168.1.96/27 | 192.168.1.126 | Pc6: .97, PC7: .98 | SW2 Fa0/2–3 |
| — | SW2–R1 link | 192.168.1.128/30 | SW2: .129, R1: .130 | — | SW2 G0/2 (routed port) |

## Key configuration

**SW2 (Layer 3 switch)**
```
ip routing
interface vlan 10
 ip address 192.168.1.30 255.255.255.224
interface vlan 20
 ip address 192.168.1.62 255.255.255.224
interface vlan 30
 ip address 192.168.1.94 255.255.255.224
interface vlan 40
 ip address 192.168.1.126 255.255.255.224
interface GigabitEthernet0/2
 no switchport
 ip address 192.168.1.129 255.255.255.252
ip route 0.0.0.0 0.0.0.0 192.168.1.130
```

**Trunk between SW1 and SW2** (native VLAN 99, allowed VLANs 10, 20 and 99)
```
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
```

**R1** (summary route back to all four VLANs)
```
ip route 192.168.1.0 255.255.255.128 192.168.1.129
```

## How to run

1. Open the `.pkt` file in Cisco Packet Tracer 9.0 or later.
2. Wait for the links to come up.
3. Test routing between VLANs:
   ```
   Pc1 -> ping 192.168.1.65     (VLAN 10 to VLAN 30)
   Pc3 -> ping 192.168.1.97     (VLAN 20 to VLAN 40)
   ```
4. Test the link to the router from any PC:
   ```
   ping 192.168.1.130
   ```

## Notes

- Inter-VLAN routing is done by SW2 itself, so R1 is not involved in traffic between VLANs.
- R1 needs a route back to the VLAN subnets, which is why the summary route `192.168.1.0/25` is used.

## Skills demonstrated

Layer 3 switching with SVIs, routed ports, trunking with a custom native VLAN, default and summary static routes, and /27 and /30 subnetting.

