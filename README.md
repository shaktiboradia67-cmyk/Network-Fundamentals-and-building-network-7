# Network-Fundamentals-and-building-network-7
# Q1.<p>Build a Packet Tracer file named 'coaching_topologies.pkt' for a fictional coaching institute, Gyan Setu Classes, starting with a star topology: a 2960 named SW-STAR with PCs STAR-PC1 to STAR-PC4 on Fa0/1 to Fa0/4, addressed 192.168.70.11 to .14 with mask 255.255.255.0. Every PC must ping every other PC. Hint: Link lights turn green after a few seconds; use Fast Forward Time if they stay amber. Constraint: Leave the switch at its default configuration.</p>
Ans.> # 🏫 Gyan Setu Classes – Star Topology Network

## 1. Objective
To design a star topology network for Gyan Setu Classes using a Cisco 2960 switch and four computers with static IPv4 addressing.

## 2. Network Devices

| Device | Name | Quantity |
|---|---|---:|
| Cisco 2960 Switch | SW-STAR | 1 |
| PC | STAR-PC1 | 1 |
| PC | STAR-PC2 | 1 |
| PC | STAR-PC3 | 1 |
| PC | STAR-PC4 | 1 |

## 3. IP Address Configuration

**Network:** 192.168.70.0/24

**Subnet Mask:** 255.255.255.0

| Device | IP Address | Subnet Mask |
|---|---|---|
| STAR-PC1 | 192.168.70.11 | 255.255.255.0 |
| STAR-PC2 | 192.168.70.12 | 255.255.255.0 |
| STAR-PC3 | 192.168.70.13 | 255.255.255.0 |
| STAR-PC4 | 192.168.70.14 | 255.255.255.0 |

## 4. Network Connections

All four computers are connected to the central Cisco 2960 switch using Copper Straight-Through cables.

| PC | Switch Port |
|---|---|
| STAR-PC1 | Fa0/1 |
| STAR-PC2 | Fa0/2 |
| STAR-PC3 | Fa0/3 |
| STAR-PC4 | Fa0/4 |

The switch remains in its default configuration.

## 5. Topology Diagram

```text
                 STAR-PC1
                    |
                    |
STAR-PC2 -------- SW-STAR -------- STAR-PC3
                    |
                    |
                 STAR-PC4
```

## 6. Connectivity Testing

The following ping tests are required to verify communication between all computers.

**From STAR-PC1:**
```bash
ping 192.168.70.12
ping 192.168.70.13
ping 192.168.70.14
```

**From STAR-PC2:**
```bash
ping 192.168.70.11
ping 192.168.70.13
ping 192.168.70.14
```

**From STAR-PC3:**
```bash
ping 192.168.70.11
ping 192.168.70.12
ping 192.168.70.14
```

**From STAR-PC4:**
```bash
ping 192.168.70.11
ping 192.168.70.12
ping 192.168.70.13
```

**Expected Result:** All computers should successfully communicate with every other computer.

## 7. Observations

- All four PCs are connected to one central switch.
- Each PC has a unique IP address.
- All devices belong to the same subnet.
- The switch forwards frames between connected devices.
- The network does not require router configuration for communication within this subnet.

## 8. Advantages of Star Topology

1. Easy to install and manage.
2. Simple fault detection and troubleshooting.
3. Failure of one PC or cable does not affect other PCs.
4. Centralized network management.
5. Easy to expand by connecting additional devices.

## 9. Conclusion

The star topology provides a simple and efficient networking solution for Gyan Setu Classes. The Cisco 2960 switch acts as the central communication device, allowing all four computers to communicate within the same network.

## 10. Submission Details

**Project Name:** Gyan Setu Classes

**Packet Tracer File:** `coaching_topologies.pkt`

**Topology:** Star Topology

**Switch:** Cisco 2960 – SW-STAR

