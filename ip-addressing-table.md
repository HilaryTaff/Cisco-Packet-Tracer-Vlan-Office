# IP addressing table — small office VLAN network

## VLAN summary

| VLAN ID | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | Sales | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Guest | 192.168.30.0/24 | 192.168.30.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.2 (switch SVI) |

## Device addressing

| Device | Interface | VLAN | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|---|
| PC1 | FastEthernet0 | 10 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | FastEthernet0 | 10 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC3 | FastEthernet0 | 20 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC4 | FastEthernet0 | 20 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC5 | FastEthernet0 | 30 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC6 | FastEthernet0 | 30 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |
| Router | G0/0.10 | 10 | 192.168.10.1 | 255.255.255.0 | — |
| Router | G0/0.20 | 20 | 192.168.20.1 | 255.255.255.0 | — |
| Router | G0/0.30 | 30 | 192.168.30.1 | 255.255.255.0 | — |
| Switch | VLAN 99 (SVI) | 99 | 192.168.99.2 | 255.255.255.0 | — |

## Port assignments (switch)

| Port | VLAN | Mode | Connected device |
|---|---|---|---|
| Fa0/1 | 10 | Access | PC1 |
| Fa0/2 | 10 | Access | PC2 |
| Fa0/3 | 20 | Access | PC3 |
| Fa0/4 | 20 | Access | PC4 |
| Fa0/5 | 30 | Access | PC5 |
| Fa0/6 | 30 | Access | PC6 |
| Fa0/7 | 10,20,30,99 | Trunk | Router (G0/0) |
