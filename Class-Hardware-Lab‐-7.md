# Group Network Lab - Configuration Wiki

> **Lab Goal:** Have PCs on both of your group's internal VLANs access the public web server at `153.104.5.10`.  
> Each group sets up their own edge switch and distribution router (MLS).

---


## Official Lab Goals

- [x] Configure edge switch with appropriate VLANs
- [x] Use bootable Kali thumbdrives for PCs
- [x] Configure MLS as Distribution Router and to act as Default Gateway for your local VLANs
- ~~Configure NAT on MLS so that all internal addresses use the PUBLIC backbone address for that distribution area (PAT)~~ *(removed from requirements)*
- [x] Configure MLS with a default route to send traffic to `153.104.1.1` (border router)
- [x] Internal PCs should be able to access the public web server (`153.104.5.10`)

---

## Submission Requirements

> One submission per group is fine — **make sure to put everyone's name on it!**

- [ ] Screenshot of MLS config
- [ ] Screenshot of successful access of `153.104.5.10` webpage from **Admin PC**
- [ ] Screenshot of successful access of `153.104.5.10` webpage from **Staff PC**

---

## Network Overview

| Device | Role |
|---|---|
| Border Router | Connects backbone to public internet — `153.104.1.1` |
| Multilayer Switch (MLS) | Distribution router + default gateway for local VLANs |
| Edge Switch (2960) | Access layer — connects end PCs to VLANs |
| PCs | End hosts in Admin or Staff VLANs (booted via Kali thumbdrive) |
| Web Server | Public server at `153.104.5.10` |

**Traffic flow:** PC → Edge Switch (VLAN tagging) → MLS (inter-VLAN routing) → Border Router → Web Server

---

## VLAN & Subnet Assignments

| VLAN Name | VLAN ID | Group | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|---|
| Backbone | 1 | All | 153.104.1.0/24 | 255.255.255.0 | 153.104.1.1 (Border) |
| G1-Admin | 100 | 1 | 172.16.10.0/24 | 255.255.255.0 | 172.16.10.1 |
| G1-Staff | 110 | 1 | 172.16.11.0/24 | 255.255.255.0 | 172.16.11.1 |
| G2-Admin | 200 | 2 | 172.16.20.0/24 | 255.255.255.0 | 172.16.20.1 |
| G2-Staff | 210 | 2 | 172.16.21.0/24 | 255.255.255.0 | 172.16.21.1 |
| G3-Admin | 300 | 3 | 172.16.30.0/24 | 255.255.255.0 | 172.16.30.1 |
| G3-Staff | 310 | 3 | 172.16.31.0/24 | 255.255.255.0 | 172.16.31.1 |
| G4-Admin | 400 | 4 | 172.16.40.0/24 | 255.255.255.0 | 172.16.40.1 |
| G4-Staff | 410 | 4 | 172.16.41.0/24 | 255.255.255.0 | 172.16.41.1 |
| G5-Admin | 500 | 5 | 172.16.50.0/24 | 255.255.255.0 | 172.16.50.1 |
| G5-Staff | 510 | 5 | 172.16.51.0/24 | 255.255.255.0 | 172.16.51.1 |
| G6-Admin | 600 | 6 | 172.16.60.0/24 | 255.255.255.0 | 172.16.60.1 |
| G6-Staff | 610 | 6 | 172.16.61.0/24 | 255.255.255.0 | 172.16.61.1 |
| Public | N/A | Border | 153.104.5.0/24 | 255.255.255.0 | 153.104.5.1 (GW) / 153.104.5.10 (WWW) |

---

## Backbone IP Assignments

| Device | Backbone IP |
|---|---|
| Border Router | 153.104.1.1 |
| G1 MLS | 153.104.1.10 |
| G2 MLS | 153.104.1.20 |
| G3 MLS | 153.104.1.30 |
| G4 MLS | 153.104.1.40 |
| G5 MLS | 153.104.1.50 |
| G6 MLS | 153.104.1.60 |

---

## Edge Switch Configuration

> The edge switch (Cisco 2960) connects end-user PCs to the network. Its job is to tag traffic with the correct VLAN and trunk that traffic up to the MLS.

### Step 1 — Enter Global Configuration Mode

```
Switch> enable
Switch# configure terminal
```

`enable` — elevates from user EXEC to privileged EXEC mode.  
`configure terminal` — enters global config mode where all changes are made.

---

### Step 2 — Create VLANs

```
Switch(config)# vlan 100
Switch(config-vlan)# name G1-Admin
Switch(config-vlan)# exit

Switch(config)# vlan 110
Switch(config-vlan)# name G1-Staff
Switch(config-vlan)# exit
```

> Replace VLAN IDs and names with your group's assignments from the table above.

