# Cisco Packet Tracer Enterprise Branch Network Lab

> A complete enterprise-style branch network implementation built in Cisco Packet Tracer using VLAN segmentation, router-on-a-stick inter-VLAN routing, DHCP, NAT/PAT, ACL-based guest isolation, switch management, internal DNS/HTTP services, and simulated internet connectivity.

---

## Table of Contents

* [Project Overview](#project-overview)
* [Skills Demonstrated](#skills-demonstrated)
* [Final Topology](#final-topology)
* [Device Inventory](#device-inventory)
* [IP Addressing Plan](#ip-addressing-plan)
* [VLAN Plan](#vlan-plan)
* [Physical Cabling Plan](#physical-cabling-plan)
* [Implementation Phases](#implementation-phases)

  * [Phase 1: Add and Rename Devices](#phase-1-add-and-rename-devices)
  * [Phase 2: Cable the Network](#phase-2-cable-the-network)
  * [Phase 3: Configure VLANs on S1 and S2](#phase-3-configure-vlans-on-s1-and-s2)
  * [Phase 4: Configure S1-CORE](#phase-4-configure-s1-core)
  * [Phase 5: Configure S2-ACCESS](#phase-5-configure-s2-access)
  * [Phase 6: Configure Router-on-a-Stick on R1](#phase-6-configure-router-on-a-stick-on-r1)
  * [Phase 7: Configure DHCP on R1](#phase-7-configure-dhcp-on-r1)
  * [Phase 8: Configure NAT/PAT on R1](#phase-8-configure-natpat-on-r1)
  * [Phase 9: Configure Guest VLAN ACL](#phase-9-configure-guest-vlan-acl)
  * [Phase 10: Configure R1 Default Route](#phase-10-configure-r1-default-route)
  * [Phase 11: Configure Simulated ISP Router R2](#phase-11-configure-simulated-isp-router-r2)
  * [Phase 12: Configure Internal Server](#phase-12-configure-internal-server)
  * [Phase 13: Configure Simulated Internet Server](#phase-13-configure-simulated-internet-server)
  * [Phase 14: Configure PCs for DHCP](#phase-14-configure-pcs-for-dhcp)
* [Full Device Configurations](#full-device-configurations)
* [Validation and Testing](#validation-and-testing)
* [Troubleshooting Guide](#troubleshooting-guide)
* [Expected Final Behavior](#expected-final-behavior)
* [Portfolio Summary](#portfolio-summary)
  

---

## Project Overview

This lab simulates a small enterprise branch network. The design separates users, servers, guests, and network management into different VLANs. A Cisco router provides inter-VLAN routing using router-on-a-stick, DHCP services for end-user networks, NAT/PAT for outbound internet access, and ACLs to isolate guest users from internal systems.

The goal of this project is to demonstrate real-world networking fundamentals commonly used in help desk, desktop support, network support, junior system administrator, and cybersecurity roles.

---

## Skills Demonstrated

This lab demonstrates the ability to configure and validate:

* Cisco IOS command-line configuration
* VLAN segmentation
* Access ports and trunk ports
* Router-on-a-stick inter-VLAN routing
* DHCP pools and excluded address ranges
* NAT/PAT overload
* Default routing
* Extended access control lists
* Guest network isolation
* Internal DNS and HTTP services
* Switch management interfaces
* End-to-end network troubleshooting
* Packet Tracer topology documentation

---

## Final Topology

```text
                         +----------------------+
                         |   INTERNET-SERVER    |
                         |   198.51.100.10/24   |
                         +----------+-----------+
                                    |
                                    | 198.51.100.0/24
                                    |
                         +----------+-----------+
                         |        R2-ISP        |
                         | G0/0: 203.0.113.1   |
                         | G0/1: 198.51.100.1  |
                         +----------+-----------+
                                    |
                                    | WAN Link: 203.0.113.0/30
                                    |
                         +----------+-----------+
                         |      R1-BRANCH       |
                         | G0/1: 203.0.113.2   |
                         | G0/0: Trunk to S1   |
                         +----------+-----------+
                                    |
                                    | 802.1Q Trunk
                                    |
                         +----------+-----------+
                         |       S1-CORE        |
                         +----+-----+-----+-----+
                              |     |     |
                              |     |     |
                              |     |     +----------------------+
                              |     |                            |
                              |     |                     +------+------+
                              |     |                     | S2-ACCESS   |
                              |     |                     +---+-----+---+
                              |     |                         |     |
                              |     |                         |     |
                    +---------+     +---------+       +--------+     +--------+
                    | ADMIN-PC |     |HELPDESK |       |ENGINEER|     |GUEST-PC|
                    | VLAN 10  |     |VLAN 20  |       |VLAN 30 |     |VLAN 40 |
                    +----------+     +---------+       +--------+     +--------+
                              |
                              |
                    +---------+----------+
                    | INTERNAL-SERVER    |
                    | VLAN 50            |
                    | 192.168.50.10      |
                    +--------------------+
```

---

## Device Inventory

| Device          | Packet Tracer Model | Role                                               |
| --------------- | ------------------- | -------------------------------------------------- |
| R1-BRANCH       | Cisco 2911          | Branch router, inter-VLAN routing, DHCP, NAT, ACLs |
| R2-ISP          | Cisco 2911          | Simulated ISP router                               |
| S1-CORE         | Cisco 2960          | Core/access switch                                 |
| S2-ACCESS       | Cisco 2960          | Secondary access switch                            |
| INTERNAL-SERVER | Server-PT           | Internal DNS and HTTP server                       |
| INTERNET-SERVER | Server-PT           | Simulated external web server                      |
| ADMIN-PC        | PC-PT               | Admin VLAN endpoint                                |
| HELPDESK-PC     | PC-PT               | Help Desk VLAN endpoint                            |
| ENGINEERING-PC  | PC-PT               | Engineering VLAN endpoint                          |
| GUEST-PC        | PC-PT               | Guest VLAN endpoint                                |

---

## IP Addressing Plan

### Internal VLAN Networks

| VLAN | Name        | Network         | Default Gateway | Purpose              |
| ---: | ----------- | --------------- | --------------- | -------------------- |
|   10 | ADMIN       | 192.168.10.0/24 | 192.168.10.1    | Administrative users |
|   20 | HELPDESK    | 192.168.20.0/24 | 192.168.20.1    | Help Desk users      |
|   30 | ENGINEERING | 192.168.30.0/24 | 192.168.30.1    | Engineering users    |
|   40 | GUEST       | 192.168.40.0/24 | 192.168.40.1    | Guest users          |
|   50 | SERVERS     | 192.168.50.0/24 | 192.168.50.1    | Internal servers     |
|   99 | MGMT        | 192.168.99.0/24 | 192.168.99.1    | Switch management    |

### WAN and Simulated Internet Networks

| Segment                | Network         | Device          | Interface | IP Address    |
| ---------------------- | --------------- | --------------- | --------- | ------------- |
| R1-to-R2 WAN           | 203.0.113.0/30  | R1-BRANCH       | G0/1      | 203.0.113.2   |
| R1-to-R2 WAN           | 203.0.113.0/30  | R2-ISP          | G0/0      | 203.0.113.1   |
| Simulated Internet LAN | 198.51.100.0/24 | R2-ISP          | G0/1      | 198.51.100.1  |
| Simulated Internet LAN | 198.51.100.0/24 | INTERNET-SERVER | F0        | 198.51.100.10 |

---

## VLAN Plan

| VLAN ID | VLAN Name   | Assigned Devices                |
| ------: | ----------- | ------------------------------- |
|      10 | ADMIN       | ADMIN-PC                        |
|      20 | HELPDESK    | HELPDESK-PC                     |
|      30 | ENGINEERING | ENGINEERING-PC                  |
|      40 | GUEST       | GUEST-PC                        |
|      50 | SERVERS     | INTERNAL-SERVER                 |
|      99 | MGMT        | S1 and S2 management interfaces |

---

## Physical Cabling Plan

Use copper straight-through cables for the following connections.

| From Device | Port  | To Device       | Port  | Link Type           |
| ----------- | ----- | --------------- | ----- | ------------------- |
| R1-BRANCH   | G0/0  | S1-CORE         | F0/1  | 802.1Q trunk        |
| R1-BRANCH   | G0/1  | R2-ISP          | G0/0  | Routed WAN link     |
| R2-ISP      | G0/1  | INTERNET-SERVER | F0    | Routed LAN link     |
| S1-CORE     | F0/24 | S2-ACCESS       | F0/24 | 802.1Q trunk        |
| S1-CORE     | F0/2  | ADMIN-PC        | F0    | Access port VLAN 10 |
| S1-CORE     | F0/3  | HELPDESK-PC     | F0    | Access port VLAN 20 |
| S1-CORE     | F0/10 | INTERNAL-SERVER | F0    | Access port VLAN 50 |
| S2-ACCESS   | F0/2  | ENGINEERING-PC  | F0    | Access port VLAN 30 |
| S2-ACCESS   | F0/3  | GUEST-PC        | F0    | Access port VLAN 40 |

---

## Implementation Phases

## Phase 1: Add and Rename Devices

In Cisco Packet Tracer, add the following devices:

* 2 Cisco 2911 routers
* 2 Cisco 2960 switches
* 2 servers
* 4 PCs

Rename the devices as follows:

| Original Device | New Name        |
| --------------- | --------------- |
| Router0         | R1-BRANCH       |
| Router1         | R2-ISP          |
| Switch0         | S1-CORE         |
| Switch1         | S2-ACCESS       |
| Server0         | INTERNAL-SERVER |
| Server1         | INTERNET-SERVER |
| PC0             | ADMIN-PC        |
| PC1             | HELPDESK-PC     |
| PC2             | ENGINEERING-PC  |
| PC3             | GUEST-PC        |

---

## Phase 2: Cable the Network

Cable the devices according to the [Physical Cabling Plan](#physical-cabling-plan).

The most important links are:

```text
R1-BRANCH G0/0  <---- trunk ---->  S1-CORE F0/1
S1-CORE F0/24   <---- trunk ---->  S2-ACCESS F0/24
R1-BRANCH G0/1  < routed link -->  R2-ISP G0/0
```

> Important: The R1-to-R2 link is not a trunk. It is a normal routed WAN link.

---

## Phase 3: Configure VLANs on S1 and S2

The VLANs must exist on both switches.

On both **S1-CORE** and **S2-ACCESS**, create the VLANs:

```cisco
enable
configure terminal

vlan 10
name ADMIN
exit

vlan 20
name HELPDESK
exit

vlan 30
name ENGINEERING
exit

vlan 40
name GUEST
exit

vlan 50
name SERVERS
exit

vlan 99
name MGMT
exit

end
write memory
```

---

## Phase 4: Configure S1-CORE

S1 acts as the main switch connected to R1, S2, the Admin PC, Help Desk PC, and Internal Server.

```cisco
enable
configure terminal

hostname S1-CORE
no ip domain-lookup

enable secret Cisco123!

vlan 10
name ADMIN
exit

vlan 20
name HELPDESK
exit

vlan 30
name ENGINEERING
exit

vlan 40
name GUEST
exit

vlan 50
name SERVERS
exit

vlan 99
name MGMT
exit
```

### Configure Trunk to R1

```cisco
interface f0/1
description TRUNK_TO_R1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40,50,99
no shutdown
exit
```

### Configure Trunk to S2

```cisco
interface f0/24
description TRUNK_TO_S2
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40,50,99
no shutdown
exit
```

### Configure Access Ports

```cisco
interface f0/2
description ADMIN_PC
switchport mode access
switchport access vlan 10
spanning-tree portfast
no shutdown
exit

interface f0/3
description HELPDESK_PC
switchport mode access
switchport access vlan 20
spanning-tree portfast
no shutdown
exit

interface f0/10
description INTERNAL_SERVER
switchport mode access
switchport access vlan 50
spanning-tree portfast
no shutdown
exit
```

### Configure S1 Management Interface

```cisco
interface vlan 99
description S1_MANAGEMENT
ip address 192.168.99.2 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.99.1
```

### Save S1 Configuration

```cisco
end
write memory
```

---

## Phase 5: Configure S2-ACCESS

S2 connects the Engineering PC and Guest PC back to the rest of the network through the trunk to S1.

```cisco
enable
configure terminal

hostname S2-ACCESS
no ip domain-lookup

enable secret Cisco123!

vlan 10
name ADMIN
exit

vlan 20
name HELPDESK
exit

vlan 30
name ENGINEERING
exit

vlan 40
name GUEST
exit

vlan 50
name SERVERS
exit

vlan 99
name MGMT
exit
```

### Configure Trunk to S1

```cisco
interface f0/24
description TRUNK_TO_S1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40,50,99
no shutdown
exit
```

### Configure Access Ports

```cisco
interface f0/2
description ENGINEERING_PC
switchport mode access
switchport access vlan 30
spanning-tree portfast
no shutdown
exit

interface f0/3
description GUEST_PC
switchport mode access
switchport access vlan 40
spanning-tree portfast
no shutdown
exit
```

### Configure S2 Management Interface

```cisco
interface vlan 99
description S2_MANAGEMENT
ip address 192.168.99.3 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.99.1
```

### Save S2 Configuration

```cisco
end
write memory
```

---

## Phase 6: Configure Router-on-a-Stick on R1

R1 performs inter-VLAN routing using subinterfaces on `G0/0`.

The physical link is:

```text
R1-BRANCH G0/0 <---- trunk ----> S1-CORE F0/1
```

> Do not assign an IP address directly to `G0/0`. The IP addresses go on the subinterfaces.

```cisco
enable
configure terminal

hostname R1-BRANCH
no ip domain-lookup

interface g0/0
description TRUNK_TO_S1
no shutdown
exit

interface g0/0.10
description VLAN_10_ADMIN
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
ip nat inside
exit

interface g0/0.20
description VLAN_20_HELPDESK
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
ip nat inside
exit

interface g0/0.30
description VLAN_30_ENGINEERING
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
ip nat inside
exit

interface g0/0.40
description VLAN_40_GUEST
encapsulation dot1Q 40
ip address 192.168.40.1 255.255.255.0
ip nat inside
exit

interface g0/0.50
description VLAN_50_SERVERS
encapsulation dot1Q 50
ip address 192.168.50.1 255.255.255.0
ip nat inside
exit

interface g0/0.99
description VLAN_99_MANAGEMENT
encapsulation dot1Q 99
ip address 192.168.99.1 255.255.255.0
ip nat inside
exit
```

---

## Phase 7: Configure DHCP on R1

R1 provides DHCP to VLAN 10, 20, 30, 40, and 99.

VLAN 50 is reserved for the internal server, which uses a static IP address.

### Exclude Reserved IP Addresses

```cisco
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20
ip dhcp excluded-address 192.168.40.1 192.168.40.20
ip dhcp excluded-address 192.168.99.1 192.168.99.20
```

### DHCP Pool for VLAN 10

```cisco
ip dhcp pool VLAN10_ADMIN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.50.10
domain-name branch.local
exit
```

### DHCP Pool for VLAN 20

```cisco
ip dhcp pool VLAN20_HELPDESK
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 192.168.50.10
domain-name branch.local
exit
```

### DHCP Pool for VLAN 30

```cisco
ip dhcp pool VLAN30_ENGINEERING
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 192.168.50.10
domain-name branch.local
exit
```

### DHCP Pool for VLAN 40

```cisco
ip dhcp pool VLAN40_GUEST
network 192.168.40.0 255.255.255.0
default-router 192.168.40.1
dns-server 8.8.8.8
exit
```

### DHCP Pool for VLAN 99

```cisco
ip dhcp pool VLAN99_MGMT
network 192.168.99.0 255.255.255.0
default-router 192.168.99.1
dns-server 192.168.50.10
domain-name branch.local
exit
```

---

## Phase 8: Configure NAT/PAT on R1

NAT/PAT allows internal private IP addresses to reach the simulated internet.

```cisco
access-list 1 permit 192.168.0.0 0.0.255.255

ip nat inside source list 1 interface g0/1 overload
```

The `overload` keyword enables PAT, allowing multiple internal hosts to share R1's WAN IP address.

---

## Phase 9: Configure Guest VLAN ACL

The Guest VLAN should be allowed to access the internet, but blocked from internal VLANs.

```cisco
ip access-list extended GUEST-IN
remark Block Guest VLAN from accessing internal private networks
deny ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
deny ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
deny ip 192.168.40.0 0.0.0.255 192.168.30.0 0.0.0.255
deny ip 192.168.40.0 0.0.0.255 192.168.50.0 0.0.0.255
deny ip 192.168.40.0 0.0.0.255 192.168.99.0 0.0.0.255
permit ip 192.168.40.0 0.0.0.255 any
exit

interface g0/0.40
ip access-group GUEST-IN in
exit
```

---

## Phase 10: Configure R1 Default Route

R1 needs a default route toward the simulated ISP.

```cisco
interface g0/1
description WAN_TO_R2_ISP
ip address 203.0.113.2 255.255.255.252
ip nat outside
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 203.0.113.1

end
write memory
```

---

## Phase 11: Configure Simulated ISP Router R2

R2 represents a basic ISP router. It connects the branch router to the simulated internet server.

```cisco
enable
configure terminal

hostname R2-ISP
no ip domain-lookup

interface g0/0
description WAN_TO_R1_BRANCH
ip address 203.0.113.1 255.255.255.252
no shutdown
exit

interface g0/1
description INTERNET_SERVER_NETWORK
ip address 198.51.100.1 255.255.255.0
no shutdown
exit

end
write memory
```

---

## Phase 12: Configure Internal Server

Click **INTERNAL-SERVER** and go to:

```text
Desktop > IP Configuration
```

Configure the following static IP information:

| Field           | Value         |
| --------------- | ------------- |
| IP Address      | 192.168.50.10 |
| Subnet Mask     | 255.255.255.0 |
| Default Gateway | 192.168.50.1  |
| DNS Server      | 192.168.50.10 |

### Enable HTTP

Go to:

```text
Services > HTTP
```

Turn HTTP **On**.

Optional HTML page:

```html
<h1>Internal Branch Server</h1>
<p>This server is located in VLAN 50.</p>
```

### Enable DNS

Go to:

```text
Services > DNS
```

Turn DNS **On**.

Add the following DNS records:

| Name                  | Address       |
| --------------------- | ------------- |
| intranet.branch.local | 192.168.50.10 |
| server.branch.local   | 192.168.50.10 |

---

## Phase 13: Configure Simulated Internet Server

Click **INTERNET-SERVER** and go to:

```text
Desktop > IP Configuration
```

Configure the following static IP information:

| Field           | Value         |
| --------------- | ------------- |
| IP Address      | 198.51.100.10 |
| Subnet Mask     | 255.255.255.0 |
| Default Gateway | 198.51.100.1  |
| DNS Server      | 8.8.8.8       |

### Enable HTTP

Go to:

```text
Services > HTTP
```

Turn HTTP **On**.

Optional HTML page:

```html
<h1>Simulated Internet Server</h1>
<p>If you can reach this page, routing and NAT are working.</p>
```

---

## Phase 14: Configure PCs for DHCP

For each PC, go to:

```text
Desktop > IP Configuration > DHCP
```

Configure DHCP on:

* ADMIN-PC
* HELPDESK-PC
* ENGINEERING-PC
* GUEST-PC

Expected DHCP assignments:

| Device         | VLAN | Expected IP Range | Gateway      |
| -------------- | ---: | ----------------- | ------------ |
| ADMIN-PC       |   10 | 192.168.10.21+    | 192.168.10.1 |
| HELPDESK-PC    |   20 | 192.168.20.21+    | 192.168.20.1 |
| ENGINEERING-PC |   30 | 192.168.30.21+    | 192.168.30.1 |
| GUEST-PC       |   40 | 192.168.40.21+    | 192.168.40.1 |

---

# Full Device Configurations

## R1-BRANCH Full Configuration

```cisco
enable
configure terminal

hostname R1-BRANCH
no ip domain-lookup

interface g0/0
description TRUNK_TO_S1
no shutdown
exit

interface g0/0.10
description VLAN_10_ADMIN
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
ip nat inside
exit

interface g0/0.20
description VLAN_20_HELPDESK
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
ip nat inside
exit

interface g0/0.30
description VLAN_30_ENGINEERING
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
ip nat inside
exit

interface g0/0.40
description VLAN_40_GUEST
encapsulation dot1Q 40
ip address 192.168.40.1 255.255.255.0
ip nat inside
exit

interface g0/0.50
description VLAN_50_SERVERS
encapsulation dot1Q 50
ip address 192.168.50.1 255.255.255.0
ip nat inside
exit

interface g0/0.99
description VLAN_99_MANAGEMENT
encapsulation dot1Q 99
ip address 192.168.99.1 255.255.255.0
ip nat inside
exit

interface g0/1
description WAN_TO_R2_ISP
ip address 203.0.113.2 255.255.255.252
ip nat outside
no shutdown
exit

ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20
ip dhcp excluded-address 192.168.40.1 192.168.40.20
ip dhcp excluded-address 192.168.99.1 192.168.99.20

ip dhcp pool VLAN10_ADMIN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.50.10
domain-name branch.local
exit

ip dhcp pool VLAN20_HELPDESK
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 192.168.50.10
domain-name branch.local
exit

ip dhcp pool VLAN30_ENGINEERING
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 192.168.50.10
domain-name branch.local
exit

ip dhcp pool VLAN40_GUEST
network 192.168.40.0 255.255.255.0
default-router 192.168.40.1
dns-server 8.8.8.8
exit

ip dhcp pool VLAN99_MGMT
network 192.168.99.0 255.255.255.0
default-router 192.168.99.1
dns-server 192.168.50.10
domain-name branch.local
exit

ip access-list extended GUEST-IN
remark Block Guest VLAN from accessing internal private networks
deny ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
deny ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
deny ip 192.168.40.0 0.0.0.255 192.168.30.0 0.0.0.255
deny ip 192.168.40.0 0.0.0.255 192.168.50.0 0.0.0.255
deny ip 192.168.40.0 0.0.0.255 192.168.99.0 0.0.0.255
permit ip 192.168.40.0 0.0.0.255 any
exit

interface g0/0.40
ip access-group GUEST-IN in
exit

access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface g0/1 overload

ip route 0.0.0.0 0.0.0.0 203.0.113.1

end
write memory
```

## R2-ISP Full Configuration

```cisco
enable
configure terminal

hostname R2-ISP
no ip domain-lookup

interface g0/0
description WAN_TO_R1_BRANCH
ip address 203.0.113.1 255.255.255.252
no shutdown
exit

interface g0/1
description INTERNET_SERVER_NETWORK
ip address 198.51.100.1 255.255.255.0
no shutdown
exit

end
write memory
```

## S1-CORE Full Configuration

```cisco
enable
configure terminal

hostname S1-CORE
no ip domain-lookup

enable secret Cisco123!

vlan 10
name ADMIN
exit

vlan 20
name HELPDESK
exit

vlan 30
name ENGINEERING
exit

vlan 40
name GUEST
exit

vlan 50
name SERVERS
exit

vlan 99
name MGMT
exit

interface f0/1
description TRUNK_TO_R1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40,50,99
no shutdown
exit

interface f0/24
description TRUNK_TO_S2
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40,50,99
no shutdown
exit

interface f0/2
description ADMIN_PC
switchport mode access
switchport access vlan 10
spanning-tree portfast
no shutdown
exit

interface f0/3
description HELPDESK_PC
switchport mode access
switchport access vlan 20
spanning-tree portfast
no shutdown
exit

interface f0/10
description INTERNAL_SERVER
switchport mode access
switchport access vlan 50
spanning-tree portfast
no shutdown
exit

interface vlan 99
description S1_MANAGEMENT
ip address 192.168.99.2 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.99.1

end
write memory
```

## S2-ACCESS Full Configuration

```cisco
enable
configure terminal

hostname S2-ACCESS
no ip domain-lookup

enable secret Cisco123!

vlan 10
name ADMIN
exit

vlan 20
name HELPDESK
exit

vlan 30
name ENGINEERING
exit

vlan 40
name GUEST
exit

vlan 50
name SERVERS
exit

vlan 99
name MGMT
exit

interface f0/24
description TRUNK_TO_S1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40,50,99
no shutdown
exit

interface f0/2
description ENGINEERING_PC
switchport mode access
switchport access vlan 30
spanning-tree portfast
no shutdown
exit

interface f0/3
description GUEST_PC
switchport mode access
switchport access vlan 40
spanning-tree portfast
no shutdown
exit

interface vlan 99
description S2_MANAGEMENT
ip address 192.168.99.3 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.99.1

end
write memory
```

---

# Validation and Testing

## Verify VLANs

On both switches:

```cisco
show vlan brief
```

Expected S1 access ports:

| Port  | VLAN | Device          |
| ----- | ---: | --------------- |
| F0/2  |   10 | ADMIN-PC        |
| F0/3  |   20 | HELPDESK-PC     |
| F0/10 |   50 | INTERNAL-SERVER |

Expected S2 access ports:

| Port | VLAN | Device         |
| ---- | ---: | -------------- |
| F0/2 |   30 | ENGINEERING-PC |
| F0/3 |   40 | GUEST-PC       |

---

## Verify Trunks

On S1 and S2:

```cisco
show interfaces trunk
```

Expected trunk ports:

| Switch    | Trunk Port | Connected To    |
| --------- | ---------- | --------------- |
| S1-CORE   | F0/1       | R1-BRANCH G0/0  |
| S1-CORE   | F0/24      | S2-ACCESS F0/24 |
| S2-ACCESS | F0/24      | S1-CORE F0/24   |

---

## Verify R1 Interfaces

On R1:

```cisco
show ip interface brief
```

Expected interfaces:

```text
GigabitEthernet0/0       unassigned      up/up
GigabitEthernet0/0.10    192.168.10.1    up/up
GigabitEthernet0/0.20    192.168.20.1    up/up
GigabitEthernet0/0.30    192.168.30.1    up/up
GigabitEthernet0/0.40    192.168.40.1    up/up
GigabitEthernet0/0.50    192.168.50.1    up/up
GigabitEthernet0/0.99    192.168.99.1    up/up
GigabitEthernet0/1       203.0.113.2     up/up
```

---

## Verify DHCP

On R1:

```cisco
show ip dhcp binding
show ip dhcp pool
```

On each PC:

```bash
ipconfig
```

Expected DHCP results:

| PC             | Expected IP Range | Expected Gateway |
| -------------- | ----------------- | ---------------- |
| ADMIN-PC       | 192.168.10.21+    | 192.168.10.1     |
| HELPDESK-PC    | 192.168.20.21+    | 192.168.20.1     |
| ENGINEERING-PC | 192.168.30.21+    | 192.168.30.1     |
| GUEST-PC       | 192.168.40.21+    | 192.168.40.1     |

---

## Verify Inter-VLAN Routing

From ADMIN-PC:

```bash
ping 192.168.10.1
ping 192.168.20.1
ping 192.168.30.1
ping 192.168.50.1
ping 192.168.50.10
```

Expected result: successful replies.

From HELPDESK-PC:

```bash
ping 192.168.20.1
ping 192.168.50.10
```

Expected result: successful replies.

From ENGINEERING-PC:

```bash
ping 192.168.30.1
ping 192.168.50.10
```

Expected result: successful replies.

---

## Verify DNS

From ADMIN-PC, HELPDESK-PC, or ENGINEERING-PC:

```bash
ping intranet.branch.local
```

Expected result:

```text
Reply from 192.168.50.10
```

Open a browser and visit:

```text
http://intranet.branch.local
```

Expected result: The internal server webpage loads.

---

## Verify Internet Access

From ADMIN-PC, HELPDESK-PC, ENGINEERING-PC, and GUEST-PC:

```bash
ping 198.51.100.10
```

Expected result: successful replies.

Open a browser and visit:

```text
http://198.51.100.10
```

Expected result: The simulated internet server webpage loads.

---

## Verify NAT/PAT

After pinging the internet server from one or more PCs, run this on R1:

```cisco
show ip nat translations
show ip nat statistics
```

Expected result: Inside local addresses such as `192.168.10.x`, `192.168.20.x`, or `192.168.40.x` should translate through R1's outside interface IP address, `203.0.113.2`.

---

## Verify Guest VLAN Isolation

From GUEST-PC, this should work:

```bash
ping 192.168.40.1
ping 198.51.100.10
```

From GUEST-PC, this should fail:

```bash
ping 192.168.10.1
ping 192.168.20.1
ping 192.168.30.1
ping 192.168.50.10
ping 192.168.99.1
```

On R1, verify ACL hit counts:

```cisco
show access-lists
```

Expected result: The deny statements in `GUEST-IN` should show increasing match counters after failed guest pings.

---

# Troubleshooting Guide

## Issue: PC Does Not Receive DHCP Address

Check the PC's access port VLAN:

```cisco
show vlan brief
```

Check switch trunks:

```cisco
show interfaces trunk
```

Check R1 subinterfaces:

```cisco
show ip interface brief
```

Check DHCP pools:

```cisco
show ip dhcp pool
show ip dhcp binding
```

Common causes:

* PC is connected to the wrong switch port
* Access port is assigned to the wrong VLAN
* S1-to-R1 trunk is not configured
* S1-to-S2 trunk is not configured
* R1 subinterface is missing or down
* DHCP pool is missing or has incorrect network/default-router values

---

## Issue: Inter-VLAN Routing Does Not Work

On R1, verify subinterfaces:

```cisco
show ip interface brief
show running-config | section interface GigabitEthernet0/0
```

On S1, verify the trunk to R1:

```cisco
show interfaces trunk
```

Common causes:

* Missing `encapsulation dot1Q` command
* Incorrect VLAN number on the R1 subinterface
* S1 F0/1 is not trunking
* PC default gateway is incorrect
* Physical interface `G0/0` on R1 is shutdown

---

## Issue: Internet Access Does Not Work

On R1, verify the default route:

```cisco
show ip route
```

Expected default route:

```text
S* 0.0.0.0/0 [1/0] via 203.0.113.1
```

Verify NAT:

```cisco
show ip nat translations
show ip nat statistics
```

Verify R1 and R2 interfaces:

```cisco
show ip interface brief
```

Common causes:

* R1 missing default route
* R1 `G0/1` missing `ip nat outside`
* VLAN subinterfaces missing `ip nat inside`
* NAT ACL is missing or incorrect
* R2 interface to internet server is down
* Internet server gateway is incorrect

---

## Issue: Guest VLAN Can Access Internal Networks

Verify that the ACL exists:

```cisco
show access-lists
```

Verify that the ACL is applied to the Guest subinterface:

```cisco
show running-config interface g0/0.40
```

Expected line:

```cisco
ip access-group GUEST-IN in
```

Common causes:

* ACL was created but not applied
* ACL applied in the wrong direction
* ACL applied to the wrong interface
* Guest PC is not actually in VLAN 40

---

## Issue: DNS Name Does Not Resolve

Verify the PC DNS server:

```bash
ipconfig
```

Expected DNS server for internal VLANs:

```text
192.168.50.10
```

Check INTERNAL-SERVER DNS service:

```text
INTERNAL-SERVER > Services > DNS
```

Make sure DNS is turned on and has this record:

```text
intranet.branch.local -> 192.168.50.10
```

Common causes:

* DNS service is off
* DNS record is missing
* PC received incorrect DNS from DHCP
* Internal server IP or gateway is incorrect

---

# Expected Final Behavior

| Source Device  | Destination     | Expected Result | Reason                                   |
| -------------- | --------------- | --------------- | ---------------------------------------- |
| ADMIN-PC       | INTERNAL-SERVER | Allowed         | Internal VLAN can access server VLAN     |
| HELPDESK-PC    | INTERNAL-SERVER | Allowed         | Internal VLAN can access server VLAN     |
| ENGINEERING-PC | INTERNAL-SERVER | Allowed         | Internal VLAN can access server VLAN     |
| GUEST-PC       | INTERNAL-SERVER | Blocked         | Guest ACL denies internal access         |
| GUEST-PC       | INTERNET-SERVER | Allowed         | Guest ACL permits internet-bound traffic |
| ADMIN-PC       | INTERNET-SERVER | Allowed         | NAT/PAT provides outbound access         |
| HELPDESK-PC    | INTERNET-SERVER | Allowed         | NAT/PAT provides outbound access         |
| ENGINEERING-PC | INTERNET-SERVER | Allowed         | NAT/PAT provides outbound access         |
| S1-CORE        | R1 MGMT Gateway | Allowed         | Management VLAN configured               |
| S2-ACCESS      | R1 MGMT Gateway | Allowed         | Management VLAN configured               |

---

# Portfolio Summary

This Packet Tracer project demonstrates a practical enterprise branch network with segmented internal users, isolated guest access, centralized routing, DHCP services, internal DNS/HTTP hosting, and outbound internet access through NAT/PAT.

The lab simulates real-world enterprise networking concepts by separating Admin, Help Desk, Engineering, Guest, Server, and Management traffic into dedicated VLANs. R1-BRANCH performs inter-VLAN routing using 802.1Q subinterfaces while also serving DHCP leases, translating private addresses through PAT, and enforcing an ACL to prevent guest users from reaching internal systems.

---

# Interview Talking Points

## How would you explain this project?

I built a simulated enterprise branch network in Cisco Packet Tracer to practice core networking concepts. The network uses multiple VLANs to separate Admin, Help Desk, Engineering, Guest, Server, and Management traffic. I configured router-on-a-stick on a Cisco router so each VLAN had its own gateway and could route between networks where allowed.

I also configured DHCP on the router so each VLAN could automatically receive the correct IP address, gateway, and DNS settings. To simulate internet access, I added an ISP router and external server, then configured NAT/PAT on the branch router. Finally, I applied an ACL to the Guest VLAN so guests could access the internet but could not reach internal networks or servers.

## What troubleshooting steps did you use?

I validated the network layer by layer. First, I checked VLAN membership with `show vlan brief`. Then I verified trunking with `show interfaces trunk`. After that, I checked router subinterfaces using `show ip interface brief` and confirmed DHCP leases with `show ip dhcp binding`. For NAT, I generated traffic to the simulated internet server and checked `show ip nat translations`. For the Guest VLAN ACL, I tested blocked pings from the Guest PC and verified ACL hit counters with `show access-lists`.

## What did this lab teach you?

This lab reinforced how VLAN segmentation, trunking, routing, DHCP, NAT, and ACLs work together in an enterprise network. It also helped me practice a structured troubleshooting approach by checking physical connectivity, VLAN configuration, trunking, gateway configuration, DHCP, routing, NAT, and security policies in a logical order.


---

# Conclusion

This lab provides a complete foundation for understanding small enterprise network design. It combines switching, routing, addressing, DHCP, NAT, ACLs, and server services into a single end-to-end Packet Tracer project.

