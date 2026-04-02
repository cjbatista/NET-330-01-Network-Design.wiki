# Tech Journal — Lab 9-2: Build-a-Network BGP Challenge
 
## Overview
This lab extended the Foster 202 Co. network from Lab 1 by implementing BGP (Border Gateway Protocol) to connect the internal OSPF network to external ISPs, a Partner Company, and a Customer Company. OSPF handles internal routing within Foster 202 Co. while BGP handles all external routing between autonomous systems.
 
---
 
## Network Topology & AS Numbers
 
| Device | AS | Role |
|---|---|---|
| Foster 202 Co. (BTV-Router) | 3033 | Edge router connecting internal to ISP |
| Vermont-ISP | 1010 | Upstream ISP connecting Foster 202 to internet |
| Pacific-ISP | 2054 | Transit ISP connecting all external parties |
| Partner Co. | 34908 | Partner network |
| Customer Co. | 5132 | Customer network |
 
---
 
## BGP Key Concepts
 
**BGP vs OSPF:**
- OSPF is used *inside* an organization (interior gateway protocol)
- BGP is used *between* organizations/ISPs (exterior gateway protocol)
- Each organization has a unique AS (Autonomous System) number
- BGP peers must be explicitly defined — it does not auto-discover neighbors like OSPF
 
**BGP Configuration has 3 main steps:**
1. Define the BGP instance with your AS number
2. Define your neighbors (peers) and their AS numbers
3. Advertise your networks
 
---
 
## Full Configuration — All Devices
 
### BTV-Router (AS 3033)
 
```
configure terminal
interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router ospf 1
 default-information originate
exit
router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
end
```
 
> `redistribute ospf 1` — advertises all internal OSPF routes (172.16.x.x) into BGP so external networks know how to reach Foster 202 Co.
>
> `default-information originate` — pushes the default route down to MTL-Router via OSPF so it knows to send traffic to the ISP
 
---
 
### Vermont-ISP (AS 1010)
 
```
configure terminal
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
exit
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
exit
router bgp 1010
 neighbor 192.168.1.2 remote-as 2054
 neighbor 192.168.2.2 remote-as 3033
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
end
```
 
---
 
### Pacific-ISP (AS 2054)
 
```
configure terminal
interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown
exit
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.252
 no shutdown
exit
interface Serial0/1/0
 ip address 192.168.4.1 255.255.255.252
 no shutdown
exit
router bgp 2054
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
end
```
 
---
 
### Partner Co. (AS 34908)
 
```
configure terminal
interface FastEthernet0/0
 ip address 192.168.3.2 255.255.255.252
 no shutdown
exit
interface FastEthernet0/1
 ip address 10.15.6.1 255.255.255.0
 no shutdown
exit
router bgp 34908
 neighbor 192.168.3.1 remote-as 2054
 network 192.168.3.0 mask 255.255.255.252
 network 10.15.6.0 mask 255.255.255.0
end
```
 
---
 
### Customer Co. (AS 5132)
 
```
configure terminal
interface Serial0/1/0
 ip address 192.168.4.2 255.255.255.252
 no shutdown
exit
interface FastEthernet0/1
 ip address 10.200.24.1 255.255.255.0
 no shutdown
exit
router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 192.168.4.0 mask 255.255.255.252
 network 10.200.24.0 mask 255.255.255.0
end
```
 
---
 
## Problems Encountered & How They Were Fixed
 
### Problem 1: Serial interface name wrong
**What happened:** Used `Serial0/0/0` but the router had `Serial0/1/0`
 
**Fix:** Always run `show ip interface brief` first on every router before configuring to confirm exact interface names. Never assume the interface name.
 
---
 
### Problem 2: Commands typed outside of configure terminal
**What happened:** After exiting an interface, typed `router ospf` at the `Router#` prompt instead of `Router(config)#` — caused "Invalid input detected" errors
 
**Fix:** Watch the prompt carefully:
- `Router#` = privileged mode, type `configure terminal` first
- `Router(config)#` = global config, safe to configure routing
- `Router(config-if)#` = interface mode
 
---
 
### Problem 3: VLANs configured on the wrong device
**What happened:** Accidentally configured VLANs and `ip routing` on BTV-Router instead of the 3550 multilayer switch
 
**Fix:** Always check the title bar of the CLI window to confirm which device you are on. Had to use `no interface VlanX` and `no ip routing` to clean up BTV-Router.
 
---
 
### Problem 4: 3550 switch rejecting vlan commands in global config
**What happened:** `vlan 5` under `configure terminal` gave "Invalid input" errors
 
**Fix:** The 3550 in Packet Tracer requires VLANs to be created in VLAN database mode:
 
```
enable
vlan database
vlan 5
vlan 6
vlan 10
exit
```
 
---
 
### Problem 5: Customer Co. IP assigned to wrong interface
**What happened:** Assigned `192.168.4.2` to `FastEthernet0/0` but the cable to Pacific-ISP was a Serial link. BGP stayed Idle with 0 messages exchanged.
 
**Fix:** Removed the IP from Fa0/0, moved it to `Serial0/1/0` which was the actual connected interface. BGP came up immediately after.
 
```
interface FastEthernet0/0
 no ip address
 shutdown
exit
interface Serial0/1/0
 ip address 192.168.4.2 255.255.255.252
 no shutdown
exit
```
 
---
 
### Problem 6: Missing cable between Customer Co. router and switch
**What happened:** Customer PC could not ping anything. The LAN interface (Fa0/1) on Customer Co. router was down. Red triangles visible in the topology.
 
**Fix:** In Packet Tracer, used the Copper Straight-Through cable tool to connect Customer Co. router Fa0/1 to Customer Switch Fa0/1. Link came up and pings succeeded immediately.
 
---
 
## Useful Verification Commands
 
```
! Check all interface IPs and status
show ip interface brief
 
! Check full routing table (look for B = BGP routes)
show ip route
 
! Check BGP neighbor status and message counts
show ip bgp summary
 
! Check OSPF neighbors
show ip ospf neighbor
 
! Check what networks BGP knows about
show ip bgp
```
 
---
 
## Key Takeaways
 
- Always run `show ip interface brief` before configuring any router to confirm interface names