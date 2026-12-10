SIMPLE NETWORK LAB - CISCO PACKET TRACER
========================================
Tool:      Cisco Packet Tracer 9.0.1 (Windows 64-bit)
Date:      10 December 2026

1. OBJECTIVE
------------
Build a small two-LAN network in which one router connects two
departments (Sales and IT), hands out IP addresses automatically
with DHCP, and routes traffic between the two LANs. Apply basic
device security (hostnames, banners, passwords) to every device.

2. FOLDER CONTENTS
------------------
  Simple_Network_Lab.pkt   - Packet Tracer project file (open in PT)
  Topology_Diagram.png     - Network diagram
  README.txt               - This document
  configs/R1_config.txt    - Router configuration
  configs/SW1_config.txt   - Switch 1 configuration
  configs/SW2_config.txt   - Switch 2 configuration
  screenshots/01_Topology_All_Links_Up.jpg
  screenshots/02_Ping_Tests_from_PC1.jpg
  screenshots/03_R1_Interfaces_and_DHCP_Bindings.jpg

3. DEVICES
----------
  R1        Cisco 2911 router      Default gateway + DHCP server
  SW1       Cisco 2960-24TT switch LAN 1 (Sales)
  SW2       Cisco 2960-24TT switch LAN 2 (IT)
  PC1-PC4   Generic PCs            End hosts (2 per LAN)

4. CABLING (Copper Straight-Through)
------------------------------------
  R1  G0/0  <-->  SW1 G0/1
  R1  G0/1  <-->  SW2 G0/1
  SW1 Fa0/1 <-->  PC1 Fa0
  SW1 Fa0/2 <-->  PC2 Fa0
  SW2 Fa0/1 <-->  PC3 Fa0
  SW2 Fa0/2 <-->  PC4 Fa0

5. IP ADDRESSING TABLE
----------------------
  Device  Interface  IP Address      Subnet Mask      Default Gateway
  ------  ---------  --------------  ---------------  ---------------
  R1      G0/0       192.168.10.1    255.255.255.0    N/A
  R1      G0/1       192.168.20.1    255.255.255.0    N/A
  SW1     VLAN 1     192.168.10.2    255.255.255.0    192.168.10.1
  SW2     VLAN 1     192.168.20.2    255.255.255.0    192.168.20.1
  PC1     Fa0        DHCP (192.168.10.11+)  /24       192.168.10.1
  PC2     Fa0        DHCP (192.168.10.11+)  /24       192.168.10.1
  PC3     Fa0        DHCP (192.168.20.11+)  /24       192.168.20.1
  PC4     Fa0        DHCP (192.168.20.11+)  /24       192.168.20.1

  Addresses .1 - .10 in each LAN are excluded from DHCP and reserved
  for network devices.

6. CONFIGURATION SUMMARY
------------------------
  R1:
   - Hostname, MOTD banner, no ip domain-lookup
   - enable secret, console + VTY passwords, service password-encryption
   - G0/0 and G0/1 addressed and enabled (directly connected routing)
   - DHCP pools LAN1 and LAN2 with default gateway and DNS server
  SW1 / SW2:
   - Hostname, MOTD banner, passwords
   - Management IP on VLAN 1 + default gateway (remote management)
   - Port descriptions

  Lab passwords:  console/VTY = cisco   enable secret = class

7. VERIFICATION
---------------
  On each PC: Desktop > IP Configuration > DHCP  -> receives address
  PC1 > Command Prompt:
     ping 192.168.10.1     (own gateway)      - success
     ping 192.168.20.1     (other gateway)    - success
     ping <PC3 address>    (across router)    - success
  On R1:
     show ip interface brief   - G0/0, G0/1 up/up
     show ip route             - two connected (C) networks
     show ip dhcp binding      - leases given to PC1-PC4
  On SW1/SW2:
     show ip interface brief   - Vlan1 up/up
     ping 192.168.10.1 / 192.168.20.1

7b. TEST RESULTS (10 Dec 2026)
-----------------------------
  All 6 links green (up) in the Logical view.

  DHCP leases issued by R1 (show ip dhcp binding):
     192.168.10.11   0030.A3D0.77A4   (LAN 1)
     192.168.10.12   00E0.A313.CE52   (LAN 1)
     192.168.20.11   0030.A3BD.3A8E   (LAN 2)
     192.168.20.12   000C.851A.C622   (LAN 2)

  R1 show ip interface brief:
     GigabitEthernet0/0  192.168.10.1  up/up
     GigabitEthernet0/1  192.168.20.1  up/up

  Pings from PC1 (192.168.10.11):
     -> 192.168.20.1   (R1, LAN 2 gateway)   4/4 replies, 0% loss
     -> 192.168.10.12  (PC2, same LAN)       4/4 replies, 0% loss
     -> 192.168.20.11  (PC in LAN 2)         4/4 replies, 0% loss
     -> 192.168.20.12  (PC in LAN 2)         3/4 replies on first try
        (first packet lost to ARP resolution - normal behaviour)

  Result: inter-LAN routing and DHCP working as designed.

8. HOW TO REBUILD FROM SCRATCH
------------------------------
  1. Place R1 (2911), SW1, SW2 (2960) and PC1-PC4.
  2. Cable them as in section 4.
  3. Open each device > CLI and paste its file from configs/.
  4. On every PC: Desktop > IP Configuration > select DHCP.
  5. Run the checks in section 7.
