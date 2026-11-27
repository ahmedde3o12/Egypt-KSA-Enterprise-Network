# Egypt–KSA Enterprise Network

A simulated multi-site enterprise network built in Cisco Packet Tracer,
connecting **Cairo (HQ)**, **Riyadh**, and **Jeddah** through a routed WAN,
with an Egypt-based gateway providing NAT.

> Simulated scenario for learning and portfolio purposes.

## Topology
![Topology](images/topology-full.png)

## Devices

| Device | Role | VLANs |
|---|---|---|
| CAIRO-HQ | Headquarters router | 130, 140, 150, 160 |
| RIYADH | Branch router | 90, 100, 110, 120 |
| JEDDAH | Branch router | 10, 20, 30, 40 |
| Egypt-ISP | Internet gateway (NAT/PAT) + branch | 50, 60, 70, 80 |
| WAN | WAN core router | - |

## WAN Links (PPP serial)

| Link | Network |
|---|---|
| WAN ↔ CAIRO-HQ | 201.40.40.0/24 |
| WAN ↔ RIYADH | 201.10.10.0/24 |
| WAN ↔ JEDDAH | 201.30.30.0/24 |
| WAN ↔ Egypt-ISP | 201.20.20.0/24 |

## Technologies Implemented

- **OSPF (Area 0)** across the WAN
- **Router-on-a-Stick** for inter-VLAN routing (16 VLANs)
- **DHCP** pools per VLAN on each router
- **NAT/PAT (overload)** on the Egypt gateway
- **VTP** (Server/Client)
- **EtherChannel (LACP)** between switches
- **PVST** with per-VLAN root priority tuning
- **Port Security** (sticky MAC) on access ports
- **SSH** for remote management on selected routers

## How to Use
Open `Egypt-KSA-Network.pkt` with Cisco Packet Tracer.
Device configurations are in the `configs/` folder
(passwords, hashes and keys have been removed).

## Author
Ahmed Abdelbadie | CCNA · CCNP · MCSA
