===============================================================
NATIONWIDE PRIVATE ENTERPRISE NETWORK
Private ring WAN for five offices, built in Cisco Packet Tracer
===============================================================

Muhammad Shoaib   09-132242-032

Computer Communication and Networks, Assignment No. 4 (CEP)
Class BCE-5, Fall 2026
Bahria University, Islamabad Campus
Instructor: Sir Kashif Naseer


ABOUT THE PROJECT
-----------------
A company has offices in Islamabad, Lahore, Karachi, Peshawar and
Quetta. It needed a new LAN in every office, its own private link
between all offices, low cost, quick recovery from a failure, very
low latency, and the ability to carry and store data for other
organisations.

The five offices are joined in a ring, so there are two paths
between any two offices. If one link breaks, OSPF sends traffic
the other way round the ring and the network keeps working.

Everything is built and configured in Cisco Packet Tracer. All
router and switch configuration was done through the command line.


FOLDERS
-------
simulation\     The Packet Tracer file. Open this to run the
                network. 46 devices in total.

docs\           The technical report in Word and PDF, and the
                original assignment statement from the teacher.

diagrams\       Topology diagram (draw.io source plus PNG) and
                seven concept diagrams in SVG.

screenshots\    Command line and desktop screenshots taken during
                testing. Numbered fig-03 to fig-37 to match the
                figure numbers in the report.


HOW TO OPEN THE SIMULATION
--------------------------
1. Open simulation\nationwide-ring-wan.pkt in Packet Tracer 8.2
   or later.
2. Wait about 15 seconds for the routers to finish booting.
3. On any PC: Desktop, then Command Prompt, then type
      ipconfig /renew

Step 3 is needed because Packet Tracer cold boots every device
when a file is opened. A PC can ask for DHCP before its router is
ready and end up with a 169.254.x.x address. Renewing fixes it.
This is a simulator limitation, not a fault in the design.


DEVICE ACCESS (ROUTERS AND SWITCHES)
------------------------------------
Access is by SSH only. Telnet is blocked on every device.

   Username        admin   (privilege 15)
   Password        Con123
   Enable secret   Cisco123
   Domain name     ccn.cep

Switch management addresses:

   ISB-SW   10.1.99.2
   LHR-SW   10.2.99.2
   KHI-SW   10.3.99.2
   PSH-SW   10.4.99.2
   QTA-SW   10.5.99.2

To log in from any staff PC:

   ssh -l admin 10.1.99.2

Routers are reached the same way on their own VLAN 99 gateway
address, for example 10.1.99.1 for ISB-R.


ADDRESSING AT A GLANCE
----------------------
Pattern:  10 . city . VLAN . host
City:     Islamabad 1, Lahore 2, Karachi 3, Peshawar 4, Quetta 5
Gateway:  always .1        Switch SVI: always .2
DHCP:     starts at .11 (first ten addresses are reserved)

   VLAN 10  STAFF      10.X.10.0/24
   VLAN 20  FINANCE    10.X.20.0/24
   VLAN 30  SERVERS    10.X.30.0/28   (Islamabad and Karachi only)
   VLAN 40  CUSTOMER   172.16.40.0/28 (Lahore only)
   VLAN 99  MGMT       10.X.99.0/28
   VLAN 998 NATIVE     trunk native VLAN, no addresses
   VLAN 999 UNUSED     spare ports, shut down

Servers:
   ISB-SRV  10.1.30.10   HTTP and FTP
   KHI-SRV  10.3.30.10   HTTP and FTP

WAN links, all /30:
   WAN1  10.255.0.0/30    Peshawar  to Islamabad   cost 18
   WAN2  10.255.0.4/30    Islamabad to Lahore      cost 40
   WAN3  10.255.0.8/30    Lahore    to Karachi     cost 125
   WAN4  10.255.0.12/30   Karachi   to Quetta      cost 75
   WAN5  10.255.0.16/30   Quetta    to Peshawar    cost 95

The lower address of each /30 is the DCE end and carries the
clock rate. OSPF cost is the road distance in km divided by 10,
so the protocol always picks the shortest physical path.


NOTES
-----
Latency figures in the report are calculated from distance, not
measured. Packet Tracer does not model propagation delay.

One link failure and one router failure were tested. A link
failure is fully covered by the ring. A router failure takes its
own site offline, because each site has only one router.

The access control list on the customer VLAN is a stateless
packet filter, not a firewall. There is no internet connection
anywhere in this design.
