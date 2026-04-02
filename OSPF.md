# OSPF Authentication Configuration
 
## Overview
 
| Setting | Value |
|---|---|
| Authentication Method | MD5 (Message Digest 5) |
| Key Number | 1 |
| Password | Cisco123 |
| OSPF Process | 1 |
| Area | 0 |
 
---
 
## Router Configurations
 
### Border-Router1
 
```
interface GigabitEthernet0/0
 ip address 10.13.1.1 255.255.255.248
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Cisco123
 no shutdown
 
router ospf 1
 area 0 authentication message-digest
 network 10.13.1.0 0.0.0.7 area 0
```
 
---
 
### East-Router2
 
```
interface GigabitEthernet0/0
 ip address 10.13.1.21 255.255.255.252
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Cisco123
 no shutdown
 
interface GigabitEthernet0/1
 ip address 10.13.20.1 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Cisco123
 no shutdown
 
router ospf 1
 area 0 authentication message-digest
 network 10.13.1.20 0.0.0.3 area 0
 network 10.13.20.0 0.0.0.255 area 0
```
 
---
 
### DataCenter-Router3
 
```
interface GigabitEthernet0/0
 ip address 10.13.1.22 255.255.255.252
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Cisco123
 no shutdown
 
interface GigabitEthernet0/1
 ip address 10.13.1.33 255.255.255.252
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Cisco123
 no shutdown
 
interface GigabitEthernet0/2
 ip address 10.13.1.2 255.255.255.248
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Cisco123
 no shutdown
 
router ospf 1
 area 0 authentication message-digest
 network 10.13.1.0 0.0.0.7 area 0
 network 10.13.1.20 0.0.0.3 area 0
 network 10.13.1.32 0.0.0.3 area 0
```
 
---
 
### West-Router4
 
```
interface GigabitEthernet0/0
 ip address 10.13.1.34 255.255.255.252
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Cisco123
 no shutdown
 
interface GigabitEthernet0/1
 ip address 10.13.40.1 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Cisco123
 no shutdown
 
router ospf 1
 area 0 authentication message-digest
 network 10.13.1.32 0.0.0.3 area 0
 network 10.13.40.0 0.0.0.255 area 0
```
 
---
 
## Key Notes
 
- `ip ospf authentication message-digest` — enables MD5 authentication on the interface
- `ip ospf message-digest-key 1 md5 Cisco123` — sets the MD5 key; **must match on both ends of every link**
- `area 0 authentication message-digest` — enforces MD5 for all interfaces in Area 0
- If keys don't match between neighbors, OSPF adjacency will **not** form
 
---
 
## Troubleshooting Notes
 
### Problem 1 — Wrong interface-to-neighbor mapping on DataCenter-Router3
Initially assumed the interface order (Gig0/0, 0/1, 0/2) matched the neighbor order (Border, East, West), but that was incorrect. OSPF neighbors were not forming because IPs were assigned to the wrong interfaces.
 
**Fix:** Ran `show cdp neighbors` on DataCenter-Router3 which revealed the actual physical connections:
 
| Interface | Connected To |
|---|---|
| Gig0/0 | East-Router2 |
| Gig0/1 | West-Router4 |
| Gig0/2 | Border-Router1 |
 
Reassigned IP addresses on each interface to match the actual cable connections.
 
---
 
### Problem 2 — "Key 1 already exists" warnings
The Packet Tracer starter file had a pre-existing MD5 key already configured on each router's interfaces. This caused a conflict since the old key's password was unknown and didn't match `Cisco123`.
 
**Fix:** Ran `no ip ospf message-digest-key 1` on every interface first to clear the old key, then re-applied the correct one.
 
---
 
### Problem 3 — IP addresses wiped after clearing keys
After clearing the old keys on DataCenter-Router3, Gig0/0 and Gig0/1 unexpectedly lost their IP addresses (showed `no ip address` in `show run`), breaking OSPF adjacency again.
 
**Fix:** Re-entered the IP addresses on those two interfaces followed by `no shutdown`.
 
---
 
### Lesson Learned
> Always run `show cdp neighbors` first on multi-interface routers to confirm which physical port connects to which neighbor before assigning IPs. Also run `show run | section interface` to check for pre-existing conflicting configuration in starter files.
 
