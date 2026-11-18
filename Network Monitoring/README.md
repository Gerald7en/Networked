Project 02 — Network Monitoring (NOC in a Box)

Company: Nexora Technologies 

Role: Network Administrator

&#x20;Tool: Cisco Packet Tracer Series: Project 2 of 10 · Builds on Project 1

Overview

After Project 1, the network worked, but the IT team could not see what was happening inside it. If a cable was unplugged, nobody knew until a user complained.

The goal was to add central logging and polling, so events are recorded and port status can be checked from one place.

What Was Added

Project 1 was kept exactly as it was. No changes to VLANs, trunking, ROAS, or DHCP. The following was added on top:

•	One monitoring server on Fa0/7

•	A management IP address on the switch

•	Syslog forwarding to the server

•	SNMP polling from the server

Design

Item	Address	Notes

Monitoring server	192.168.10.50/24	Static, VLAN 10, port Fa0/7

Switch management IP (SVI)	192.168.10.2/24	VLAN 10

Default gateway	192.168.10.1	Router subinterface .10

Fa0/7 was shut down in Project 1. It was opened again and assigned to VLAN 10 for this server.

Key Settings

Management interface on Switch1:

interface vlan 10

&#x20;ip address 192.168.10.2 255.255.255.0

&#x20;no shutdown

ip default-gateway 192.168.10.1

Logging and polling on Switch1:

logging host 192.168.10.50

service timestamps log datetime msec

snmp-server community NexoraMonitor RO

snmp-server enable traps

snmp-server location "Nexora HQ - Server Room A, Rack 4"

snmp-server contact "noc@nexora.local"

On the server (Packet Tracer GUI):

•	Services → SYSLOG → turned On

•	Services → SNMP → turned On, community NexoraMonitor, agent 192.168.10.2

Testing

Test	Action	Result

Server can reach switch	ping 192.168.10.2 from server	Success

Syslog works	Shut down Fa0/1 on S1	%LINK-5-CHANGED appeared on the server

Timestamps work	Check log entries	Millisecond timestamps present

SNMP works	Add agent 192.168.10.2	Port list and Up/Down status displayed



Mistakes and Lessons Learned

Mistake 1 — The switch had no IP address

•	What happened: The server could not reach the switch at all.

•	Cause: In Project 1 the switch was a pure Layer 2 device. Only the router had IP addresses. A switch needs a Switch Virtual Interface (SVI) before it can be managed or polled.

•	Fix: Created interface vlan 10 with an IP address and set ip default-gateway.

•	Lesson: Passing traffic and being reachable are two different things. A Layer 2 switch still needs a Layer 3 address for management.



Mistake 2 — The SNMP host command was rejected

•	What happened: snmp-server host 192.168.10.50 version 2c NexoraMonitor gave an invalid input error. The shorter version failed too.

•	Cause: The command was not supported on this device image.

•	Fix: Removed the snmp-server host command and used polling instead.

•	Lesson: SNMP works in two ways. Traps are pushed by the device and need a host command. Polling is pulled by the server and only needs a matching community string. Knowing the difference let the project continue without the unsupported command.

Mistake 3 — The logging trap command was rejected

•	What happened: logging trap informational failed. logging trap 6 also failed.

•	Cause: The device image did not support setting the trap level.

•	Fix: Removed the command and used the default logging behaviour started by logging host.

•	Lesson: Syslog levels run from 0 to 7, and 6 means informational. Even without the level command, the logs still arrived. Test the result before assuming a feature is broken.



Next Project

Project 3 adds access control lists. The monitoring built here will be used to record blocked traffic attempts.





