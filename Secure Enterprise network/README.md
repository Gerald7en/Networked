Project 03: Network Security with Access Control Lists

Company: Nexora Technologies 

Role: Network Engineer 

Tool: Cisco Packet Tracer Series: Project 3 of 10 · Builds on Projects 1 and 2

Overview

In Project 1, the test for success was that IT could ping Finance and HR. That proved routing worked, but it also showed a security problem. A helpdesk PC could reach payroll data, and HR records were open to every department.

VLANs alone only stop broadcasts. They do not stop traffic that is routed. The goal of this project was to add real access control between departments.

What Was Added

Projects 1 and 2 were kept as they were. The following was added:

•	Three named extended ACLs on router1

•	One ACL applied inbound on each department subinterface

•	Router logs sent to the monitoring server from Project 2

Security Policy

Source ↓ / Destination →	IT (10)	Finance (20)	HR (30)

IT (10)	Allow	Deny	Allow

Finance (20)	Deny	Allow	Deny

HR (30)	Allow	Deny	Allow

Reasons:

•	Finance holds payroll data and is fully isolated.

•	IT and HR can reach each other so helpdesk can support HR staff.

•	DHCP must keep working for every department.





Design Notes

ACL direction. On a ROAS sub interface, in means traffic coming from that VLAN into the router. All three ACLs are applied inbound, so unwanted traffic is dropped close to its source.

Why monitoring still works. The server (192.168.10.50) and the switch  (192.168.10.2) are both in VLAN 10. That traffic is switched at Layer 2 and never reaches the router. Router ACLs only filter traffic that is actually routed, so Project 2 was not affected.

Why DHCP is permitted first. A DHCP request comes from 0.0.0.0 and goes to 255.255.255.255. Without an explicit permit, the final deny would stop every PC from getting an address.

Final ACL Configuration

IT-IN — applied inbound on Gi0/0.10

10 permit udp any any eq bootps

20 permit ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255

30 permit tcp 192.168.10.0 0.0.0.255 host 192.168.10.1 eq 22

40 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255

50 deny ip any any

FINANCE-IN — applied inbound on Gi0/0.20

10 permit udp any any eq bootps

15 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255

20 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255

30 deny ip any any

HR-IN — applied inbound on Gi0/0.30

10 permit udp any any eq bootps

20 permit ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255

30 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255

40 deny ip any any





Testing

From	Ping	Expected

IT-PC01	192.168.30.11 (HR)	Success

IT-PC01	192.168.20.11 (Finance)	Blocked

HR-PC01	192.168.10.11 (IT)	Success

HR-PC01	192.168.20.11 (Finance)	Blocked

FIN-PC01	192.168.10.11 (IT)	Blocked

Server	192.168.10.2 (Switch)	Success

Match counters confirmed the ACLs were filtering live traffic:

IT-IN  line 20 permit IT to HR      (8 matches)

IT-IN  line 40 deny IT to Finance   (12 matches)

HR-IN  line 40 deny any any         (7 matches)

Verification commands used: show access-lists, show ip interface gi0/0.10.

Mistakes and Lessons Learned

Mistake 1 — The ACLs were configured on the wrong device

•	What happened: show access-lists on R1 returned nothing, and all PCs could still ping each other.

•	Cause: The ACLs were typed into S1 (the switch) instead of R1 (the router). Both devices still had default hostnames, so the prompts looked the same. Also, the binding commands pointed at subinterfaces that do not exist on a switch, so they failed and the ACLs stayed inactive.

•	Fix: Removed the unused ACLs from S1 with no ip access-list extended <name>, set hostname S1 and hostname R1, then rebuilt the ACLs on R1.

•	Lesson: Confirm the device before configuring. An ACL that is not bound to a real interface does nothing. Setting hostnames on day one prevents this completely.

Mistake 2 — Wrong assumption about the cause

•	What happened: The failure was first blamed on Packet Tracer not supporting named ACLs.

•	Cause: No check was done to confirm that. The real cause was the wrong device.

•	Fix: Used show access-lists and show ip interface brief to gather facts before changing the approach.

•	Lesson: Diagnose before deciding. Blaming the tool wastes time and hides the real problem.

Mistake 3 — Show commands appeared to fail

•	What happened: show access-lists gave an invalid input error.

•	Cause: It was run in user EXEC mode (Router>), where the command is not available.

•	Fix: Ran enable first. Inside config mode, used do show access-lists.

•	Lesson: Know which mode you are in. The do prefix runs EXEC commands from config mode.

Mistake 4 — A wrong IP address created a security hole

•	What happened: HR-IN line 20 read permit ip 192.168.30.0 → 192.168.20.0. It allowed HR to reach Finance. It was meant to allow HR to reach IT (192.168.10.0).

•	Cause: A typing error. Because ACLs stop at the first match, the deny rule on line 30 for the same traffic could never be reached. It became dead code. At the same time, HR to IT fell through to the final deny and was blocked. The policy was fully inverted.

•	Fix:

•	ip access-list extended HR-IN

•	 no 20

&#x20;20 permit ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255

•	Lesson: Order matters as much as content. A permit placed above a deny for the same traffic makes the deny useless. Always read the ACL output line by line against the policy table.

Mistake 5 — A missing line in FINANCE-IN

•	What happened: The explicit deny for Finance to IT was missing, probably dropped during pasting.

•	Cause: Long pasted blocks are unreliable in the Packet Tracer CLI.

•	Fix: Added it back at sequence 15 so it sits above the existing rules. Traffic was already blocked by the final deny ip any any, so there was no exposure.

•	Lesson: Type long configurations one line at a time and verify afterwards. Explicit rules are still worth adding, because each one gets its own hit counter as evidence.

Mistake 6 — Wrong command used to edit an ACL

•	What happened: access-list extended ip access list HR-IN was rejected.

•	Cause: Two different commands were mixed together.

•	Fix: Used ip access-list extended HR-IN.

•	Lesson: access-list 102 ... creates a line in a numbered ACL from global config. ip access-list extended NAME opens edit mode for a named ACL. Inside edit mode, no prefix is needed, only the sequence number.

Mistake 7 — Confusion about sequence numbers

•	What happened: All three ACLs showed lines numbered 10, 20, 30, so it was unclear how to edit one specific list.

•	Cause: Sequence numbers are local to each ACL, not shared across the device.

•	Fix: Entered the target ACL first, then used the number.

•	Lesson: Scope into the ACL before editing. Numbers repeat across lists by design, in steps of 10, so new rules can be inserted between existing ones.

Editing Methods Learned

Method	How	Risk

Edit by sequence	Enter ACL mode, no 20, then 20 permit ...	Low. Changes one line only.

Delete and rebuild	no access-list ..., then re-enter all lines	High. The interface fails open while the ACL is missing.

Atomic swap	Build a new ACL, apply it, then delete the old one	None. No gap in protection.



The atomic swap is the safe method for a live network.

&#x09;





Not Yet Done

These parts of Project 3 are planned but have not been configured yet:

•	Port security on access ports (sticky MAC, violation modes)

•	SSH with a VTY access-class so only IT can manage devices

The HR-IN correction has been applied. The two HR ping tests should be re-run and the results captured for the portfolio.

Next Project

Project 4 will move beyond Packet Tracer to a platform that supports full IOS features, so port security, SSH hardening, and automation can be built properly.





