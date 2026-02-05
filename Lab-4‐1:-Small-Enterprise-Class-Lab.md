The network consists of three distribution areas, each with:
- 1 Multilayer Switch (MLS) - Layer 3 routing
- 2 Edge Switches (Cisco 2960) - Layer 2 access
- Separate VLANs for Clinic and Admin functions

| Area | Clinic VLAN | Admin VLAN | MLS Hostname |
|------|-------------|------------|--------------|
| **West** | VLAN 100 | VLAN 110 | West-MLS |
| **Central** | VLAN 200 | VLAN 210 | Central-MLS |
| **East** | VLAN 300 | VLAN 310 | East-MLS |

**Backbone:** VLAN 50 (connects all three MLS devices)

### IP Addressing Scheme

| Network | Subnet | Default Gateway | VLAN |
|---------|--------|----------------|------|
| **West Clinic** | 192.168.10.0/24 | 192.168.10.1 | 100 |
| **West Admin** | 192.168.11.0/24 | 192.168.11.1 | 110 |
| **Central Clinic** | 192.168.20.0/24 | 192.168.20.1 | 200 |
| **Central Admin** | 192.168.21.0/24 | 192.168.21.1 | 210 |
| **East Clinic** | 192.168.30.0/24 | 192.168.30.1 | 300 |
| **East Admin** | 192.168.31.0/24 | 192.168.31.1 | 310 |
| **Backbone** | 192.168.50.0/24 | - | 50 |

**Backbone IP Assignments:**
- West-MLS: 192.168.50.1
- Central-MLS: 192.168.50.2
- East-MLS: 192.168.50.3

## Prerequisites

**Hardware:**
- 3x Cisco Multilayer Switches (3560 or higher)
- 6x Cisco 2960 Switches
- End devices (PCs/workstations)
- Appropriate cabling (straight-through and crossover as needed)

**Knowledge:**
- Basic Cisco IOS commands
- VLAN concepts
- IP addressing and subnetting
- Trunk configuration
- Static routing

## Configuration Guide

### West Distribution Area

#### West-MLS Configuration

```cisco
enable
configure terminal
hostname West-MLS

! Enable Layer 3 routing
ip routing

! Create VLANs
vlan 100
 name West_Clinic
exit
vlan 110
 name West_Admin
exit
vlan 50
 name Backbone
exit

! Configure VLAN interfaces (SVIs)
interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface vlan 110
 ip address 192.168.11.1 255.255.255.0
 no shutdown
exit

interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
exit

! Configure trunk ports to edge switches
interface gi1/0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

interface gi1/0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

! Configure trunk ports to other MLS devices
interface gi1/0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

interface gi1/0/4
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

! Configure static routes to other sites
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3

end
copy run start
```

#### North-West-Wing-SW Configuration

```cisco
enable
configure terminal
hostname North-West-Wing-SW

! Create VLANs
vlan 100
 name West_Clinic
exit
vlan 110
 name West_Admin
exit

! Configure access ports for Clinic VLAN
interface range fa0/1-10
 switchport mode access
 switchport access vlan 100
exit

! Configure access ports for Admin VLAN
interface range fa0/11-20
 switchport mode access
 switchport access vlan 110
exit

! Configure uplink trunk to MLS
interface gi0/1
 switchport mode trunk
exit

end
copy run start
```

#### South-West-Wing-SW Configuration

```cisco
enable
configure terminal
hostname South-West-Wing-SW

! Create VLANs
vlan 100
 name West_Clinic
exit
vlan 110
 name West_Admin
exit

! Configure access ports for Clinic VLAN
interface range fa0/1-10
 switchport mode access
 switchport access vlan 100
exit

! Configure access ports for Admin VLAN
interface range fa0/11-20
 switchport mode access
 switchport access vlan 110
exit

! Configure uplink trunk to MLS
interface gi0/1
 switchport mode trunk
exit

end
copy run start
```

### Central Distribution Area

#### Central-MLS Configuration

```cisco
enable
configure terminal
hostname Central-MLS

! Enable Layer 3 routing
ip routing

! Create VLANs
vlan 200
 name Central_Clinic
exit
vlan 210
 name Central_Admin
exit
vlan 50
 name Backbone
exit

! Configure VLAN interfaces (SVIs)
interface vlan 200
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit

interface vlan 210
 ip address 192.168.21.1 255.255.255.0
 no shutdown
exit

interface vlan 50
 ip address 192.168.50.2 255.255.255.0
 no shutdown
exit

! Configure trunk ports to edge switches
interface gi1/0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

interface gi1/0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

! Configure trunk ports to other MLS devices
interface gi1/0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

interface gi1/0/4
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

! Configure static routes to other sites
ip route 192.168.10.0 255.255.255.0 192.168.50.1
ip route 192.168.11.0 255.255.255.0 192.168.50.1
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3

end
copy run start
```

#### North-Central-Wing-SW Configuration

