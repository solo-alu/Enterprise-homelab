# Hardware

Almost everything in the lab is retired enterprise equipment. Businesses replace gear every 5 to 7 years, so working equipment is available at a fraction of its original price. The selection rule was: **old enough to be affordable, new enough to run current software.** That ruled out DDR3-era servers and older switch and router models, which can't run current operating systems or exam-relevant features.

## Inventory

| Device | Hostname | Role | OS | Status |
|---|---|---|---|---|
| Arista DCS-7010T-48 | `core-sw01` | Layer 3 core switch | Arista EOS | ✅ Configured |
| Cisco WS-C3560CX-12TC-S | `access-sw01` | Access switch | Cisco IOS | ✅ Configured |
| Cisco ISR 4321 | `lab-rtr01` | Routing lab router | Cisco IOS XE | ✅ Rack-mounted, configuration pending |
| Lenovo System x3650 M5 | `pve01` | Virtualization host | Proxmox VE 9 | ✅ Installed |
| Mellanox ConnectX-3 Pro | — | 10G server uplink (dual SFP+) | — | ✅ Installed |
| 12U wall-mount cabinet | — | Patch panel, cable manager, rear-mounted PDU | — | ✅ Built |

---

## Arista 7010T-48 (core)

- 48× 1G RJ45 ports and 4× 10G SFP+ ports
- Layer 3 capable: SVIs, static routing, OSPF and BGP
- **Why Arista:** Arista EOS is widely used in data center and cloud networks and has a JSON API (eAPI), which makes it a good automation target. Running Arista alongside Cisco gives the lab real multi-vendor interoperability.
- **Why it's the core:** it has the 10G SFP+ ports the server needs, so all VLANs converge here.

## Cisco Catalyst 3560-CX-12TC-S (access)

- 12× 1G RJ45 access ports, 2× 1G RJ45 uplinks, 2× 1G SFP uplinks
- Compact and fanless, so it's silent and fits the shallow cabinet
- **Why Cisco here:** the CCNP ENCOR exam is built around Cisco IOS, so the lab needs real IOS hardware.
- **Known limits:** uplinks are 1G only (no 10G) and it has no PoE. Neither matters for its role.

## Cisco ISR 4321 (routing lab)

- 2× 1G WAN/LAN ports and a dedicated management port (Gi0) in its own management VRF
- Runs IOS XE, the same OS family as current Cisco enterprise routers
- **Why it's off the internet path:** its forwarding throughput is licensed at 50 to 100 Mbps, which would bottleneck a gigabit internet connection. For OSPF, BGP, NAT and QoS practice, throughput doesn't matter.
- **Design:** two links to the core, one direct to the Arista and one through the Cisco access switch, so routing failover can be tested by unplugging a cable.

## Lenovo System x3650 M5 (virtualization host)

- 2× Intel Xeon E5-2650 v4: 24 cores and 48 threads total
- 40 GB DDR4 ECC registered memory, with 24 DIMM slots for future expansion
- 2× SATA SSDs, RAID controller in JBOD mode, ZFS mirror
- Hot-swap drive bays and dual redundant power supplies
- **IMM2** (Integrated Management Module) for out-of-band management
- **Why this server:** a mini PC would be quieter, but it can't hold enough RAM for the later phases, can't take a 10G NIC and has no out-of-band management. This was originally an IBM security appliance, purchased used and repurposed.
- **Why the 10G NIC:** every VM shares the server's link to the switch, and traffic routed between VLANs crosses that link twice (in to the firewall and back out). The onboard ports are 1G, so a 10G uplink removes that bottleneck.

## Physical layer

- **Patch panel:** long cable runs terminate on the back; short patch cords connect the front to switch ports, so the switch ports themselves don't wear out.
- **Horizontal cable manager** between the patch panel and switches.
- **PDU** mounted on the rear rails, because every device's power inlet is on the back.
- **10G DAC cable** for the server uplink: copper with SFP+ connectors built in, cheaper and lower power than optics for runs inside a rack.

---

## Planned hardware

| Item | Purpose |
|---|---|
| Rackmount UPS (pure sine wave) + NUT | Clean shutdown of the server and switches during outages |
| Dedicated firewall appliance (N100-class, 4× Intel i226) | Move OPNsense off the server so internet access doesn't depend on the hypervisor |
| Wireless access point | Wireless access to the lab VLANs |
| Additional RAM | Room for the container platform phases |
