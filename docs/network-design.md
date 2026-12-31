# Network design

## VLAN and IP plan

Every VLAN uses `10.10.X.0/24`, where **X matches the VLAN ID**, and the gateway is always `.1`. You can read the VLAN straight from any address. VLAN 1 is deliberately unused.

| VLAN | Name | Subnet | Gateway | Purpose | Allowed to reach |
|---|---|---|---|---|---|
| 10 | Trusted | 10.10.10.0/24 | .1 | Personal devices | Internet, services, management (admin ports only) |
| 20 | IoT | 10.10.20.0/24 | .1 | Smart devices, often unpatched | Internet only |
| 30 | Lab | 10.10.30.0/24 | .1 | Test VMs, attack and target machines | Internet (restricted), SIEM for logging |
| 40 | Guest | 10.10.40.0/24 | .1 | Visitor devices | Internet only |
| 99 | Management | 10.10.99.0/24 | .1 | Switches, router, IMM2, Proxmox | Reached only from Trusted via SSH/HTTPS, or VPN |
| 100 | Servers | 10.10.100.0/24 | .1 | Lab services (SIEM, NetBox, automation) | Internet for updates; Trusted reaches web interfaces |
| 31 | Transit A (planned) | 10.10.31.0/30 | — | ISR ↔ Arista, direct path | Routing lab only |
| 32 | Transit B (planned) | 10.10.32.0/30 | — | ISR ↔ Arista, via access switch | Routing lab only |

Gateways (`.1`) will be OPNsense interfaces once the firewall is built.

### Management addressing (VLAN 99)

| Address | Device |
|---|---|
| 10.10.99.1 | OPNsense (planned) |
| 10.10.99.11 | core-sw01 (Arista) |
| 10.10.99.12 | access-sw01 (Cisco) |
| 10.10.99.13 | lab-rtr01 (ISR, management VRF) (planned) |
| 10.10.99.20 | x3650 M5 IMM2 |
| 10.10.99.21 | pve01 (Proxmox) |

---

## Port assignments

Every port has one job: **access** (one untagged VLAN, for an end device), **trunk** (many tagged VLANs, between network devices) or **shut down**.

### core-sw01 (Arista 7010T-48)

| Port(s) | Mode | VLAN(s) | Connected to | Notes |
|---|---|---|---|---|
| Et1–8 | Access | 10 | Trusted devices (future) | PortFast |
| Et9–12 | Access | 100 | Physical servers (future) | PortFast |
| Et13 | Access | 30 → 31 | ISR Gi0/0/0 | Becomes transit A for OSPF/BGP |
| Et14–16 | Access | 30 | Lab devices | PortFast |
| Et36 | Trunk | 10,20,30,40,99,100 | access-sw01 Gi0/13 | 1G copper; allowed list restricted to lab VLANs |
| Et41 | Access | 99 | Server IMM2 | Via patch panel |
| Et42 | Access | 99 | Server Eth1 (Proxmox management) | Via patch panel |
| Et43 | Access | 99 | ISR Gi0 (management) | |
| Et44 | Access | 99 | Admin laptop | |
| Et50 | Trunk | 10,20,30,40,99,100 | Server Mellanox port 1 | 10G SFP+ DAC |
| All others | Shut down | — | — | Unused ports disabled |

### access-sw01 (Cisco 3560-CX)

| Port(s) | Mode | VLAN(s) | Connected to | Notes |
|---|---|---|---|---|
| Gi0/13 | Trunk | 10,20,30,40,99,100 | core-sw01 Et36 | Uplink to the core |
| Gi0/11 | Access | 30 → 32 | ISR Gi0/0/1 | Becomes transit B |
| Gi0/1–10 | Access | 30 | Lab devices | Shut until used |
| Gi0/12, 0/14–16 | Shut down | — | — | |

### lab-rtr01 (ISR 4321), planned addressing

| Interface | Address | Purpose |
|---|---|---|
| Gi0 | 10.10.99.13/24 (VRF Mgmt-intf) | Management, isolated from lab routing |
| Gi0/0/0 | 10.10.31.2/30 | Path A to core (Arista 10.10.31.1) |
| Gi0/0/1 | 10.10.32.2/30 | Path B via access switch (Arista 10.10.32.1) |
| Loopback0 | 172.16.1.1/32 | Router ID and BGP test prefix |

**Why two /30 transit networks:** a router can't have two interfaces in the same subnet, so each path gets its own point-to-point network.
**Why a management VRF:** Gi0 has its own routing table, so breaking something in the routing lab never cuts off management access.

---

## Protocols in use

| Protocol | Layer | Where | Why |
|---|---|---|---|
| 802.1Q | 2 | Arista ↔ Cisco, Arista ↔ server | One link carries every VLAN |
| Rapid PVST+ | 2 | Both switches | Loop prevention, one tree per VLAN; the Arista is the root bridge (priority 4096) |
| PortFast + BPDU Guard | 2 | Access ports (planned) | Edge ports come up immediately; a port shuts down if a switch is plugged into it |
| LLDP | 2 | Arista, Cisco (ISR planned) | Vendor-neutral neighbor discovery (enabled explicitly on the Cisco, which ships with CDP only) |
| CDP | 2 | Cisco ↔ ISR (planned) | Cisco-to-Cisco discovery |
| VTP (transparent) | 2 | Cisco | VLANs are defined deliberately and can't be overwritten by another switch |
| SSH v2 | 7 | Arista, Cisco (ISR planned) | Encrypted management with local accounts |
| Arista eAPI | 7 | Arista | HTTPS/JSON API for automation |
| OSPF | 3 | ISR ↔ Arista (planned) | Dynamic routing with failover across two paths |
| BGP | 3 | ISR (AS 65001) ↔ Arista (AS 65000) (planned) | eBGP peering over the transit links |
| NAT, DHCP, DNS | 3/7 | OPNsense (planned) | Internet access and addressing for every VLAN |

---

## Traffic flows (target design)

**Internet:**
device → access or core switch → 10G trunk → OPNsense (firewall rules, NAT) → WAN → ISP gateway

**Between VLANs:**
device (VLAN 10) → Arista → 10G trunk → OPNsense (policy check) → same 10G trunk → service (VLAN 100).
The packet enters and leaves the server on the same link ("hairpinning"), which is why the server uplink is 10G.

**Management:**
admin device → VLAN 99 → switches, router, IMM2, Proxmox. After OPNsense is built, access is allowed only from the Trusted VLAN or the VPN.

**Logging (planned):**
OPNsense, Suricata, switches and Proxmox → syslog / Beats → ELK (VLAN 100) → Kibana dashboards and alerts.

**Routing lab (planned):**
```
ISR Gi0/0/0 ── VLAN 31 ── Arista                    (path A, direct)
ISR Gi0/0/1 ── VLAN 32 ── Cisco ══ trunk ══ Arista   (path B)
```
OSPF adjacencies form on both paths; removing one link shifts traffic to the other.
