# Small office VLAN network — Cisco Packet Tracer

## Objective
Simulate a small office network with three departments (Sales, IT, Guest) segmented into
separate VLANs, using router-on-a-stick for inter-VLAN routing. Built to demonstrate VLAN
configuration, trunking, and Layer 3 routing between subnets.

## Topology
- 1x router (Cisco 1941) — performs inter-VLAN routing via subinterfaces
- 1x switch (Cisco 2960) — access ports per VLAN, single trunk to the router
- 6x PCs — two per VLAN

```
                      [ Router ]
                          |
                        trunk
                          |
     VLAN 10   <---   [ Switch ]---> VLAN 30
       Sales               |          Guest
     PC1  PC2          VLAN 20       PC5  PC6
                          IT           
                       PC3  PC4     
```

See `ip-addressing-table.md` for full IP addressing and port assignment details.

## Design decisions
- **Router-on-a-stick** was used instead of a Layer 3 switch to keep the lab accessible with
  entry-level Packet Tracer equipment and to practice subinterface/802.1Q configuration.
- **VLAN 99** is used as a dedicated management VLAN rather than the default VLAN 1, following
  real-world best practice of not leaving management traffic on the default VLAN.
- **Access vs. trunk ports**: all PC-facing ports are set to access mode and locked to a single
  VLAN; only the switch-to-router uplink is a trunk, carrying VLANs 10, 20, 30, and 99.

## Key configuration

**Switch**
```
vlan 10
 name Sales
vlan 20
 name IT
vlan 30
 name Guest
vlan 99
 name Management

interface range fa0/1-2
 switchport mode access
 switchport access vlan 10

interface range fa0/3-4
 switchport mode access
 switchport access vlan 20

interface range fa0/5-6
 switchport mode access
 switchport access vlan 30

interface fa0/7
 switchport mode trunk

interface vlan 99
 ip address 192.168.99.2 255.255.255.0
 no shutdown
```

**Router**
```
interface g0/0
 no shutdown

interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

interface g0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```

## Verification
The following was tested and confirmed working:
- `show vlan brief` — confirms VLANs created and ports assigned correctly
- `show interfaces trunk` — confirms Fa0/7 is trunking with VLANs 10, 20, 30, 99 allowed and active
- `show ip interface brief` (router) — confirms all subinterfaces are up/up with correct IPs
- `show ip route` (router) — confirms directly connected routes for all three subnets
- Ping between two PCs in the same VLAN — successful (Layer 2 only, no routing needed)
- Ping between two PCs in different VLANs — successful (confirms inter-VLAN routing works)

## Files
- `vlan-office-network.pkt` — Packet Tracer project file
- `ip-addressing-table.md` — full IP addressing and port assignment table
- Screenshots — topology diagram and verification command output

## Skills demonstrated
- VLAN creation and access port assignment
- 802.1Q trunking
- Router-on-a-stick inter-VLAN routing (subinterfaces)
- Structured IP addressing and subnetting
- Command-line troubleshooting (VLAN, trunk, routing, and gateway mismatches)
