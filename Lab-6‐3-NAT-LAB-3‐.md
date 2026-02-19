# NAT Configuration - PAT & Static NAT Lab Documentation

## Overview
This lab covers two types of NAT configuration on a Cisco router using Packet Tracer:
- **PAT (Port Address Translation)** - Allows multiple private IP devices to share one public IP
- **Static NAT** - Maps a single private IP to a fixed public IP so outside users can reach an internal server

---

## Lab Topology Summary

| Network | Purpose |
|---|---|
| 153.104.18.0/24 | Burlington Telecom (BT) Server Network |
| 219.93.144.0/24 | CC-BT Public Link |
| 192.168.100.0/24 | CC Backbone (internal) |
| 192.168.3.0/24 | Foster Network |
| 192.168.1.0/24 | Skiff Network |
| 192.168.7.0/24 | Ireland Data Center (IDC) |

---

## IP Addressing

### Routers

| Device | Interface | IP Address |
|---|---|---|
| BT Router | Fa0/0 | 219.93.144.1/24 |
| BT Router | Fa0/1 | 153.104.18.1/24 |
| CC Border Router | Fa0/1 (outside) | 219.93.144.2/24 |
| CC Border Router | Fa0/0 (inside) | 192.168.100.1/24 |
| Foster Dist Router | Gig0/0 | 192.168.100.2/24 |
| Foster Dist Router | Gig0/1 | 192.168.3.1/24 |
| Skiff Dist Router | Gig0/0 | 192.168.100.3/24 |
| Skiff Dist Router | Gig0/1 | 192.168.1.1/24 |
| Ireland DC Router | Gig0/0 | 192.168.100.4/24 |
| Ireland DC Router | Gig0/1 | 192.168.7.1/24 |

### PCs and Servers

| Device | IP | Gateway |
|---|---|---|
| Burlington Telecom Server | 153.104.18.2/24 | 153.104.18.1 |
| Foster PC1 | 192.168.3.2/24 | 192.168.3.1 |
| Foster PC2 | 192.168.3.3/24 | 192.168.3.1 |
| Skiff PC1 | 192.168.1.2/24 | 192.168.1.1 |
| Skiff PC2 | 192.168.1.3/24 | 192.168.1.1 |
| Internal SRV | 192.168.7.2/24 | 192.168.7.1 |
| Pub Web SRV | 192.168.7.3/24 | 192.168.7.1 |

---

## Step 1 - Configure Router Interfaces

For each router go to CLI and configure each interface:

```
enable
configure terminal
interface [interface name]
ip address [ip] [subnet mask]
no shutdown
exit
```

> **Note:** Always use `no shutdown` - interfaces are administratively down by default.

---

## Step 2 - Configure Routing

### CC Border Router (needs routes to all internal networks + default route out)
```
ip route 0.0.0.0 0.0.0.0 219.93.144.1
ip route 192.168.3.0 255.255.255.0 192.168.100.2
ip route 192.168.1.0 255.255.255.0 192.168.100.3
ip route 192.168.7.0 255.255.255.0 192.168.100.4
```

### Foster, Skiff, Ireland DC Routers (each just needs default route to CC Border)
```
ip route 0.0.0.0 0.0.0.0 192.168.100.1
```

---

## Step 3 - Configure PAT on CC Border Router

PAT lets Foster and Skiff PCs (private IPs) share one public IP to reach the internet.

### 3a. Mark Inside and Outside Interfaces
```
interface fa0/0
ip nat inside
exit

interface fa0/1
ip nat outside
exit
```
> **Inside** = private network side | **Outside** = internet/public side

### 3b. Create Access List for Both Private Networks
```
access-list 1 permit 192.168.3.0 0.0.0.255
access-list 1 permit 192.168.1.0 0.0.0.255
```
> `0.0.0.255` is a **wildcard mask** (inverse of subnet mask) meaning "any address in this /24 network"
> You can add as many `access-list 1 permit` lines as you need for additional networks

### 3c. Apply PAT Using the Outside Interface
```
ip nat inside source list 1 interface fastethernet0/1 overload
```
> **`overload`** is the keyword that enables PAT — it allows many devices to share one IP using unique port numbers to track each session (up to ~64,000 simultaneous connections)
> Using `interface fastethernet0/1` instead of a pool means the router uses its own outside IP — this avoids routing issues where return traffic can't find a pool address

---

## Step 4 - Configure Static NAT on CC Border Router

Static NAT maps the Pub Web Server's private IP to a fixed public IP so outside users can reach it.

```
ip nat inside source static 192.168.7.3 219.93.144.3
```
> This permanently maps private `192.168.7.3` to public `219.93.144.3`
> No overload needed — this is a one-to-one mapping

---

## Verification Commands

### Check NAT Table
```
show ip nat translations
```
You should see:
- **PAT entries** with port numbers (`:1024`, `:1025` etc.) for Foster/Skiff PCs
- **Static NAT entry** with no port numbers for Pub Web SRV

Example output:
```
Pro  Inside global        Inside local       Outside local      Outside global
icmp 219.93.144.2:2       192.168.1.2:2      153.104.18.2:2     153.104.18.2:2
---  219.93.144.3         192.168.7.3        ---                ---
```

### Check Interface Status
```
show ip interface brief
```

### Check Routing Table
```
show ip route
```

---

## Common Mistakes & Fixes

| Mistake | Symptom | Fix |
|---|---|---|
| Forgot `no shutdown` on interface | Interface stays down | Go back into interface and run `no shutdown` |
| Put gateway IP in DNS field on PC | Can't reach outside networks | PC → Desktop → IP Config → move IP to Default Gateway field |
| Used NAT pool IP not assigned to interface | Ping works 1/5 times | Use `interface [outside int] overload` instead of a named pool |
| Wrong wildcard mask in access-list | Some PCs can't get translated | Wildcard is inverse of subnet mask — /24 = `0.0.0.255` |
| Missing route on CC Border to internal network | Can't ping internal servers | Add `ip route [network] [mask] [next hop]` for each subnet |

---

## Key Concepts

**PAT vs NAT**
- Regular NAT = one private IP maps to one public IP (1:1)
- PAT = many private IPs share one public IP using port numbers to tell connections apart (many:1)

**Why use `interface overload` instead of a pool?**
- A named pool IP must be reachable by outside routers
- Using the actual outside interface IP guarantees return traffic can always find its way back

**Static NAT use case**
- When you have an internal server that outside users need to reach
- The server keeps its private IP internally but appears as a public IP to the outside world