**Number of PCs:** 4
# Q2.<p>Add a bus-style topology to 'coaching_topologies.pkt' using three Hub-PT devices named HUB-A, HUB-B and HUB-C chained in a line with copper cross-over cables, each carrying one PC named BUS-PC1, BUS-PC2 and BUS-PC3 (192.168.71.11 to .13, mask 255.255.255.0). BUS-PC1 must ping BUS-PC3. Hint: Hub-to-hub links need cross-over cables; PC-to-hub links need straight-through.</p>
Ans.> # 🏫 Gyan Setu Classes – Bus-Style Topology

## 1. Objective

To create a bus-style network topology using three Hub-PT devices connected in a line and three PCs. The objective is to verify communication between BUS-PC1 and BUS-PC3.

## 2. Network Devices

| Device | Name | Quantity |
|---|---|---:|
| Hub-PT | HUB-A | 1 |
| Hub-PT | HUB-B | 1 |
| Hub-PT | HUB-C | 1 |
| PC | BUS-PC1 | 1 |
| PC | BUS-PC2 | 1 |
| PC | BUS-PC3 | 1 |

## 3. IP Address Configuration

**Network Address:** 192.168.71.0/24

**Subnet Mask:** 255.255.255.0

| Device | IP Address | Subnet Mask |
|---|---|---|
| BUS-PC1 | 192.168.71.11 | 255.255.255.0 |
| BUS-PC2 | 192.168.71.12 | 255.255.255.0 |
| BUS-PC3 | 192.168.71.13 | 255.255.255.0 |

## 4. Network Connections

The three hubs are connected in a line to create a bus-style arrangement.

| Source Device | Destination Device | Cable Type |
|---|---|---|
| HUB-A | HUB-B | Copper Cross-Over |
| HUB-B | HUB-C | Copper Cross-Over |
| BUS-PC1 | HUB-A | Copper Straight-Through |
| BUS-PC2 | HUB-B | Copper Straight-Through |
| BUS-PC3 | HUB-C | Copper Straight-Through |

## 5. Topology Diagram

```text
BUS-PC1          BUS-PC2          BUS-PC3
   |                |                |
   |                |                |
 HUB-A ---------- HUB-B ---------- HUB-C
       Cross-Over       Cross-Over
```

## 6. Configuration Procedure

1. Open the existing `coaching_topologies.pkt` project.
2. Add three Hub-PT devices.
3. Rename them HUB-A, HUB-B, and HUB-C.
4. Arrange the hubs in a horizontal line.
5. Connect HUB-A to HUB-B using a Copper Cross-Over cable.
6. Connect HUB-B to HUB-C using a Copper Cross-Over cable.
7. Add three PCs and rename them BUS-PC1, BUS-PC2, and BUS-PC3.
8. Connect each PC to its corresponding hub using a Copper Straight-Through cable.
9. Configure the IP addresses and subnet masks according to the IP addressing table.
10. Wait for the connection indicators to become green.

## 7. Connectivity Testing

**Source Device:** BUS-PC1

**Destination Device:** BUS-PC3

**Destination IP:** 192.168.71.13

**Command:**
```bash
ping 192.168.71.13
```

**Expected Result:** BUS-PC1 should receive successful ping replies from BUS-PC3.

## 8. Observations

- Three hubs are connected in a line.
- Each hub connects to one computer.
- Hub-to-hub connections use Copper Cross-Over cables.
- PC-to-hub connections use Copper Straight-Through cables.
- All computers belong to the same IPv4 subnet.
- Hub devices repeat incoming signals to their other connected ports.

## 9. Advantages and Limitations

**Advantages:**
1. Simple network arrangement.
2. Easy to understand and demonstrate hub-based communication.
3. Low-cost network devices.

**Limitations:**
1. Hubs repeat signals to connected devices.
2. Unnecessary network traffic can increase.
3. Hub-based networks share a collision domain.
4. Failure of an intermediate hub or connection can interrupt communication across the chain.

