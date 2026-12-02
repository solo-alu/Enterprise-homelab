# Enterprise Network Homelab

A multi-vendor homelab built from retired enterprise equipment, designed like a small company network: a routed core, an access layer, a firewall, segmented VLANs, out-of-band management and a virtualization host. I use it to study for **Cisco CCNP Enterprise (ENCOR 350-401)** and to practice the network and infrastructure work I do professionally.

> **Repository status: v0.1, design and hardware.**
> This version documents the physical build and the planned end state. Device configurations, automation and service write-ups will be added as each phase is built and tested.

---

## At a glance

| | |
|---|---|
| **Core** | Arista 7010T-48 (Arista EOS), Layer 3 core switch |
| **Access** | Cisco Catalyst 3560-CX-12TC-S (Cisco IOS) |
| **Routing lab** | Cisco ISR 4321 (Cisco IOS XE) |
| **Compute** | Lenovo System x3650 M5, 2× Xeon E5-2650 v4 (24 cores), 40 GB DDR4, Proxmox VE 9 |
| **Server uplink** | Mellanox ConnectX-3 Pro, 10G SFP+ DAC to the core |
| **Storage** | 2× SSD in JBOD mode, ZFS mirror |
| **Management** | Dedicated management VLAN, IMM2 out-of-band console |
| **Segmentation** | 6 VLANs + 2 planned routing transit links |
| **Firewall (planned)** | OPNsense with Suricata IDS/IPS |

---

## Topology

```mermaid
flowchart TB
    ISP["ISP gateway"]

    subgraph SRV["Lenovo x3650 M5 · Proxmox VE"]
        direction TB
        FW["OPNsense VM<br/>(planned)"]
        VMS["Service VMs<br/>(planned)"]
        IMM["IMM2<br/>out-of-band"]
    end

    CORE["Arista 7010T-48<br/>core-sw01 · L3 core"]
    ACC["Cisco 3560-CX<br/>access-sw01"]
    RTR["Cisco ISR 4321<br/>lab-rtr01"]
    ADM["Admin laptop"]

    ISP -- "WAN · Eth2" --> FW
    SRV == "10G DAC · 802.1Q trunk" ==> CORE
    IMM -. "VLAN 99" .-> CORE
    CORE == "1G trunk · Et36 ↔ Gi0/13" ==> ACC
    RTR -- "Path A · Gi0/0/0 ↔ Et13" --> CORE
    RTR -- "Path B · Gi0/0/1 ↔ Gi0/11" --> ACC
    RTR -. "Mgmt VRF · VLAN 99" .-> CORE
    ADM -. "VLAN 99" .-> CORE
```

Solid lines carry data, thick lines are 802.1Q trunks and dotted lines are management-only. Full detail is in [docs/network-design.md](docs/network-design.md) and [docs/physical-layout.md](docs/physical-layout.md).

---

## Build progress

| Phase | Scope | Status |
|---|---|---|
| 1 | Rack, cabling, patch panel, power | ✅ Complete |
| 2 | Core and access switching: VLANs, trunks, Rapid PVST+, LLDP, SSH hardening | ✅ Complete |
| 3 | Server: firmware, IMM2 out-of-band management, RAID controller in JBOD mode, 10G uplink | ✅ Complete |
| 4 | Proxmox VE installed on a ZFS mirror | ✅ Complete |
| 5 | Proxmox networking: management, VLAN-aware trunk and WAN bridges | 🔄 In progress |
| 6 | OPNsense: inter-VLAN routing, NAT, DHCP, DNS, firewall policy | ⏳ Planned |
| 7 | Remote access VPN (Tailscale / WireGuard) | ⏳ Planned |
| 8 | Routing lab: OSPF, then BGP, between the ISR and the Arista core | ⏳ Planned |
| 9 | Security monitoring: Suricata + ELK SIEM | ⏳ Planned |
| 10 | Network automation and source of truth | ⏳ Planned |

See [docs/build-log.md](docs/build-log.md) for what was done in each phase.

---

## Planned end state

| Service | Role | Network |
|---|---|---|
| **OPNsense** | Firewall, inter-VLAN router, NAT, DHCP, DNS, Suricata IDS/IPS | WAN + all VLAN gateways |
| **Tailscale / WireGuard** | Remote access to the lab, no ports exposed to the internet | Management |
| **ELK Stack** | SIEM: firewall, IDS, switch and hypervisor logs | Servers (VLAN 100) |
| **NetBox** | Source of truth: devices, cabling, IP addressing | Servers (VLAN 100) |
| **Ansible control node** | Configuration management for the switches and router | Servers + management |
| **AWX (on k3s)** | Web UI and scheduling for automation jobs | Servers (VLAN 100) |
| **Kali + lab targets** | Contained attack and detection practice | Lab (VLAN 30) |

Details and resource planning: [docs/planned-services.md](docs/planned-services.md).

---

## CCNP ENCOR coverage

| ENCOR domain | Where it's practiced in this lab |
|---|---|
| Architecture | Core / access design, out-of-band management, virtualization host |
| Virtualization | Proxmox VE (KVM), virtual bridges, VLAN-aware networking |
| Infrastructure: Layer 2 | 802.1Q trunking, Rapid PVST+ root placement, LLDP/CDP, VTP transparent |
| Infrastructure: Layer 3 | Inter-VLAN routing, OSPF with dual-path failover, eBGP |
| Infrastructure: IP services | NAT, DHCP, DNS, management VRF |
| Network assurance | Syslog to ELK, IDS alerting |
| Security | Device hardening, segmentation, firewall policy, VPN-only management |
| Automation | Arista eAPI, Ansible, NetBox (later phases) |

---

## Documentation

| Document | Contents |
|---|---|
| [Hardware](docs/hardware.md) | Every device, its role, and why it was chosen |
| [Network design](docs/network-design.md) | VLANs, IP plan, port assignments, protocols |
| [Physical layout](docs/physical-layout.md) | Cabinet layout, cable schedule, patch panel, power |
| [Server and storage](docs/server.md) | x3650 M5, IMM2, RAID controller, ZFS, Proxmox networking |
| [Planned services](docs/planned-services.md) | The VMs and software the finished lab will run |
| [Build log](docs/build-log.md) | Dated progress notes |

---

## Security approach

- All management interfaces (switches, router, IMM2, Proxmox) live on an isolated management VLAN.
- Nothing in the lab is exposed to the internet. Remote access will be VPN-only.
- Retired equipment no longer receives firmware updates, which is the main reason management is isolated.
- This repository contains no credentials, public IP addresses or device serial numbers. Configurations will be sanitized before they're published.