```cisco
enable
configure terminal
hostname North-Central-Wing-SW

! Create VLANs
vlan 200
 name Central_Clinic
exit
vlan 210
 name Central_Admin
exit

! Configure access ports for Clinic VLAN
interface range fa0/1-10
 switchport mode access
 switchport access vlan 200
exit

! Configure access ports for Admin VLAN
interface range fa0/11-20
 switchport mode access
 switchport access vlan 210
exit

! Configure uplink trunk to MLS
interface gi0/1
 switchport mode trunk
exit

end
copy run start
```

#### South-Central-Wing-SW Configuration

```cisco
enable
configure terminal
hostname South-Central-Wing-SW

! Create VLANs
vlan 200
 name Central_Clinic
exit
vlan 210
 name Central_Admin
exit

! Configure access ports for Clinic VLAN
interface range fa0/1-10
 switchport mode access
 switchport access vlan 200
exit

! Configure access ports for Admin VLAN
interface range fa0/11-20
 switchport mode access
 switchport access vlan 210
exit

! Configure uplink trunk to MLS
interface gi0/1
 switchport mode trunk
exit

end
copy run start
```

### East Distribution Area

#### East-MLS Configuration

```cisco
enable
configure terminal
hostname East-MLS

! Enable Layer 3 routing
ip routing

! Create VLANs
vlan 300
 name East_Clinic
exit
vlan 310
 name East_Admin
exit
vlan 50
 name Backbone
exit

! Configure VLAN interfaces (SVIs)
interface vlan 300
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit

interface vlan 310
 ip address 192.168.31.1 255.255.255.0
 no shutdown
exit

interface vlan 50
 ip address 192.168.50.3 255.255.255.0
 no shutdown
exit

! Configure trunk ports to edge switches
interface gi1/0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

interface gi1/0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

! Configure trunk ports to other MLS devices
interface gi1/0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

interface gi1/0/4
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

! Configure static routes to other sites
ip route 192.168.10.0 255.255.255.0 192.168.50.1
ip route 192.168.11.0 255.255.255.0 192.168.50.1
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2

end
copy run start
```

#### North-East-Wing-SW Configuration

```cisco
enable
configure terminal
hostname North-East-Wing-SW

! Create VLANs
vlan 300
 name East_Clinic
exit
vlan 310
 name East_Admin
exit

! Configure access ports for Clinic VLAN
interface range fa0/1-10
 switchport mode access
 switchport access vlan 300
exit

! Configure access ports for Admin VLAN
interface range fa0/11-20
 switchport mode access
 switchport access vlan 310
exit

! Configure uplink trunk to MLS
interface gi0/1
 switchport mode trunk
exit

end
copy run start
```

#### South-East-Wing-SW Configuration

```cisco
enable
configure terminal
hostname South-East-Wing-SW

! Create VLANs
vlan 300
 name East_Clinic
exit
vlan 310
 name East_Admin
exit

! Configure access ports for Clinic VLAN
interface range fa0/1-10
 switchport mode access
 switchport access vlan 300
exit

! Configure access ports for Admin VLAN
interface range fa0/11-20
 switchport mode access
 switchport access vlan 310
exit

! Configure uplink trunk to MLS
interface gi0/1
 switchport mode trunk
exit

end
copy run start
```

## End Device Configuration

Configure PCs via GUI with the following settings:

### West Area
- **West Clinic PC**
  - IP Address: 192.168.10.10
  - Subnet Mask: 255.255.255.0
  - Default Gateway: 192.168.10.1
  
- **West Admin PC**
  - IP Address: 192.168.11.10
  - Subnet Mask: 255.255.255.0
  - Default Gateway: 192.168.11.1

### Central Area
- **Central Clinic PC**
  - IP Address: 192.168.20.10
  - Subnet Mask: 255.255.255.0
  - Default Gateway: 192.168.20.1
  
- **Central Admin PC**
  - IP Address: 192.168.21.10
  - Subnet Mask: 255.255.255.0
  - Default Gateway: 192.168.21.1

### East Area
- **East Clinic PC**
  - IP Address: 192.168.30.10
  - Subnet Mask: 255.255.255.0
  - Default Gateway: 192.168.30.1
  
- **East Admin PC**
  - IP Address: 192.168.31.10
  - Subnet Mask: 255.255.255.0
  - Default Gateway: 192.168.31.1

## Verification & Testing

### Verification Commands

```cisco
! Display VLAN summary and port assignments
show vlan brief

! Display trunk port status and allowed VLANs
show interfaces trunk

! Display interface IP addresses and status
show ip interface brief

! Display only VLAN interfaces
show ip interface brief | include Vlan

! Display routing table
show ip route

! Display running configuration
show run
```

### Testing Connectivity

#### Inter-VLAN Routing Test (within same site)
```
ping 192.168.11.10    # From West Clinic PC to West Admin PC
```

#### Inter-Site Routing Test
```
ping 192.168.20.10    # From West site to Central site
ping 192.168.30.10    # From West site to East site
```