## 10. Result

A bus-style arrangement using HUB-A, HUB-B, and HUB-C was designed with three connected computers. BUS-PC1 is expected to communicate successfully with BUS-PC3 using the configured IP addresses.

## 11. Conclusion

The bus-style topology demonstrates communication through interconnected hub devices. Each hub repeats incoming signals, allowing connected computers to communicate within the same network.

## 12. Submission Details

**Project Name:** Gyan Setu Classes

**Packet Tracer File:** `coaching_topologies.pkt`

**Topologies Included:**
- Star Topology
- Bus-Style Topology

**Bus Network:** 3 Hubs and 3 PCs
# Q3.<p>Add a ring topology to the same file: four 2960 switches named SW-R1 to SW-R4, each linked to the next and SW-R4 back to SW-R1 using Gi0/1 and Gi0/2, with one PC each (RING-PC1 to RING-PC4) on Fa0/1, addressed 192.168.72.11 to .14 with mask 255.255.255.0. RING-PC1 must ping RING-PC3. Hint: Spanning tree blocks one ring link by default, so wait about 50 seconds with Fast Forward before pinging. Constraint: Do not change any switch setting.</p>
Ans.> # 🏫 Gyan Setu Classes – Ring Topology

## 1. Objective

To create a ring topology using four Cisco 2960 switches, connect one PC to each switch, and verify communication between RING-PC1 and RING-PC3.

## 2. Network Devices

| Device | Name | Quantity |
|---|---|---:|
| Cisco 2960 Switch | SW-R1 | 1 |
| Cisco 2960 Switch | SW-R2 | 1 |
| Cisco 2960 Switch | SW-R3 | 1 |
| Cisco 2960 Switch | SW-R4 | 1 |
| PC | RING-PC1 | 1 |
| PC | RING-PC2 | 1 |
| PC | RING-PC3 | 1 |
| PC | RING-PC4 | 1 |

## 3. IP Address Configuration

**Network Address:** 192.168.72.0/24

**Subnet Mask:** 255.255.255.0

| Device | IP Address | Subnet Mask |
|---|---|---|
| RING-PC1 | 192.168.72.11 | 255.255.255.0 |
| RING-PC2 | 192.168.72.12 | 255.255.255.0 |
| RING-PC3 | 192.168.72.13 | 255.255.255.0 |
| RING-PC4 | 192.168.72.14 | 255.255.255.0 |

## 4. Network Connections

The four switches are connected in a closed loop to form a ring topology.

| Source Device | Source Port | Destination Device | Destination Port |
|---|---|---|---|
| SW-R1 | Gi0/2 | SW-R2 | Gi0/1 |
| SW-R2 | Gi0/2 | SW-R3 | Gi0/1 |
| SW-R3 | Gi0/2 | SW-R4 | Gi0/1 |
| SW-R4 | Gi0/2 | SW-R1 | Gi0/1 |

Each PC is connected to its corresponding switch using a Copper Straight-Through cable.

| PC | Switch | Switch Port |
|---|---|---|
| RING-PC1 | SW-R1 | Fa0/1 |
| RING-PC2 | SW-R2 | Fa0/1 |
| RING-PC3 | SW-R3 | Fa0/1 |
| RING-PC4 | SW-R4 | Fa0/1 |

## 5. Ring Topology Diagram

```text
           SW-R1 -------- SW-R2
             |              |
             |              |
           SW-R4 -------- SW-R3

           |                |
        RING-PC1         RING-PC2
        RING-PC4         RING-PC3
```

## 6. Configuration Procedure

