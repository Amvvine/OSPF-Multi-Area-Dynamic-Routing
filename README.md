# OSPF Multi-Area – Dynamic Routing

A Cisco networking lab demonstrating **Dynamic Routing and Route Summarization** using OSPF Multi-Area.

## Project Overview

This project implements **Open Shortest Path First (OSPF)** to enable dynamic routing between multiple networks using different OSPF areas.

Three routers exchange routing information, while R2 acts as an Area Border Router (ABR) connecting Area 1 and Area 0.

The project also demonstrates route summarization to reduce routing table entries.

### Router Roles

| **Router** | **Router ID** | **Role** | **Area** |
| ---------- | ------------- | -------- | -------- |
| R1         | 1.1.1.1       | Internal Router | Area 1 |
| R2         | 2.2.2.2       | ABR | Area 1 / Area 0 |
| R3         | 3.3.3.3       | Internal Router | Area 0 |

## Network Addressing

| **Device** | **Interface** | **IP Address** |
| ---------- | ------------- | -------------- |
| R1         | G0/0          | 10.0.12.1/30   |
| R1         | G0/1          | 10.1.1.1/24    |
| R2         | G0/0          | 10.0.12.2/30   |
| R2         | G0/1          | 10.0.23.1/30   |
| R3         | G0/0          | 10.0.23.2/30   |
| R3         | G0/1          | 10.3.3.1/24    |
| PC1        | NIC           | 10.1.1.10/24   |
| PC3        | NIC           | 10.3.3.10/24   |

Network 1: 10.1.1.0/24  
Network 2: 10.3.3.0/24  
R1–R2 Link: 10.0.12.0/30  
R2–R3 Link: 10.0.23.0/30  

Default Gateway PC1: 10.1.1.1  
Default Gateway PC3: 10.3.3.1

## OSPF Configuration

- Protocol: OSPF
- Process ID: 1
- Router IDs: 1.1.1.1 / 2.2.2.2 / 3.3.3.3
- Area 0: Backbone Area
- Area 1: Internal Area
- R2: Area Border Router (ABR)

R1 and R2 establish an OSPF adjacency in Area 1, while R2 and R3 establish an adjacency in Area 0.

R2 connects both areas and exchanges routing information between them.

## Route Summarization

Route summarization is configured on R2 (ABR) to advertise the Area 1 network using a summarized route.

**Configuration:**

```cisco
router ospf 1
 area 1 range 10.1.0.0 255.255.0.0
```

Instead of advertising the individual network 10.1.1.0/24 into Area 0, R2 advertises the summarized network 10.1.0.0/16.

## Verification and Testing

The OSPF configuration is verified using the following commands.

1. Verify OSPF neighbors.

```cisco
show ip ospf neighbor
```

2. Verify the routing table.

```cisco
show ip route
```

3. Verify OSPF summary information.

```cisco
show ip ospf database summary
```

4. Test connectivity between PC1 and PC3 using ping.

5. Verify that R3 receives the summarized route `10.1.0.0/16`.

## Expected Results

- R1 and R2 establish an OSPF adjacency in Area 1.
- R2 and R3 establish an OSPF adjacency in Area 0.
- R2 operates as the ABR between Area 1 and Area 0.
- R3 learns the Area 1 network through OSPF.
- Route summarization advertises 10.1.0.0/16.
- Routers dynamically exchange routing information.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- OSPF
- OSPF Multi-Area
- Area 0 and Area 1
- Route Summarization
- IPv4
- Dynamic Routing

## Learning Objectives

- Understand dynamic routing protocols.
- Configure OSPF on multiple routers.
- Understand OSPF areas and the backbone area.
- Configure an Area Border Router (ABR).
- Understand OSPF neighbor relationships.
- Configure route summarization.
- Verify routing tables and OSPF adjacencies.

---

**Author:** Amine Belhoudi  
**Field:** Networking & Cybersecurity
