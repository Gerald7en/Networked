\# Nexora Technologies – Enterprise Network Foundation



\*\*Role:\*\* Network Engineer  

\*\*Tool:\*\* Cisco Packet Tracer 9.0  

\*\*Project Phase:\*\* Enterprise Build – Stage 1 of 2  

\*\*Status:\*\* Completed



\## 1. Project Overview



Nexora Technologies expanded from one office block to three, creating the need for a scalable, secure, and manageable enterprise network.



This project establishes a standardized network architecture across three independent office blocks. Instead of designing each block separately, an existing validated single-block network template was replicated, with changes limited to hostnames, VLAN IDs, and IP addressing.



The objective was to demonstrate enterprise network standardization, VLAN segmentation, inter-VLAN routing, DHCP services, access control, and local network monitoring.



\## 2. Network Architecture



The network consists of three independent office blocks. Each block contains:



\- One Cisco 2960 access switch.

\- One Cisco 2911 router.

\- Three departmental VLANs.

\- One management VLAN.

\- Router-on-a-Stick inter-VLAN routing.

\- Extended Access Control Lists (ACLs).

\- A local Network Operations Centre (NOC) server.



\### Block A

\- IT – VLAN 10

\- Finance – VLAN 20

\- HR – VLAN 30

\- Management – VLAN 10



\### Block B

\- Sales – VLAN 40

\- Operations – VLAN 50

\- Engineering – VLAN 60

\- Management – VLAN 99



\### Block C

\- Legal – VLAN 70

\- Marketing – VLAN 80

\- Guest – VLAN 90

\- Management – VLAN 99



\## 3. IP Addressing Scheme



Each department operates within its own /24 subnet.



| Block | Department | VLAN | Subnet |

|---|---|---:|---|

| A | IT | 10 | 192.168.10.0/24 |

| A | Finance | 20 | 192.168.20.0/24 |

| A | HR | 30 | 192.168.30.0/24 |

| A | Management | 10 | 192.168.10.0/24 |

| B | Sales | 40 | 10.20.40.0/24 |

| B | Operations | 50 | 10.20.50.0/24 |

| B | Engineering | 60 | 10.20.60.0/24 |

| B | Management | 99 | 10.20.99.0/24 |

| C | Legal | 70 | 10.30.70.0/24 |

| C | Marketing | 80 | 10.30.80.0/24 |

| C | Guest | 90 | 10.30.90.0/24 |

| C | Management | 99 | 10.30.99.0/24 |



Block A retains its original 192.168.x addressing, while Blocks B and C use separate 10.x addressing ranges.



This avoids unnecessary changes to the existing network and allows both address ranges to be summarized at the core during Stage 2.



\## 4. Routing and Network Services



\*\*Router-on-a-Stick\*\*



Each Cisco 2911 router uses subinterfaces on its GigabitEthernet interface to provide communication between VLANs.



\*\*DHCP\*\*



Routers provide dynamic IP addressing to departmental devices, eliminating the need for manual IP configuration.



\*\*Trunking\*\*



Switch-to-router connections use 802.1Q trunking with VLAN 99 configured as the native VLAN and restricted VLAN allow-lists.



\## 5. Network Security and Access Control



Extended ACLs were implemented to control communication between departments.



Each block has two departments permitted to communicate with each other, while the third department is isolated.



| Block | Permitted Communication | Isolated Department |

|---|---|---|

| A | IT ↔ HR | Finance |

| B | Sales ↔ Operations | Engineering |

| C | Legal ↔ Marketing | Guest |



ACLs follow a consistent rule structure:



1\. Permit DHCP traffic.

2\. Permit communication with the approved department.

3\. Deny communication with the isolated department.

4\. Deny all remaining IP traffic.



This provides basic departmental security and prevents unauthorized inter-VLAN communication.



\## 6. Network Monitoring



Each block has its own local NOC server.



| Block | Switch | Management IP | NOC Server IP |

|---|---|---|---|

| A | S1 | 192.168.10.2 | 192.168.10.50 |

| B | S2 | 10.20.99.2 | 10.20.99.50 |

| C | S3 | 10.30.99.2 | 10.30.99.50 |



The NOC servers share their management VLANs with the corresponding switch management interfaces.



This allows local monitoring without requiring inter-block routing.



Syslog monitoring was also configured to capture network events, including interface status changes.



\## 7. Verification and Testing



The following tests were performed to validate the network:



| Test | Verification Method | Expected Result |

|---|---|---|

| Trunk configuration | `show interfaces trunk` | Correct VLANs allowed |

| Subinterface status | `show ip interface brief` | All interfaces up/up |

| DHCP allocation | `show ip dhcp binding` | Valid IP leases |

| Permitted communication | ICMP ping | Successful |

| Restricted communication | ICMP ping | Blocked |

| ACL enforcement | `show access-lists` | Deny counters increase |

| Management connectivity | NOC-to-switch ping | Successful |

| Syslog monitoring | Shut an access port | Link event recorded |



All major network functions were tested to confirm correct operation.



\## 8. Challenges and Lessons Learned



\### Missing Trunk Configuration During Replication



During the deployment of Block C, departmental PCs failed to receive DHCP addresses.



Initial troubleshooting showed that:

\- Router interfaces were up/up.

\- Router subinterfaces had the correct IP addresses.

\- Switch S3 had no active trunk ports.



Further investigation using `show interfaces status` revealed that GigabitEthernet0/1 was still operating in default VLAN 1 access mode.



\*\*Root Cause:\*\* The trunk configuration was accidentally omitted during the replication of the network template.



\*\*Solution:\*\* The correct trunk configuration was applied, including:

\- Trunk mode.

\- Native VLAN 99.

\- Restricted VLAN allow-list.



\*\*Lesson Learned:\*\* A physically connected interface does not necessarily indicate a correctly configured network connection. Verifying Layer 2 configuration is essential when troubleshooting VLAN and DHCP problems.



\## 9. Key Technical Skills Demonstrated



\- Enterprise network architecture and standardization.

\- Cisco Packet Tracer network simulation.

\- VLAN creation and management.

\- 802.1Q trunk configuration.

\- Router-on-a-Stick inter-VLAN routing.

\- DHCP configuration and troubleshooting.

\- Extended ACL implementation.

\- Network segmentation and access control.

\- Switch management using SVIs.

\- Syslog monitoring.

\- Network troubleshooting and fault isolation.

\- Enterprise IP addressing and subnetting.



\## 10. Project Status and Next Phase



\*\*Stage 1: Enterprise Network Foundation – Completed\*\*



Three independent office networks have been deployed using a standardized architecture.



Each block supports departmental segmentation, routing, DHCP, security policies, and local monitoring.



\*\*Stage 2: Enterprise Core Integration – Planned\*\*



The next phase will focus on connecting all three office blocks through a centralized network infrastructure.



Planned improvements include:



\- Inter-block routing.

\- Centralized network connectivity.

\- Route summarization.

\- Centralized monitoring across all three NOCs.

\- End-to-end connectivity testing.

\- Enterprise-wide network management.



\---



\*\*Project:\*\* Nexora Technologies – Enterprise Network Foundation  

\*\*Environment:\*\* Cisco Packet Tracer 9.0  

\*\*Role:\*\* Network Engineer  

\*\*Architecture:\*\* Three-block segmented enterprise network  

\*\*Current Status:\*\* Stage 1 completed; Stage 2 pending.