### Expected Results
✅ Successful pings between VLANs within same distribution area (inter-VLAN routing)  
✅ Successful pings between different distribution areas (inter-site routing)  
✅ All trunk ports showing correct VLAN configuration  
✅ All VLAN interfaces showing "up/up" status  
✅ Routing tables showing all remote networks via backbone

## Troubleshooting

### Common Issues and Solutions

#### 1. VLAN Interfaces Showing "up/down" Status

**Cause:** No active ports assigned to VLAN yet

**Resolution:** This is normal until edge switches are configured and connected. Status changes to "up/up" once devices are connected to access ports in that VLAN.

**Verification:**
```cisco
show ip interface brief | include Vlan
```

#### 2. Trunk Not Forming Between MLS and Edge Switch

**Cause:** Missing trunk encapsulation configuration on MLS

**Resolution:** Configure encapsulation before setting trunk mode on multilayer switches:
```cisco
interface gi1/0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

**Note:** Encapsulation is not needed on 2960 switches (only supports 802.1Q)

**Verification:**
```cisco
show interfaces trunk
```

#### 3. Ping Fails Between VLANs

**Cause:** Layer 3 routing not enabled on MLS

**Resolution:** Enable IP routing:
```cisco
configure terminal
ip routing
```

**Verification:**
```cisco
show ip route
```

#### 4. Ping Fails Between Different Sites

**Cause:** Missing static routes between distribution areas

**Resolution:** Add static routes on each MLS pointing to other sites via backbone VLAN 50. Refer to the configuration sections above.

**Verification:**
```cisco
show ip route
```

#### 5. Configuration Lost After Reboot

**Cause:** Configuration not saved to startup-config

**Resolution:** Always save configuration after changes:
```cisco
copy running-config startup-config
```
or use the shorthand:
```cisco
copy run start
```

#### 6. Wrong VLAN Assignment

**Cause:** Device connected to incorrect port

**Resolution:** Verify port-to-VLAN assignments:
```cisco
show vlan brief
```

Check which ports belong to which VLAN and reconnect device to correct port range.

## Command Reference

### Basic Configuration

| Command | Description |
|---------|-------------|
| `hostname [name]` | Set device hostname |
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `exit` | Exit current configuration mode |
| `end` | Exit to privileged EXEC mode from any config level |
| `copy run start` | Save configuration permanently |
| `show run` | Display current running configuration |
| `do show run` | Execute show command while in config mode |

### Layer 3 & Routing

| Command | Description |
|---------|-------------|
| `ip routing` | Enable Layer 3 routing on multilayer switch |
| `ip route [network] [mask] [next-hop]` | Create static route for inter-site connectivity |

### VLAN Configuration

| Command | Description |
|---------|-------------|
| `vlan [number]` | Create VLAN |
| `name [vlan-name]` | Assign name to VLAN |
| `interface vlan [number]` | Create SVI (Switch Virtual Interface) for default gateway |
| `ip address [ip] [mask]` | Assign IP to VLAN interface |
| `no shutdown` | Activate interface |

### Trunk Port Configuration

| Command | Description |
|---------|-------------|
| `switchport trunk encapsulation dot1q` | Set 802.1Q tagging (required on MLS before trunk mode) |
| `switchport mode trunk` | Configure port as trunk to carry multiple VLANs |

### Access Port Configuration

| Command | Description |
|---------|-------------|
| `switchport mode access` | Configure port as access port for end devices |
| `switchport access vlan [number]` | Assign access port to specific VLAN |
| `interface range [port-range]` | Configure multiple interfaces simultaneously (e.g., fa0/1-10) |

### Verification Commands

| Command | Description |
|---------|-------------|
| `show vlan brief` | Display VLAN summary and port assignments |
| `show interfaces trunk` | Display trunk port status and allowed VLANs |
| `show ip interface brief` | Display interface IP addresses and status |
| `show ip interface brief \| include Vlan` | Filter to show only VLAN interfaces |
| `show ip route` | Display routing table |

## Key Concepts

### Inter-VLAN Routing
Multilayer switches can route between VLANs using SVIs (Switch Virtual Interfaces). Each VLAN interface acts as the default gateway for devices in that VLAN.

### Trunk Ports
Trunk ports carry traffic for multiple VLANs between switches using 802.1Q tagging. The trunk adds a VLAN tag to each frame so the receiving switch knows which VLAN the traffic belongs to.

### Access Ports
Access ports connect end devices to a single VLAN. The switch handles VLAN tagging internally; end devices are unaware of VLANs.

### Default Gateway
Each VLAN requires a default gateway (the SVI on the MLS) to enable routing to other VLANs or networks.

### Static Routing
Static routes manually define paths to remote networks. In this topology, each MLS has static routes pointing to the other sites via the backbone network.

### Trunk Encapsulation
Multilayer switches require explicit dot1q encapsulation configuration before enabling trunk mode. Layer 2 switches like the 2960 only support 802.1Q, so encapsulation configuration is not required.

