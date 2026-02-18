 NET-330 Lab 5-1 — Community Healthcare Facility Network
**Course:** NET-330  
**Lab:** 5-1  
**Date:** February 2026  
**Environment:** Cisco Packet Tracer

---

## Overview

In this lab I designed and built a small enterprise network for a community healthcare facility using Cisco Packet Tracer. The network uses a single distribution area design with VLANs segmenting traffic by department. The design follows the Internetworking Hierarchical Model with Border/Distribution, Core, and Edge layers.

---

## Part I — IP Address / Subnet Design

### Addressing Scheme

Base network: `10.1.0.0/8` (X = workstation number, e.g. 1)

| VLAN | Name | Network | Subnet Mask | CIDR | VLAN ID | Host Range | Default Gateway | DHCP Pool Range |
|------|------|---------|-------------|------|---------|------------|-----------------|-----------------|
| Default | Services | 10.1.0.0 | 255.255.255.0 | /24 | 1 | 10.1.0.1 – 10.1.0.254 | 10.1.0.1 | 10.1.0.100 – 10.1.0.200 |
| Clinic | Dr's & Nurses | 10.1.2.0 | 255.255.254.0 | /23 | 10 | 10.1.2.1 – 10.1.3.254 | 10.1.2.1 | 10.1.2.100 – 10.1.3.200 |
| Visitor | Patients/Guests | 10.1.4.0 | 255.255.254.0 | /23 | 20 | 10.1.4.1 – 10.1.5.254 | 10.1.4.1 | 10.1.4.100 – 10.1.5.200 |
| Office | Admin Staff | 10.1.6.0 | 255.255.254.0 | /23 | 30 | 10.1.6.1 – 10.1.7.254 | 10.1.6.1 | 10.1.6.100 – 10.1.7.200 |
| Counseling | Mental Health | 10.1.8.0 | 255.255.255.0 | /24 | 40 | 10.1.8.1 – 10.1.8.254 | 10.1.8.1 | 10.1.8.100 – 10.1.8.200 |

**Subnet sizing rationale:** A /23 provides 510 usable hosts — the smallest block that satisfies the 300-host requirement. A /24 only provides 254 which is insufficient. A /24 is used for the 150-host subnets (Services and Counseling).

---

## Part II — Network Design

### Device Inventory

| Device | Model | Layer | Role |
|--------|-------|-------|------|
| Hospital-Router | Cisco 3560 MLS | Border/Distribution | Inter-VLAN routing, border router |
| North-Core | Cisco 2960 | Core | Aggregates North Wing |
| South-Core | Cisco 2960 | Core | Aggregates South Wing + Counseling |
| DC-Core | Cisco 2960 | Core | Connects data center servers |
| North-Wing | Cisco 2960 | Edge | North Wing client access |
| South-Wing | Cisco 2960 | Edge | South Wing client access |
| Counseling-Center | Cisco 2960 | Edge | Counseling client access |
| DHCP-Server | Server-PT | Data Center | Provides DHCP for all VLANs |
| DNS-Server | Server-PT | Data Center | Provides DNS resolution |

### Topology Diagram

```
                    [Hospital-Router — 3560]
                    BORDER / DISTRIBUTION
                    /         |          \
               Gi0/1       Gi0/2        Gi0/3
                /             |              \
        [North-Core]    [South-Core]      [DC-Core]
           Gi0/2         Gi0/2  Gi0/3     Fa0/1  Fa0/2
              |             |      |        |       |
         [N-Wing]      [S-Wing] [Counsel] [DHCP] [DNS]
         Fa0/1-16      Fa0/1-16  Fa0/1-10
         |                  |         |
    Clients              Clients   Clients
    Fa0/1-6  = VLAN 10             Fa0/1-10 = VLAN 40
    Fa0/7-10 = VLAN 20
    Fa0/11-16= VLAN 30
```

### Cabling Table

| Cable | From | Port | To | Port | Type |
|-------|------|------|----|------|------|
| 1 | Hospital-Router | Gi0/1 | North-Core | Gi0/1 | Trunk |
| 2 | Hospital-Router | Gi0/2 | South-Core | Gi0/1 | Trunk |
| 3 | Hospital-Router | Gi0/3 | DC-Core | Gi0/1 | Access |
| 4 | North-Core | Gi0/2 | North-Wing | Gi0/1 | Trunk |
| 5 | South-Core | Gi0/2 | South-Wing | Gi0/1 | Trunk |
| 6 | South-Core | Gi0/3 | Counseling-Center | Gi0/1 | Trunk |
| 7 | DC-Core | Fa0/1 | DHCP-Server | Fa0 | Access |
| 8 | DC-Core | Fa0/2 | DNS-Server | Fa0 | Access |

---

## Part III — Device Configurations

### Hospital-Router (3560 Multilayer Switch)

