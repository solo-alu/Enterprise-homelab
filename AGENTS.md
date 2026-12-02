# AGENTS.md

Instructions for AI coding agents (Claude, Copilot, Cursor, Codex and similar) and for any human contributor working in this repository. Read this file in full before making changes. When this file and another document disagree, **this file wins** for rules and conventions, and the **canonical facts** section below wins for technical details.

---

## 1. What this repository is

This is the public documentation for a **multi-vendor enterprise network homelab**, built from retired enterprise hardware. It serves three purposes:

1. **Portfolio:** it's linked from the owner's resume and LinkedIn, so recruiters and hiring managers read it. Accuracy and professionalism matter more than volume.
2. **Study record:** it documents hands-on practice for **Cisco CCNP Enterprise (ENCOR 350-401)**.
3. **Reference:** it's the single place where the lab's design (VLANs, IP plan, port maps, cabling) is written down.

The repository is **incremental by design**. It grows one phase at a time, and only work that has actually been built and verified gets published as complete.

---

## 2. Current state (v0.1: design and hardware)

**Published now:**
- The physical build: hardware, cabinet layout, cabling and port maps
- The network design: VLANs, IP plan, protocols and traffic flows
- Server and storage design: IMM2, JBOD, ZFS mirror and Proxmox bridges
- The **planned** end state: the VMs and services the lab will run
- A dated build log

**Intentionally NOT published yet. Do not add these until the owner asks:**
- Ansible playbooks, roles, inventories or `ansible.cfg`
- Python, Bash or any other scripts
- CI workflows (`.github/workflows/`), linters or pre-commit hooks
- Device configuration files (running-configs, startup-configs, OPNsense XML exports)
- Docker Compose files, Kubernetes manifests or Terraform

**Why:** the owner has not built or tested these yet. Publishing code that hasn't been used would misrepresent the work. Future phases will add them once they exist and work.

If a task seems to require any of the above, **stop and ask the owner** instead of creating placeholder or example code.

---

## 3. Repository layout

```
enterprise-homelab/
├── AGENTS.md                 ← this file
├── README.md                 ← portfolio front page: summary, topology, progress, end state
├── .gitignore                ← blocks secrets and raw configs
└── docs/
    ├── hardware.md           ← inventory, roles, selection rationale, planned hardware
    ├── network-design.md     ← VLAN/IP plan, port assignments, protocols, traffic flows
    ├── physical-layout.md    ← cabinet, cable schedule, server rear ports
    ├── server.md             ← x3650 M5, IMM2, RAID/JBOD/ZFS, Proxmox bridges
    ├── planned-services.md   ← VMs and software for the finished lab
    └── build-log.md          ← dated progress entries, newest first
```

**Rules:**
- All documentation other than `README.md` and `AGENTS.md` lives in **`docs/`**. The README links use `docs/<file>.md` paths. Moving a doc to the repository root breaks every link (this has happened before).
- File names are **lowercase, hyphen-separated**, with a `.md` extension.
- Do not create new top-level folders unless a phase requires them (see section 9).
- Do not rename existing files without updating every link that points to them.

---

## 4. Canonical facts

These values are the source of truth. Every document must agree with them. If you change one, update it **everywhere** it appears (see section 8 for how to find them).

### 4.1 Devices

| Device | Hostname | Role | OS | Status |
|---|---|---|---|---|
| Arista DCS-7010T-48 | `core-sw01` | Layer 3 core switch | Arista EOS | Configured |
| Cisco WS-C3560CX-12TC-S | `access-sw01` | Access switch | Cisco IOS | Configured |
| Cisco ISR 4321 | `lab-rtr01` | Routing lab router | Cisco IOS XE | Rack-mounted, configuration pending |
| Lenovo System x3650 M5 | `pve01` | Virtualization host | Proxmox VE 9 | Installed |
| Mellanox ConnectX-3 Pro | — | Dual-port 10G SFP+ server uplink | — | Installed |

### 4.2 Server specifics

