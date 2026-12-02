# Server and storage

## Lenovo System x3650 M5 (`pve01`)

| Component | Detail |
|---|---|
| CPU | 2× Intel Xeon E5-2650 v4, 24 cores / 48 threads |
| Memory | 40 GB DDR4 ECC RDIMM, 24 slots |
| Boot and VM storage | 2× SATA SSD, controller in JBOD mode, ZFS mirror |
| Network | 4× 1G onboard, 2× 10G SFP+ (Mellanox ConnectX-3 Pro) |
| Management | IMM2 with HTML5 remote console |
| Power | Dual redundant power supplies |
| Hypervisor | Proxmox VE 9 |

---

## Out-of-band management (IMM2)

The IMM2 is a small, separate computer built into the server with its own network port. It runs whenever the server has power, even when the server itself is off, and provides:

- remote power control
- hardware health sensors and an event log
- a remote console to see and control the screen, including firmware setup, from a browser
- virtual media for mounting install images remotely

Dell calls the equivalent feature iDRAC and HPE calls it iLO. The general term is **out-of-band management**: the server can be managed even when its operating system is down.

The IMM2 sits on the management VLAN only. Its firmware no longer receives updates, so it must never be reachable from the internet.

---

## Storage: RAID controller and ZFS

Both hardware RAID and ZFS protect data from a drive failure, but they shouldn't be stacked.

| | Hardware RAID | ZFS (used here) |
|---|---|---|
| Where it runs | On the RAID controller card | In the operating system |
| What the OS sees | One virtual disk | Each real disk |
| Detects silent corruption | No | Yes, every block is checksummed |
| Repairs from the good copy | No, can't tell which copy is right | Yes, self-heals from the mirror |
| Snapshots | No | Yes, instant |

**Configuration:** the RAID controller is set to **JBOD mode** (Just a Bunch Of Disks), so it passes each SSD straight through to Proxmox. Proxmox then builds a **ZFS mirror** (RAID1) across both. Either SSD can fail and every VM keeps running.

**Why not both:** if the controller builds the RAID and ZFS sits on top, ZFS sees one fake disk. It can no longer tell which drive is bad or repair from the good copy, and the controller's write cache can misreport what has actually been written.

**Notes:**
- ZFS uses spare RAM as a read cache (the ARC). Proxmox caps it so VMs keep their memory.
- **A mirror is not a backup.** A deleted VM is deleted on both drives. Backups to separate storage are part of a later phase.

---

## Proxmox networking

A Linux bridge is a virtual switch inside Proxmox. VMs connect to bridges the way physical devices connect to switch ports.

| Bridge | Physical port | IP | Purpose | Status |
|---|---|---|---|---|
| `vmbr0` | Onboard Eth1 | 10.10.99.21/24 | Proxmox management (web UI, SSH) | ✅ Created at install |
| `vmbr1` | Mellanox port 1 (10G) | none | VLAN-aware trunk carrying all lab VLANs to VMs | ⏳ Planned |
| `vmbr2` | Onboard Eth2 | none | OPNsense WAN, ISP-facing | ⏳ Planned |

VMs attach to `vmbr1` with a VLAN tag (for example, the SIEM VM tagged VLAN 100). OPNsense attaches to `vmbr1` untagged and handles every VLAN on its side, acting as the gateway for each one.