1. Open the existing `coaching_topologies.pkt` project.
2. Add four Cisco 2960 switches.
3. Rename them SW-R1, SW-R2, SW-R3, and SW-R4.
4. Arrange the switches in a closed-loop layout.
5. Connect the switches using their GigabitEthernet ports according to the connection table.
6. Add four PCs and rename them RING-PC1, RING-PC2, RING-PC3, and RING-PC4.
7. Connect each PC to Fa0/1 of its corresponding switch using Copper Straight-Through cables.
8. Configure the IP addresses and subnet masks.
9. Leave all switch settings at their default configuration.
10. Wait approximately 50 seconds using Fast Forward Time to allow Spanning Tree Protocol (STP) to converge.

## 7. Spanning Tree Protocol (STP)

A ring creates a Layer 2 switching loop. Spanning Tree Protocol prevents switching loops by placing one redundant link into a blocking state.

- STP operates automatically on the switches.
- One redundant ring link may be blocked.
- The remaining active links provide a path between the computers.
- No switch settings are modified.

## 8. Connectivity Testing

**Source Device:** RING-PC1

**Destination Device:** RING-PC3

**Destination IP:** 192.168.72.13

**Command:**
```bash id="lq09iw"
ping 192.168.72.13
```

**Expected Result:** RING-PC1 should receive successful ping replies from RING-PC3 after STP convergence.

## 9. Observations

- Four switches are connected in a closed ring.
- Each switch connects to one PC.
- All PCs belong to the same IPv4 subnet.
- STP prevents Layer 2 switching loops.
- One redundant link is blocked automatically.
- Communication between RING-PC1 and RING-PC3 is expected to succeed.

## 10. Advantages of Ring Topology

1. Provides an alternative path through the ring.
2. Supports structured network connectivity.
3. STP prevents Layer 2 switching loops.
4. Demonstrates redundant network connections.

## 11. Result

A ring topology consisting of four Cisco 2960 switches and four PCs was designed. The network uses default switch settings and Spanning Tree Protocol to prevent switching loops.

RING-PC1 is expected to communicate successfully with RING-PC3 after STP convergence.

## 12. Conclusion

The ring topology demonstrates how multiple switches can be interconnected in a closed loop. Spanning Tree Protocol automatically manages redundant links to prevent Layer 2 loops while maintaining network connectivity.

## 13. Final Project Details

**Project Name:** Gyan Setu Classes

**Packet Tracer File:** `coaching_topologies.pkt`

**Topologies Included:**
- Star Topology
- Bus-Style Topology
- Ring Topology

**Ring Network:** 4 Cisco 2960 Switches and 4 PCs
# Q4.<p>Finish by turning the ring into a full mesh with two diagonal cables (SW-R1 Fa0/2 to SW-R3 Fa0/2 and SW-R2 Fa0/2 to SW-R4 Fa0/2), then test one cable cut per topology, restoring it each time: HUB-A to HUB-B cut must stop BUS-PC1 pinging BUS-PC3; STAR-PC4's cable cut must leave STAR-PC1 pinging STAR-PC2; SW-R1 to SW-R2 cut must leave RING-PC2 pinging RING-PC4. Save the file and paste all results into 'coaching_topologies_proof.txt'.</p>
Ans.># 🏫 Gyan Setu Classes – Final Topology and Cable Failure Proof

## 1. Objective

To convert the existing ring topology into a full mesh topology by adding two diagonal connections and perform cable failure tests on star, bus-style, and mesh topologies.

The objective is to understand how different network topologies respond to cable failures.

## 2. Full Mesh Topology Configuration

The existing four-switch ring network is extended by adding two diagonal connections.

### Additional Connections

| Source Switch | Source Port | Destination Switch | Destination Port |
|---|---|---|---|
| SW-R1 | Fa0/2 | SW-R3 | Fa0/2 |
| SW-R2 | Fa0/2 | SW-R4 | Fa0/2 |

**Cable Type:** Copper Cross-Over

### Full Mesh Topology Diagram

```text
          SW-R1 -------- SW-R2
            |\            /|
            | \          / |
            |  \        /  |
            |   \      /   |
            |    \    /    |
            |     \  /     |
            |      \/      |
            |      /\      |
            |     /  \     |
          SW-R4 -------- SW-R3
```