**Why:** VLANs must be defined on the switch before they can be assigned to ports. Naming them makes the configuration readable and easier to audit.

---

### Step 3 — Configure Access Ports for PCs

```
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 100
Switch(config-if)# no shutdown
Switch(config-if)# exit

Switch(config)# interface fastEthernet 0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 110
Switch(config-if)# no shutdown
Switch(config-if)# exit
```

**Why:** Access mode means the port belongs to exactly one VLAN. The PC plugged into fa0/1 will be treated as a member of VLAN 100 (Admin). The PC on fa0/2 will be in VLAN 110 (Staff).  
`no shutdown` — ensures the interface is active and not administratively disabled.

---

### Step 4 — Configure Trunk Port to MLS

```
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# no shutdown
Switch(config-if)# exit
```

**Why:** A trunk port carries traffic from **multiple VLANs** over a single cable using 802.1Q tagging. This uplink port connects the edge switch to the MLS so that both Admin and Staff VLAN traffic can travel across one physical link.

---

### Step 5 — Save Configuration

```
Switch# write memory
```

**Why:** Saves the running config to NVRAM so it persists after a reboot.

---

## Multilayer Switch (MLS) Configuration

> The MLS (Cisco 3650/3850) acts as the **distribution router**. It performs inter-VLAN routing, connects to the backbone, and forwards traffic toward the border router.

### Step 1 — Enter Global Configuration Mode

```
MLS> enable
MLS# configure terminal
```

---

### Step 2 — Enable IP Routing

```
MLS(config)# ip routing
```

**Why:** By default, even a multilayer switch only does Layer 2 switching. This command enables Layer 3 IP routing between VLANs and subnets. **This is the most commonly missed step** — without it, no inter-VLAN traffic or routing will work at all.

---

### Step 3 — Create VLANs on the MLS

```
MLS(config)# vlan 100
MLS(config-vlan)# name G1-Admin
MLS(config-vlan)# exit

MLS(config)# vlan 110
MLS(config-vlan)# name G1-Staff
MLS(config-vlan)# exit
```

**Why:** The MLS also needs to know about these VLANs so it can create SVIs (Layer 3 interfaces) for them.

---

### Step 4 — Create SVIs as Default Gateways for Each VLAN

```
MLS(config)# interface vlan 100
MLS(config-if)# ip address 172.16.10.1 255.255.255.0
MLS(config-if)# no shutdown
MLS(config-if)# exit

MLS(config)# interface vlan 110
MLS(config-if)# ip address 172.16.11.1 255.255.255.0
MLS(config-if)# no shutdown
MLS(config-if)# exit
```

**Why:** An SVI (Switched Virtual Interface) is a virtual Layer 3 interface for a VLAN. When PCs set their default gateway to `172.16.10.1`, their packets arrive at this virtual interface on the MLS. The MLS then routes the packet toward its destination. This is what makes the MLS act as the **default gateway** for your local VLANs.

---

### Step 5 — Configure the Backbone Uplink Port (Routed Port)

```
MLS(config)# interface gigabitEthernet 0/1
MLS(config-if)# no switchport
MLS(config-if)# ip address 153.104.1.10 255.255.255.0
MLS(config-if)# no shutdown
MLS(config-if)# exit
```

> Replace `153.104.1.10` with your group's assigned backbone IP from the table above.

**Why:** By default, all ports on a multilayer switch are Layer 2. `no switchport` converts this port to a **routed port** (Layer 3), allowing it to have an IP address. This is the physical uplink to the border router on the backbone network `153.104.1.0/24`.

---

### Step 6 — Configure Trunk Port to Edge Switch

```
MLS(config)# interface gigabitEthernet 0/2
MLS(config-if)# switchport trunk encapsulation dot1q
MLS(config-if)# switchport mode trunk
MLS(config-if)# no shutdown
MLS(config-if)# exit
```

**Why:** The MLS needs to receive VLAN-tagged traffic from the edge switch. `dot1q` specifies the IEEE 802.1Q trunking encapsulation standard. On a multilayer switch (unlike the 2960), you **must** set the encapsulation before setting the mode to trunk — otherwise the command will be rejected.

---

### Step 7 — Configure Default Route to Border Router

```
MLS(config)# ip route 0.0.0.0 0.0.0.0 153.104.1.1
```

**Why:** This tells the MLS "if you don't know where to send a packet, forward it to the border router at `153.104.1.1`." This is what allows internal PCs to reach the public web server — their traffic hits the MLS, which has no specific route to `153.104.5.0/24`, so it falls back to this default route and sends it upstream.

- `0.0.0.0 0.0.0.0` — matches **any** destination (gateway of last resort)
- `153.104.1.1` — next-hop, the border router

