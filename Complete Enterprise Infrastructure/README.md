\# Project 4 — Enterprise Interconnect (Steps 1–4)



\## Objective

Connect three independent blocks into one routed enterprise network with

internet access, without disturbing any working block configuration.



\## Topology

INTERNET-HOST 198.51.100.10

&#x20; |

ISP-R  Gi0/1 198.51.100.1/24 | Gi0/0 203.0.113.2/30

&#x20; |

EDGE-R Gi0/0 203.0.113.1/30 (NAT outside) | Gi0/1 10.0.0.14/30 (NAT inside)

&#x20; |

CORE-SW (multilayer, ip routing)

&#x20; |--- Vlan901 10.0.0.13/30 -> EDGE-R

&#x20; |--- Vlan902 10.0.0.1/30  -> R1 Gi0/1 10.0.0.2

&#x20; |--- Vlan903 10.0.0.5/30  -> R2 Gi0/1 10.0.0.6

&#x20; |--- Vlan904 10.0.0.9/30  -> R3 Gi0/1 10.0.0.10



\## Transit Design

Transit links use SVI-based VLANs rather than routed ports, because

Packet Tracer's `no switchport` support varies by image. One VLAN per

point-to-point link, physical port as access port, SVI holds the /30.



| VLAN | Link | Core | Far side |

|------|------|------|----------|

| 901 | Core-EDGE | 10.0.0.13 | 10.0.0.14 |

| 902 | Core-R1 | 10.0.0.1 | 10.0.0.2 |

| 903 | Core-R2 | 10.0.0.5 | 10.0.0.6 |

| 904 | Core-R3 | 10.0.0.9 | 10.0.0.10 |



\## Routing (static, OSPF planned)

R1/R2/R3: default route to their core transit peer.

CORE-SW: default to edge; 192.168.0.0/16 via R1, 10.20.0.0/16 via R2,

10.30.0.0/16 via R3.

EDGE-R: default to ISP; return summaries for all three blocks via core.

ISP-R: no static routes. NAT hides internal space, as with a real ISP.



\## NAT

PAT overload on EDGE-R Gi0/0. NAT ACL 1 covers 192.168.0.0/16,

10.20.0.0/16, 10.30.0.0/16 and 10.0.0.0/24.



\## Verification

| Test | Result |

|------|--------|

| EDGE-R to internet host | Pass |

| Core to edge and R1 transit | Pass |

| IT PC to internet host | Pass |

| IT PC to Finance | Still blocked (policy intact) |

| R2/R3 to core and edge | Pass |



\## Lessons

1\. VLANs 1002-1005 are reserved on Catalyst for legacy FDDI/Token Ring.

&#x20;  Original transit IDs 1001/1002 failed. Renumbered to 901-904.

&#x20;  Transit IPs unchanged, so no downstream edits were needed.

2\. The Project 3 ACLs ended in `deny ip any any`, which blocked internet

&#x20;  access. Added a permit at sequence 45, positioned after the Finance

&#x20;  deny so internal segmentation was preserved.

3\. Router-sourced pings from transit addresses were not matched by the

&#x20;  NAT ACL, so they reached the ISP untranslated and replies were

&#x20;  dropped. Added 10.0.0.0/24 to NAT ACL 1. Lesson: NAT scope must

&#x20;  include infrastructure subnets, not just user subnets.

4\. An ISP-side fault broke edge-to-host reachability. Isolated by

&#x20;  reasoning that a successful ping to the ISP's near interface proved

&#x20;  NAT and all return routes healthy, confining the fault to the ISP's

&#x20;  far segment.



\## Known Limitations

\- Endpoint internet access in Blocks B and C not yet permitted.

\- Static routes to be replaced by OSPF.

\- Cross-block access policy not yet defined.