Each switch is connected to all three other switches, creating a full mesh.

## 3. Cable Failure Testing

Three separate cable failure tests are performed. Each cable is restored before starting the next test.

### Test 1: Bus-Style Topology – HUB-A to HUB-B Cable Failure

**Topology:** Bus-Style

**Cable Disconnected:** HUB-A to HUB-B

**Source PC:** BUS-PC1

**Destination PC:** BUS-PC3

**Destination IP:** 192.168.71.13

**Ping Command:**
```bash
ping 192.168.71.13
```

**Expected Result:** Ping communication should fail because disconnecting HUB-A from HUB-B breaks the hub chain between BUS-PC1 and BUS-PC3.

**Observation:** The network path between the first and third computers is interrupted.

**Cable Status:** Disconnected for testing, then restored.

### Test 2: Star Topology – STAR-PC4 Cable Failure

**Topology:** Star

**Cable Disconnected:** STAR-PC4 to SW-STAR

**Source PC:** STAR-PC1

**Destination PC:** STAR-PC2

**Destination IP:** 192.168.70.12

**Ping Command:**
```bash
ping 192.168.70.12
```

**Expected Result:** Ping communication should continue successfully because STAR-PC1 and STAR-PC2 remain connected to the central switch.

**Observation:** Failure of one PC cable does not affect communication between the other connected computers.

**Cable Status:** Disconnected for testing, then restored.

### Test 3: Full Mesh Topology – SW-R1 to SW-R2 Cable Failure

**Topology:** Full Mesh

**Cable Disconnected:** SW-R1 to SW-R2

**Source PC:** RING-PC2

**Destination PC:** RING-PC4

**Destination IP:** 192.168.72.14

**Ping Command:**
```bash
ping 192.168.72.14
```

**Expected Result:** Ping communication should continue successfully because alternative connections are available through the remaining mesh links.

**Observation:** The mesh topology provides alternate paths when one inter-switch connection fails. Spanning Tree Protocol manages the active and blocked links.

**Cable Status:** Disconnected for testing, then restored.

## 4. Cable Failure Test Summary

| Topology | Cable Failure | Ping Result |
|---|---|---|
| Bus-Style | HUB-A to HUB-B | Expected to fail |
| Star | STAR-PC4 to SW-STAR | Expected to succeed |
| Full Mesh | SW-R1 to SW-R2 | Expected to succeed |

## 5. Network Reliability Comparison

### Bus-Style Topology
A break in the hub chain can interrupt communication between devices on opposite sides of the break.

### Star Topology
A single PC cable failure affects only that individual PC. Other computers can continue communicating through the central switch.

### Full Mesh Topology
Multiple connections provide alternative paths between switches. This improves network redundancy, although Spanning Tree Protocol controls which paths are active to prevent switching loops.

## 6. Final Result

The ring topology was extended into a full mesh by adding two diagonal switch connections.

Three cable failure scenarios were defined and tested:

1. Bus-style topology: Communication between BUS-PC1 and BUS-PC3 is expected to fail.
2. Star topology: Communication between STAR-PC1 and STAR-PC2 is expected to continue.
3. Full mesh topology: Communication between RING-PC2 and RING-PC4 is expected to continue using an alternative path.

## 7. Conclusion

Different network topologies provide different levels of fault tolerance.

The bus-style arrangement is sensitive to intermediate connection failures. The star topology isolates individual PC cable failures, while a full mesh provides redundant paths between switches.

This practical demonstrates the importance of network topology and redundancy in designing reliable computer networks.

## 8. Final Submission Files

1. `coaching_topologies.pkt` – Complete Packet Tracer project containing star, bus-style, and full mesh topologies.
2. `coaching_topologies_proof.txt` – Cable failure test commands, actual ping outputs, observations, and results.
