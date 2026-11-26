# Network Security Lab

> **Status: in progress (started November 2026).** This README is the build plan. Each part is filled in with configs, diagrams and screenshots as it is completed.

Two hands-on labs for designing, segmenting and defending networks:

- **Part A:** an enterprise network in Cisco Packet Tracer (VLANs, routing, ACLs, switch security)
- **Part B:** a pfSense firewall in VirtualBox with network zones, an intrusion detection system (IDS) and a VPN

## Part A: Enterprise network (Cisco Packet Tracer)

### Design (planned)
- 3 departments on separate VLANs (e.g. Staff, Finance, Guest), plus a server VLAN
- Inter-VLAN routing with a Layer 3 switch or router-on-a-stick
- 2 routers running OSPF between sites
- A DHCP server per VLAN scope
- ACLs, e.g. Guest cannot reach the server VLAN, and only Finance can reach the finance server
- Port security and DHCP snooping on access switches

### Checklist
- [ ] Topology built and all hosts get addresses through DHCP
- [ ] Inter-VLAN routing and OSPF working
- [ ] ACLs tested, with allowed and blocked results recorded
- [ ] Port security tested by plugging in an unknown device
- [ ] `.pkt` file, topology screenshot and design notes committed

## Part B: Firewall, IDS and VPN (pfSense)

### Design (planned)
| Zone | Contents | Policy |
|---|---|---|
| LAN | Admin workstation | Can reach the DMZ on 80/443 only, and the internet |
| DMZ | Web server VM | Cannot start connections into LAN |
| GUEST | Guest client | Internet only |
| VPN | Remote laptop or phone (WireGuard) | Same access as LAN |

### Checklist
- [ ] pfSense VM with LAN, DMZ and GUEST interfaces
- [ ] Least-privilege firewall rules, each one documented with its reason
- [ ] Suricata IDS on pfSense; an alert triggered by an Nmap scan from Kali
- [ ] WireGuard remote-access VPN working from an outside device
- [ ] Diagram, rule table and screenshots committed

## Repository layout (planned)
```
packet-tracer/   .pkt files and design notes
pfsense/         rule tables, exported config (secrets removed)
diagrams/
screenshots/
```

## Ethics
All scanning and testing happen only inside this lab, on machines I own.