```ios
enable
configure terminal
hostname Hospital-Router

ip routing

vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling

interface vlan 1
 ip address 10.1.0.1 255.255.255.0
 no shutdown

interface vlan 10
 ip address 10.1.2.1 255.255.254.0
 ip helper-address 10.1.0.10
 no shutdown

interface vlan 20
 ip address 10.1.4.1 255.255.254.0
 ip helper-address 10.1.0.10
 no shutdown

interface vlan 30
 ip address 10.1.6.1 255.255.254.0
 ip helper-address 10.1.0.10
 no shutdown

interface vlan 40
 ip address 10.1.8.1 255.255.255.0
 ip helper-address 10.1.0.10
 no shutdown

interface GigabitEthernet0/1
 description To-North-Core
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown

interface GigabitEthernet0/2
 description To-South-Core
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown

interface GigabitEthernet0/3
 description To-DC-Core
 switchport mode access
 switchport access vlan 1
 no shutdown

end
write memory
```

---

### North-Core (2960)

```ios
enable
configure terminal
hostname North-Core

vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling

interface GigabitEthernet0/1
 description To-Hospital-Router
 switchport mode trunk
 no shutdown

interface GigabitEthernet0/2
 description To-North-Wing
 switchport mode trunk
 no shutdown

end
write memory
```

---

### South-Core (2960)

```ios
enable
configure terminal
hostname South-Core

vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling

interface GigabitEthernet0/1
 description To-Hospital-Router
 switchport mode trunk
 no shutdown

interface GigabitEthernet0/2
 description To-South-Wing
 switchport mode trunk
 no shutdown

interface GigabitEthernet0/3
 description To-Counseling-Center
 switchport mode trunk
 no shutdown

end
write memory
```

---

### DC-Core (2960)

```ios
enable
configure terminal
hostname DC-Core

interface GigabitEthernet0/1
 description To-Hospital-Router
 switchport mode access
 no shutdown

interface FastEthernet0/1
 description To-DHCP-Server
 switchport mode access
 no shutdown

interface FastEthernet0/2
 description To-DNS-Server
 switchport mode access
 no shutdown

end
write memory
```

---

### North-Wing Edge (2960)

```ios
enable
configure terminal
hostname North-Wing

vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office

interface range FastEthernet0/1 - 6
 switchport mode access
 switchport access vlan 10
 no shutdown

interface range FastEthernet0/7 - 10
 switchport mode access
 switchport access vlan 20
 no shutdown

interface range FastEthernet0/11 - 16
 switchport mode access
 switchport access vlan 30
 no shutdown

interface GigabitEthernet0/1
 description To-North-Core
 switchport mode trunk
 no shutdown

end
write memory
```

---

### South-Wing Edge (2960)

```ios
enable
configure terminal
hostname South-Wing

vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office

interface range FastEthernet0/1 - 6
 switchport mode access
 switchport access vlan 10
 no shutdown

interface range FastEthernet0/7 - 10
 switchport mode access
 switchport access vlan 20
 no shutdown

interface range FastEthernet0/11 - 16
 switchport mode access
 switchport access vlan 30
 no shutdown

interface GigabitEthernet0/1
 description To-South-Core
 switchport mode trunk
 no shutdown

end
write memory
```

---

### Counseling-Center Edge (2960)

```ios
enable
configure terminal
hostname Counseling-Center

vlan 40
 name Counseling

interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 40
 no shutdown

interface GigabitEthernet0/1
 description To-South-Core
 switchport mode trunk
 no shutdown

end
write memory
```

---

### DHCP Server Configuration

**Static IP Settings (Desktop > IP Configuration):**

| Field | Value |
|-------|-------|
| IP Address | 10.1.0.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.1.0.1 |
| DNS Server | 10.1.0.20 |

**DHCP Pools (Services > DHCP):**

| Pool Name | Default Gateway | DNS Server | Start IP | Subnet Mask | Max Users |
|-----------|----------------|------------|----------|-------------|-----------|
| Clinic | 10.1.2.1 | 10.1.0.20 | 10.1.2.100 | 255.255.254.0 | 310 |
| Visitor | 10.1.4.1 | 10.1.0.20 | 10.1.4.100 | 255.255.254.0 | 310 |
| Office | 10.1.6.1 | 10.1.0.20 | 10.1.6.100 | 255.255.254.0 | 310 |
| Counseling | 10.1.8.1 | 10.1.0.20 | 10.1.8.100 | 255.255.255.0 | 100 |

---

### DNS Server Configuration

**Static IP Settings (Desktop > IP Configuration):**

| Field | Value |
|-------|-------|
| IP Address | 10.1.0.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.1.0.1 |

**DNS Records (Services > DNS):**

| Name | Type | Address |
|------|------|---------|
| dhcp.one.com | A Record | 10.1.0.10 |
| ns.one.com | A Record | 10.1.0.20 |

