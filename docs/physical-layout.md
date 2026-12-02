# Physical layout

## Cabinet

A 12U wall-mount cabinet holds the network equipment. The server is about 29" deep, too deep for the cabinet, so it sits outside it.

| Position | Equipment |
|---|---|
| Front | Patch panel |
| Front | Horizontal cable manager |
| Front | Arista 7010T-48 (core) |
| Front | Cisco 3560-CX (access) |
| Front | Cisco ISR 4321 (routing lab) |
| Rear rails | PDU (power inlets on every device are at the back) |
| Spare | Airflow and future expansion |

**Design notes**

- **Patch panel as the boundary:** long runs terminate on the back of the panel; short 1 ft patch cords connect panel ports to switch ports.
- **Power on the rear rails:** shorter power runs, and power cables stay out of the front patching area.
- **Server power:** the server's dual power supplies connect directly to separate outlets for now and will move to a UPS.

---

## Cable schedule

| From | To | Cable | Carries |
|---|---|---|---|
| ISP gateway LAN | Server onboard Eth2 | Cat6, direct | WAN for OPNsense. Never touches a switch, so home and lab traffic stay separate. |
| Server Mellanox port 1 | Arista Et50 | 10G SFP+ DAC | 802.1Q trunk: VLANs 10, 20, 30, 40, 99, 100 |
| Server IMM2 | Patch panel 17 → Arista Et41 | Cat6 + patch | VLAN 99, out-of-band management |
| Server onboard Eth1 | Patch panel 18 → Arista Et42 | Cat6 + patch | VLAN 99, Proxmox management |
| Arista Et36 | Cisco Gi0/13 | Copper patch, 1G | 802.1Q trunk: all lab VLANs |
| ISR Gi0 | Arista Et43 | Cat6 | VLAN 99, router management |
| ISR Gi0/0/0 | Arista Et13 | Cat6 | Routing path A |
| ISR Gi0/0/1 | Cisco Gi0/11 | Cat6 | Routing path B |
| Admin laptop | Arista Et44 | Patch | VLAN 99, build and admin access |

**Why the core-to-access trunk is copper:** the 3560-CX's SFP ports are 1G only, so a 10G DAC can't link there. A 1G copper trunk uses the switch's full uplink speed.

---

## Server rear ports

| Port | Used for |
|---|---|
| IMM2 (dedicated management) | Out-of-band management, VLAN 99 |
| Onboard Eth1 | Proxmox management bridge (`vmbr0`) |
| Onboard Eth2 | OPNsense WAN bridge (`vmbr2`) |
| Onboard Eth3–4 | Unused |
| Mellanox port 1 | 10G VLAN-aware trunk bridge (`vmbr1`) |
| Mellanox port 2 | Unused (spare 10G) |
| Dual power supplies | Separate outlets, future UPS |