- CPU: 2× Intel Xeon E5-2650 v4, 24 cores / 48 threads
- Memory: **40 GB** DDR4 ECC RDIMM, 24 slots (all memory healthy after a DIMM reseat)
- Storage: 2× SATA SSD, RAID controller in **JBOD mode**, **ZFS mirror** (RAID1) created by the Proxmox installer
- Out-of-band management: IMM2 with HTML5 remote console
- Installer media: Ventoy (the firmware couldn't read a directly written hybrid ISO)

### 4.3 VLANs

| VLAN | Name | Subnet |
|---|---|---|
| 10 | Trusted | 10.10.10.0/24 |
| 20 | IoT | 10.10.20.0/24 |
| 30 | Lab | 10.10.30.0/24 |
| 40 | Guest | 10.10.40.0/24 |
| 99 | Management | 10.10.99.0/24 |
| 100 | Servers | 10.10.100.0/24 |
| 31 | Transit A (planned) | 10.10.31.0/30 |
| 32 | Transit B (planned) | 10.10.32.0/30 |

Convention: the third octet equals the VLAN ID, and the gateway is always `.1`. VLAN 1 is unused on purpose.

### 4.4 Management addresses (VLAN 99)

| Address | Device |
|---|---|
| 10.10.99.1 | OPNsense (planned) |
| 10.10.99.11 | core-sw01 |
| 10.10.99.12 | access-sw01 |
| 10.10.99.13 | lab-rtr01 (VRF Mgmt-intf) |
| 10.10.99.20 | x3650 M5 IMM2 |
| 10.10.99.21 | pve01 |

### 4.5 Key links and ports

| Link | Endpoints | Type |
|---|---|---|
| Core ↔ access trunk | Arista Et36 ↔ Cisco Gi0/13 | 1G copper, 802.1Q, VLANs 10,20,30,40,99,100 |
| Server trunk | Mellanox port 1 ↔ Arista Et50 | 10G SFP+ DAC, 802.1Q, same VLANs |
| IMM2 | Patch panel 17 → Arista Et41 | VLAN 99 |
| Proxmox management | Server Eth1 → patch panel 18 → Arista Et42 | VLAN 99, `vmbr0` |
| ISR management | ISR Gi0 → Arista Et43 | VLAN 99 |
| Admin laptop | Arista Et44 | VLAN 99 |
| Routing path A | ISR Gi0/0/0 ↔ Arista Et13 | VLAN 30, moving to 31 |
| Routing path B | ISR Gi0/0/1 ↔ Cisco Gi0/11 | VLAN 30, moving to 32 |
| WAN | ISP gateway → server Eth2 | `vmbr2`, OPNsense WAN |

### 4.6 Switching and routing parameters

- Spanning tree: Rapid PVST+ on both switches; the Arista is root at priority 4096
- Cisco: VTP transparent, LLDP enabled explicitly, SSH v2 only
- Arista: eAPI enabled, Zero Touch Provisioning disabled
- Planned BGP: Arista **AS 65000** (10.10.31.1, 10.10.32.1); ISR **AS 65001** (10.10.31.2, 10.10.32.2, Loopback0 172.16.1.1/32)
- Cisco 3560-CX interface naming is `Gi0/x` (standalone switch), **not** `Gi1/0/x`

### 4.7 Proxmox bridges

| Bridge | Port | IP | Purpose | Status |
|---|---|---|---|---|
| `vmbr0` | Eth1 | 10.10.99.21/24 | Management | Created |
| `vmbr1` | Mellanox port 1 | none | VLAN-aware trunk | Planned |
| `vmbr2` | Eth2 | none | OPNsense WAN | Planned |

### 4.8 Build phases

| Phase | Scope | Status |
|---|---|---|
| 1 | Rack, cabling, patch panel, power | Complete |
| 2 | Core and access switching | Complete |
| 3 | Server bring-up, IMM2, JBOD, 10G uplink | Complete |
| 4 | Proxmox VE on a ZFS mirror | Complete |
| 5 | Proxmox networking (bridges) | In progress |
| 6 | OPNsense | Planned |
| 7 | Remote access VPN | Planned |
| 8 | Routing lab: OSPF, then BGP | Planned |
| 9 | Suricata + ELK SIEM | Planned |
| 10 | Automation and source of truth (Ansible, NetBox, AWX) | Planned |

---

## 5. Security and privacy rules (mandatory)

This repository is **public**. Treat every commit as permanent, because Git history keeps deleted content.

### 5.1 Never commit
- Passwords, enable secrets, password hashes, SNMP community strings, pre-shared keys, API tokens, TACACS or RADIUS keys
- SSH private keys, TLS certificates and private keys, Ansible Vault passwords
- Default or real credentials for any device, **including the IMM2 factory defaults**
- **Public IP addresses**, the home network's real addressing, or Wi-Fi names and passwords
- **MAC addresses**, serial numbers, asset tags, service tags or license keys
- The owner's **email address, phone number, home location or city**, or descriptions of rooms or floor plans
- The **ISP's name**: write "ISP gateway" instead
- Purchase prices, seller names or receipts
- Screenshots or photos that show any of the above (check labels, browser tabs and address bars)

### 5.2 Allowed
- The private `10.10.x.x` lab addressing in section 4
- Hostnames, interface names, VLAN IDs, private AS numbers (64512–65534)
- Hardware models and general specifications

### 5.3 Sanitizing device configurations (future phases)
When configs are eventually published, they must be sanitized first:
- Replace every secret with `<REDACTED>`; this covers lines starting with `username`, `enable secret`, `snmp-server community`, `crypto` key material, `key-string`, `password`, `secret` and `pre-shared-key`.
- Remove certificate blocks (`crypto pki certificate chain`, `-----BEGIN ... -----`).
- Remove banners that contain personal information.
- Keep raw configs in the git-ignored `backups/` or `raw-configs/` folders, and commit only the sanitized copy.
- Before committing, search for leftovers: `grep -rniE "secret|password|community|key-string|BEGIN " configs/`

### 5.4 Network exposure
Never document, suggest or configure anything that exposes the IMM2, Proxmox, switch or router management interfaces to the internet. The retired hardware no longer receives security updates. Remote access is **VPN only**.

### 5.5 If you find sensitive data
Stop and tell the owner. Don't just delete it in a new commit, because it stays in history; history rewriting is the owner's decision.

---

## 6. Writing style

### 6.1 Audience
Write for a **technical hiring manager** skimming in two minutes, and for a **network engineer** reading in depth. Explain *why* a design choice was made, not only *what* was done.

### 6.2 Tone
- Plain, direct and factual. No marketing language ("cutting-edge", "robust", "seamless", "leverage").
- Use the **active voice** and **present tense** for what exists ("The Arista is the root bridge"), and say **"planned"** explicitly for what doesn't exist yet.
- **Never claim work that hasn't been done.** If something is planned, it must be labeled planned in every place it appears.
- Don't invent specifications, results, benchmarks or numbers. If a value is unknown, leave it out or ask.

### 6.3 Describing problems in the build log
Frame issues as **engineering decisions and resolutions**, not failures. State the constraint discovered and what was done about it.

- ✅ "The 3560-CX's SFP ports are 1G only, so the core-to-access trunk uses copper."
- ❌ "The DAC didn't work and the port kept err-disabling, so I gave up on it."

Keep each entry short: what was done, any constraint found, how it was resolved and how it was verified.

### 6.4 Status labels
Use these consistently, exactly as written:

| Label | Meaning |
|---|---|
| ✅ Complete / Configured / Installed | Built **and** verified |
| 🔄 In progress | Actively being built |
| ⏳ Planned | Designed, not started |

### 6.5 Formatting
- GitHub-flavored Markdown.
- One `#` heading per file, then `##` and `###`. Don't skip levels.
- Use tables for inventories, port maps and plans; use prose for rationale.
- Put commands, interface names, hostnames and file paths in `backticks`.
- Use relative links (`docs/hardware.md` from the README, `network-design.md` from inside `docs/`). Never use absolute GitHub URLs for files in this repo.
- Use `→` for physical paths and flows, `↔` for links between two devices.
- Don't add emojis beyond the status labels.
- Spelling and terms: "Proxmox VE", "Arista EOS", "Cisco IOS", "IOS XE", "OPNsense", "ZFS", "IMM2", "802.1Q", "Rapid PVST+", "eAPI", "JBOD".

### 6.6 Diagrams
- Use **Mermaid** code blocks (`flowchart`), which GitHub renders natively. No image files unless the owner provides them.
- Keep node labels short; use `<br/>` for line breaks inside nodes.
- Line style convention: thick `==>` = 802.1Q trunk, solid `-->` = data link, dotted `-.->` = management only.
- Before committing a diagram change, validate it, for example with `mmdc -i diagram.mmd -o test.png` or the GitHub preview.

---

## 7. How to update the repository when a phase changes

When the owner finishes, starts or changes a phase, update **all** of these in the same commit:

1. **`README.md`**
   - the **Build progress** table status
   - the **At a glance** table, if hardware or software changed
   - the **Planned end state** table, if a service is now running
   - the **CCNP ENCOR coverage** table, if a topic is now practiced
   - the version line at the top (`v0.1` → `v0.2`, and so on) when a phase completes
2. **`docs/build-log.md`**: add a new entry **at the top**, headed `## <Month YYYY>: <short title>`.
3. **`docs/hardware.md`**: the inventory **Status** column.
4. **`docs/planned-services.md`**: move finished items from planned to running, and correct the resource figures to the real ones.
5. **`AGENTS.md`** (this file): sections 2, 4.1 and 4.8, plus any canonical fact that changed.
6. Any **diagram** affected by the change.

### Example: OPNsense comes online (phase 6)
- README: phase 6 → ✅ Complete; the OPNsense row in Planned end state shows as running; `.1` gateways are live.
- build-log: new top entry covering WAN on `vmbr2`, VLAN interfaces on `vmbr1`, DHCP, DNS, NAT and the firewall policy, plus verification (for example, pings and an internet test from each VLAN).
- network-design: remove "(planned)" from 10.10.99.1 and the gateway note.
- server.md: `vmbr1` and `vmbr2` → Created.
- AGENTS.md: update sections 2, 4.4, 4.7 and 4.8.

---

## 8. Consistency checks before every commit

Run these from the repository root and review the output:

```bash
# All docs are inside docs/ (should list six .md files)
ls docs/

# Every relative link points to a file that exists
grep -rhoE '\]\(([^)#]+\.md)' README.md docs/ | sed 's/](//' | sort -u

# Facts that must match everywhere
grep -rn "40 GB\|JBOD\|10.10.99\.\|Et36\|Et50\|Gi0/13\|AS 6500" --include=*.md .

# Sensitive data scan (should return nothing unexpected)
grep -rniE "password|secret|community|@gmail|serial|([0-9a-f]{2}:){5}[0-9a-f]{2}" --include=*.md . | grep -v AGENTS.md
```

Also check by eye:
- Nothing planned is described as done.
- Phase statuses match across README, hardware.md and this file.
- Interface names follow platform conventions: Arista `EtN`, Cisco 3560-CX `Gi0/N`, ISR `Gi0/0/N` and `Gi0`.

---

## 9. Future structure (create only when the phase is reached)

When the owner builds and tests these, the following layout is expected. **Do not create these folders early.**

```
configs/                       ← phase 6+: sanitized configs
  core-sw01/running-config.txt
  access-sw01/running-config.txt
  lab-rtr01/running-config.txt
  opnsense/README.md           ← described, not the raw XML export
labs/                          ← phase 8+: one folder per routing lab
  01-ospf-dual-path/README.md
  02-ebgp-peering/README.md
ansible/                       ← phase 10: only after playbooks have been run successfully
  inventory/
  playbooks/
  group_vars/                  ← secrets only through Ansible Vault, never in plain text
diagrams/                      ← only if image files are added
```

Each lab write-up in `labs/` should follow: **Objective → Topology → Configuration (sanitized) → Verification commands and output → What I learned.**

---

## 10. Commits and pull requests

- **Never push, merge or publish without the owner's explicit approval.** Prepare changes and let the owner review them.
- One logical change per commit.
- Commit message format: `<area>: <what changed>`, for example:
  - `docs: mark phase 5 complete, add Proxmox bridge details`
  - `build-log: add OPNsense deployment entry`
  - `readme: update ENCOR coverage for OSPF`
- Don't rewrite Git history unless the owner asks for it (for example, to remove leaked data).

---

## 11. Things agents must not do

- Don't add code, configs, CI or automation that the owner hasn't built and tested (section 2).
- Don't change the IP plan, VLAN IDs, hostnames or port assignments without the owner's instruction, and update every document if instructed.
- Don't move docs out of `docs/`.
- Don't add personal, location or ISP details (section 5).
- Don't fill gaps with guesses. Ask.
- Don't pad documents with generic networking tutorials. Explain only what's needed to understand *this* lab's design choices.
- Don't add badges, shields, emojis or decorative formatting beyond the status labels.

---

## 12. Glossary

| Term | Meaning in this lab |
|---|---|
| Core | `core-sw01`, the Arista where all VLANs converge |
| Access | `access-sw01`, the Cisco switch for end devices and lab links |
| Trunk | An 802.1Q link carrying multiple tagged VLANs |
| SVI | Switch virtual interface, the switch's own IP on a VLAN (for example, Vlan99) |
| IMM2 | The server's built-in out-of-band management controller (Lenovo's equivalent of iDRAC or iLO) |
| JBOD | RAID controller mode that passes each disk directly to the OS |
| ZFS mirror | Proxmox's software RAID1 with checksums, self-healing and snapshots |
| vmbr | A Proxmox Linux bridge (virtual switch) |
| Hairpinning | Inter-VLAN traffic entering and leaving the server on the same 10G link |
| Transit VLAN | A /30 point-to-point VLAN used only for router-to-router links |
| Management VRF | A separate routing table on the ISR so lab routing changes can't break management access |
