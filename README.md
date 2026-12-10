# Simple Network Lab – Cisco Packet Tracer

A small two-LAN network built in **Cisco Packet Tracer 9.0.1**. One router joins two departments (Sales and IT), gives every PC an address with **DHCP**, and routes traffic between the two LANs. Every device has basic security hardening.

![Topology](Topology_Diagram.png)

## Repository contents

| Path | Description |
|------|-------------|
| `Simple_Network_Lab.pkt` | Packet Tracer project file. Open it in Packet Tracer 9.0+ |
| `R1_config.txt` | Router configuration |
| `SW1_config.txt` | Switch 1 configuration |
| `SW2_config.txt` | Switch 2 configuration |
| `01_…`, `02_…`, `03_…` `.jpg` | Screenshots proving the network works |
| `README.txt` | Full plain-text lab report |

## Devices

| Device | Model | Role |
|--------|-------|------|
| R1 | Cisco 2911 | Default gateway for both LANs + DHCP server |
| SW1 | Cisco 2960-24TT | LAN 1 (Sales) access switch |
| SW2 | Cisco 2960-24TT | LAN 2 (IT) access switch |
| PC1 – PC4 | Generic PC | End hosts, 2 per LAN |

## Cabling (copper straight-through)

| From | To |
|------|----|
| R1 G0/0 | SW1 G0/1 |
| R1 G0/1 | SW2 G0/1 |
| SW1 Fa0/1, Fa0/2 | PC1, PC2 |
| SW2 Fa0/1, Fa0/2 | PC3, PC4 |

## IP addressing

| Device | Interface | IP address | Mask | Gateway |
|--------|-----------|------------|------|---------|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | – |
| R1 | G0/1 | 192.168.20.1 | 255.255.255.0 | – |
| SW1 | VLAN 1 | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| SW2 | VLAN 1 | 192.168.20.2 | 255.255.255.0 | 192.168.20.1 |
| PC1, PC2 | Fa0 | DHCP (192.168.10.11+) | /24 | 192.168.10.1 |
| PC3, PC4 | Fa0 | DHCP (192.168.20.11+) | /24 | 192.168.20.1 |

Addresses `.1–.10` in each subnet are excluded from DHCP and kept for network devices.

## Configuration summary

**R1**
- Hostname, MOTD banner, `no ip domain-lookup`
- `enable secret`, console and VTY passwords, `service password-encryption`
- G0/0 and G0/1 addressed and enabled, so both networks are directly connected
- DHCP pools `LAN1` and `LAN2`, each with a default router and DNS server

**SW1 / SW2**
- Hostname, MOTD banner, passwords
- Management IP on VLAN 1 plus a default gateway, for remote management
- Port descriptions

> Lab-only passwords: console/VTY = `cisco`, enable secret = `class`

## Verification results

**All links up**

![Topology in Packet Tracer](01_Topology_All_Links_Up.jpg)

**Ping tests from PC1 (192.168.10.11)**

| Target | Result |
|--------|--------|
| 192.168.20.1 (R1, LAN 2 gateway) | 4/4, 0% loss |
| 192.168.10.12 (PC2, same LAN) | 4/4, 0% loss |
| 192.168.20.11 (PC in LAN 2, through the router) | 4/4, 0% loss |
| 192.168.20.12 (PC in LAN 2, through the router) | 3/4 on first try; the first packet was lost to ARP, which is normal |

![Ping tests](02_Ping_Tests_from_PC1.jpg)

**R1: interfaces and DHCP leases**

`show ip interface brief` shows G0/0 and G0/1 up/up. `show ip dhcp binding` lists one lease for each of the 4 PCs.

![R1 verification](03_R1_Interfaces_and_DHCP_Bindings.jpg)

## How to rebuild from scratch

1. Place R1 (2911), SW1 and SW2 (2960), and PC1–PC4.
2. Cable them as shown in the table above.
3. Open each device's **CLI** tab and paste its `*_config.txt` file.
4. On each PC, go to **Desktop → IP Configuration** and select **DHCP**.
5. Ping across the LANs to confirm it works.