> **Note:** NAT/PAT was originally part of this lab but has been removed from the requirements. Traffic is routed directly without address translation.

---

### Step 8 — Save Configuration

```
MLS# write memory
```

---

### Full MLS Configuration Summary

```
ip routing

vlan 100
 name G1-Admin
vlan 110
 name G1-Staff

interface vlan 100
 ip address 172.16.10.1 255.255.255.0
 no shutdown

interface vlan 110
 ip address 172.16.11.1 255.255.255.0
 no shutdown

interface gigabitEthernet 0/1
 no switchport
 ip address 153.104.1.10 255.255.255.0
 no shutdown

interface gigabitEthernet 0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown

ip route 0.0.0.0 0.0.0.0 153.104.1.1
```

> Substitute your group's VLAN IDs, VLAN names, SVI IPs, and backbone IP as appropriate.

---

## PC / End Device Configuration

> PCs are booted using **Kali Linux thumbdrives**. Configure static IPs via network settings in the OS.

**Admin PC (e.g. VLAN 100 — Group 1):**

| Field | Value |
|---|---|
| IP Address | 172.16.10.x (e.g., 172.16.10.50) |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 172.16.10.1 |

**Staff PC (e.g. VLAN 110 — Group 1):**

| Field | Value |
|---|---|
| IP Address | 172.16.11.x (e.g., 172.16.11.50) |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 172.16.11.1 |

> Use your group's network addresses from the VLAN table. Avoid `.0` (network address) and `.255` (broadcast).

---

## Verification & Testing

Run these tests **in order**. Each step confirms a different layer of the network is working.

### 1 — Verify PC IP Configuration

```bash
ip a
# or on Windows/Packet Tracer:
ipconfig
```

Confirm IP address, subnet mask, and default gateway are correct before testing anything else.

---

### 2 — Ping the Default Gateway (MLS SVI)

```bash
ping 172.16.10.1
```

**What this tests:** Layer 2 connectivity from the PC through the edge switch to the MLS SVI.  
**If this fails:** Check VLAN access port assignment on the edge switch and that the SVI is `no shutdown` on the MLS.

---

### 3 — Ping the Backbone (Border Router)

```bash
ping 153.104.1.1
```

**What this tests:** That the MLS can route from your internal VLAN out to the backbone.  
**If this fails:** Check `ip routing` is enabled, the backbone routed port has the correct IP, and `no shutdown` is set.

---

### 4 — Ping the Web Server

```bash
ping 153.104.5.10
```

**What this tests:** Full end-to-end path — internal PC → MLS → border router → public subnet.  
**If this fails but step 3 succeeds:** Check the default route on the MLS (`ip route 0.0.0.0 0.0.0.0 153.104.1.1`).

---

### 5 — Access the Web Server in a Browser

Open a web browser on the PC and navigate to:

```
http://153.104.5.10
```

A successful page load confirms full connectivity. **This is required for submission screenshots.**

---

### Useful Show Commands

Run these on the MLS and edge switch to verify your configuration:

```
# See full routing table (confirms default route and connected networks)
MLS# show ip route

# Confirm SVI interfaces are up/up
MLS# show interfaces vlan 100
MLS# show interfaces vlan 110

# Confirm VLANs exist
MLS# show vlan brief

# Check all interface statuses
MLS# show interfaces status

# Verify trunk is up on edge switch
Switch# show interfaces trunk

# Verify VLAN-to-port assignments on edge switch
Switch# show vlan brief
```

---

## Troubleshooting Reference

| Symptom | Likely Cause | Fix |
|---|---|---|
| Can't ping default gateway | VLAN not assigned to access port, or trunk misconfigured | Check `show vlan brief` on edge switch; verify trunk link |
| Can ping GW but not backbone (`153.104.1.1`) | MLS backbone interface down, wrong IP, or still in switchport mode | Verify `no switchport`, correct IP, and `no shutdown` on uplink |
| Can ping backbone but not web server | Missing default route on MLS | Add `ip route 0.0.0.0 0.0.0.0 153.104.1.1` |
| MLS trunk command rejected | Encapsulation not set first | Run `switchport trunk encapsulation dot1q` before `switchport mode trunk` |
| Inter-VLAN routing not working at all | `ip routing` not enabled | Run `ip routing` in global config — most commonly missed step |
| SVI shows down/down | VLAN doesn't exist on MLS | Create the VLAN first with `vlan 100` before configuring the SVI |
| Config lost after reboot | Not saved to startup config | Run `write memory` after all changes |
| PC gets wrong IP / no IP | Static IP not configured, or wrong VLAN on port | Re-check PC static IP settings and edge switch port VLAN assignment |
