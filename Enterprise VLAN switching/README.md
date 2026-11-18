Project 01 — Enterprise VLAN and Switching Lab

Company: Nexora Technologies Role: Junior Network Engineer Tool: Cisco Packet Tracer Series: Project 1 of 10 · Foundation

Overview

Nexora Technologies has three departments: IT, Finance, and HR. All staff were on one flat network. This meant every computer could reach every other computer, and all broadcast traffic went to everyone.

The goal was to split the network into separate VLANs, allow routing between them, and give out IP addresses automatically.

What Was Built

•	One Layer 2 switch (Switch1) and one router (Router1)

•	Four VLANs, one per department plus a management VLAN

•	A trunk link between the switch and router

•	Router-on-a-Stick (ROAS) so the VLANs can route to each other

•	A DHCP server on the router

•	Basic port hardening

Design

VLAN and IP plan

VLAN	Name	Subnet	Gateway

10	IT\_DEPT	192.168.10.0/24	192.168.10.1

20	FINANCE\_DEPT	192.168.20.0/24	192.168.20.1

30	HR\_DEPT	192.168.30.0/24	192.168.30.1

99	MGMT\_NATIVE	192.168.99.0/24	192.168.99.1

Port map

PORT	DEVICE	VLAN	TYPE

FA0/1–2	IT PCs	10	Access

FA0/3–4	Finance PCs	20	Access

FA0/5–6	HR PCs	30	Access

FA0/7–24	Unused	99	Access, shut down

GI0/1	Router1	10,20,30,99	Trunk



Key Settings

On the switch:

•	Access ports set with switchport mode access and spanning-tree port fast

•	Trunk native VLAN moved from VLAN 1 to VLAN 99

•	Trunk allowed list limited to VLANs 10, 20, 30, 99

•	Unused ports shut down and placed in VLAN 99

On the router:

•	Four sub interfaces on Gi0/0, each with encapsulation dot1Q

•	Sub interface .99 uses the native keyword to match the switch

•	Three DHCP pools, one per department

•	Addresses .1 to .10 excluded in each subnet for future static devices

•	DNS set to 8.8.8.8 and 1.1.1.1, domain set to nexora.local



Testing

Test	Command	Result

Trunk is up	show interfaces trunk	Gi0/1 listed, native VLAN 99

VLANs correct	show vlan brief	All ports in the right VLAN

DHCP working	show ip dhcp binding	PCs received .11 addresses

Inter-VLAN routing	ping 192.168.20.11 from IT-PC01	Success

Inter-VLAN routing	ping 192.168.30.11 from IT-PC01	Success













Mistakes and Lessons Learned

Mistake 1 — The trunk would not come up

•	What happened: show interfaces trunk returned nothing. The link lights between the router and switch were red.

•	Cause: Cisco router interfaces are shut down by default. The switch port was fine, but the router side was off, so there was no physical link.

•	Fix: Ran no shutdown on GigabitEthernet 0/0 on Router1.

•	Lesson: Always check Layer 1 before Layer 2. A trunk cannot form on a link that is down. Use show interfaces status and show ip interface brief first.

Mistake 2 — No hostname was set

•	What happened: Both devices kept the default names Switch and Router.

•	Why it mattered: This caused a serious mix-up later in Project 3, where configuration was typed into the wrong device.

•	Fix: Set hostname Switch1 and hostname Router1.

•	Lesson: Set hostnames at the very start of every build. Clear prompts prevent mistakes.



Note on Security

At the end of this project, all departments could reach each other. This proved routing worked, but it is not secure. Project 3 fixes this with access control lists.



Next Project

Project 2 adds a monitoring server so the IT team can see network events instead of waiting for users to report problems.





