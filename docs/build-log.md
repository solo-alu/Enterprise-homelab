# Build log

Progress notes, newest first.

---

## November 2026: Proxmox VE installed

- Installed **Proxmox VE 9** on a **ZFS mirror** across both SSDs.
- Management on onboard Eth1 (`vmbr0`, 10.10.99.21); WAN and 10G trunk ports identified for later bridges.
- **Boot media:** the server's UEFI firmware couldn't read the hybrid-ISO layout of a directly written USB installer. Switched to **Ventoy**, which provides a standard FAT EFI partition and loads the ISO from it.
- **Storage controller:** the factory configuration hid the drives from the OS. Cleared the old configuration and set the controller to **JBOD mode**, so ZFS manages the disks directly.

## November 2026: Server bring-up

- Installed the **Mellanox ConnectX-3 Pro** and connected it to Arista Et50 with a 10G DAC.
- Mounted the SSDs in hot-swap bays.
- Configured the **IMM2** on the management VLAN (10.10.99.20) and used its HTML5 remote console for all firmware work.
- Updated firmware. Traced memory and CPU errors in the POST and IMM event logs to one DIMM, reseated it and verified all 40 GB was healthy.

## November 2026: Switching

- Configured **core-sw01** (Arista EOS) and **access-sw01** (Cisco IOS) from factory defaults:
  - VLANs 10, 20, 30, 40, 99, 100
  - 802.1Q trunk between Arista Et36 and Cisco Gi0/13
  - Rapid PVST+ with the Arista as root bridge (priority 4096)
  - LLDP on both platforms; VTP transparent on the Cisco
  - SSH v2 with local accounts, management SVIs on VLAN 99
  - All unused ports shut down
  - Arista eAPI enabled; Zero Touch Provisioning disabled
- **Design change:** the 3560-CX's SFP ports are 1G only, so the core-to-access trunk uses copper instead of a 10G DAC.
- Verified trunking, VLAN membership and neighbor discovery with `show interfaces trunk`, `show vlan` and `show lldp neighbors`.

## November 2026: Physical build

- Built the 12U wall cabinet: patch panel, horizontal cable manager, switches, rack-mounted ISR, rear-rail PDU.
- Terminated and tested Cat6 runs.
- Documented every port and cable (see [physical-layout.md](physical-layout.md)).