---

## Part IV — Verification

### Verification Commands Used

```ios
show ip interface brief           -- verify VLAN SVIs are up
show interfaces trunk             -- verify trunk ports and allowed VLANs
show vlan brief                   -- verify VLANs exist on switch
show interfaces status            -- check which ports are connected
show running-config | section Vlan40  -- verify helper address
ping 10.1.0.10                    -- verify router can reach DHCP server
show mac address-table            -- verify clients on correct ports/VLANs
```

### Client DNS Verification (PC Command Prompt)

```
nslookup dhcp.one.com
nslookup ns.one.com
ping 10.1.2.100
```

---

## Part V — Issues Encountered and Fixes

### Issue 1 — VLAN 1 Down on Hospital-Router
**Problem:** VLAN 1 interface was down by default on the 3560.  
**Fix:** Used `no shutdown` under `interface vlan 1`. This is required on the 3560 unlike a regular router.

---

### Issue 2 — 3560 Trunk Encapsulation Error
**Problem:** `switchport mode trunk` failed with an error.  
**Fix:** On a 3560, you must run `switchport trunk encapsulation dot1q` before `switchport mode trunk`. Regular 2960 switches do not require this command.

---

### Issue 3 — VLAN Interfaces Missing on Hospital-Router
**Problem:** `show ip interface brief` showed only physical interfaces — no Vlan1, Vlan10, etc.  
**Symptom:** All physical ports showed up/up but no SVIs were present.  
**Fix:** The SVI configuration had not been applied. Re-entered all `interface vlan X` configurations with IP addresses and `no shutdown` commands.

---

### Issue 4 — Counseling DHCP Failing (APIPA Address 169.254.x.x)
**Problem:** Counseling PC received a 169.254.x.x APIPA address instead of a DHCP address from the 10.1.8.0 pool.  
**Troubleshooting steps taken:**
1. Verified Counseling-Center switch had VLAN 40 and trunk configured — OK
2. Verified South-Core trunk to Counseling-Center — appeared OK
3. Verified Hospital-Router had Vlan40 SVI up/up — OK
4. Verified DHCP pool existed on server — OK
5. Verified router could ping DHCP server — OK

**Root Cause Found:** South-Core's Fa0/1 port still had a restricted trunk from the previous lab (`switchport trunk allowed vlan 100,110,130`). This was silently dropping all VLAN 40 traffic even though `show interfaces trunk` showed the port as trunking.

**Fix:**
```ios
interface FastEthernet0/1
 switchport trunk allowed vlan all
```

**Also Fixed:** The `ip helper-address 10.1.0.10` was missing from `interface vlan 40` on the router. Added it to ensure DHCP broadcast forwarding.

---

### Issue 5 — DNS Timeout on First nslookup
**Problem:** `nslookup ns.one.com` timed out on the first attempt.  
**Cause:** Packet Tracer simulation delay — not a real configuration error.  
**Fix:** Ran the nslookup again and it resolved correctly on the second attempt. Both A records resolved successfully.

---

## Key Lessons Learned

**On the 3560 Multilayer Switch:**
- `ip routing` must be explicitly enabled — it does not route by default
- `interface vlan 1` requires `no shutdown` — it is administratively down by default
- `switchport trunk encapsulation dot1q` must come before `switchport mode trunk`

**On DHCP across VLANs:**
- `ip helper-address` on each VLAN SVI is essential — without it DHCP broadcasts never reach the server on a different subnet
- Always verify helper with `show running-config | section VlanX`

**On Trunk Troubleshooting:**
- Always check `switchport trunk allowed vlan` — leftover configs from previous labs can silently block VLANs even when the port shows as trunking
- `show interfaces trunk` shows allowed VLANs — check the "allowed and active" column carefully

**On Packet Tracer:**
- VLAN interfaces (SVIs) appear at the bottom of `show ip interface brief` — always scroll past the physical ports
- Use `| include Vlan` to filter output
- DNS and DHCP may require toggling Static/DHCP on the client to force a new request

---

## Quick Reference — Common Fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| VLAN 1 down on 3560 | Default behavior | `interface vlan 1` → `no shutdown` |
| Trunk won't configure on 3560 | Encapsulation not set | `switchport trunk encapsulation dot1q` first |
| DHCP not working across VLANs | Missing helper | `ip helper-address 10.1.0.10` on each VLAN SVI |
| VLAN traffic silently blocked | Old trunk restriction | `switchport trunk allowed vlan all` |
| No VLAN SVIs in show ip interface brief | Config not applied | Re-enter `interface vlan X` with IP and `no shutdown` |
| PC gets 169.254.x.x | DHCP failure | Check helper, pool, and trunk allowed VLANs |
| DNS timeout | PT delay | Run nslookup again |
| ip routing not working | Not enabled | `ip routing` on the 3560 |
