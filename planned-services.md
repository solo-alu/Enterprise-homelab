# Planned services

The software the finished lab will run, in build order. Each service will get its own documentation, configuration and write-up when it's built and tested.

## Virtual machines

| # | VM / service | Role | VLAN | Planned vCPU / RAM |
|---|---|---|---|---|
| 1 | **OPNsense** | Firewall, inter-VLAN routing, NAT, DHCP, Unbound DNS | WAN + trunk (all VLANs) | 4 / 8 GB |
| 2 | **Tailscale / WireGuard** | VPN-only remote access to management and services | Management | OPNsense plugin |
| 3 | **Ansible control node** (Ubuntu Server) | Configuration management for Arista EOS, Cisco IOS and IOS XE | 100 + 99 | 2 / 4 GB |
| 4 | **ELK Stack** (Elasticsearch, Logstash, Kibana) | SIEM for firewall, IDS, switch and hypervisor logs | 100 | 4 / 12 GB |
| 5 | **Kali Linux** + vulnerable targets | Contained attack simulation to generate detections | 30 | 2 / 4 GB + 1 / 2 GB per target |
| 6 | **NetBox** | Source of truth: devices, cabling, IPAM, VLANs | 100 | 2 / 4 GB |
| 7 | **AWX on k3s** | Web interface and scheduling for Ansible jobs | 100 | 4 / 8 GB |

Resource figures are planning estimates and will be adjusted as services are deployed.

## Network-side features

| Feature | Where | Purpose |
|---|---|---|
| Suricata IDS/IPS | OPNsense | Intrusion detection, alerts shipped to ELK |
| Firewall policy per VLAN | OPNsense | Enforces the access matrix in [network-design.md](network-design.md) |
| Syslog from network devices | Arista, Cisco, ISR → ELK | Centralized logging and change visibility |
| OSPF and BGP | ISR ↔ Arista | CCNP ENCOR routing practice with path failover |
| Arista eAPI | core-sw01 | Structured, API-driven automation |
| Configuration backups to Git | Ansible | Version-controlled, sanitized device configs |

## How the pieces connect

```mermaid
flowchart LR
    subgraph NET["Network devices"]
        A["Arista core"]
        C["Cisco access"]
        R["ISR router"]
    end

    FW["OPNsense<br/>+ Suricata"]
    ELK["ELK SIEM"]
    ANS["Ansible / AWX"]
    NB["NetBox"]
    KALI["Kali + targets<br/>(VLAN 30)"]

    NET -- "syslog" --> ELK
    FW -- "firewall + IDS logs" --> ELK
    KALI -- "simulated attacks" --> FW
    ANS -- "SSH / eAPI" --> NET
    NB -- "inventory + IPs" --> ANS
```

## Later phases

| Item | Purpose | Prerequisite |
|---|---|---|
| Dedicated OPNsense appliance | Keep internet access independent of the hypervisor | Hardware purchase |
| UPS + NUT | Automatic, clean shutdown on power loss | Hardware purchase |
| VM backups | Recovery from deletion or failure | Separate backup storage |
| Wireless access point | Wireless clients on the Trusted, IoT and Guest VLANs | Hardware purchase |
| OKD (OpenShift) + MetalLB in BGP mode | Container platform, with load-balancer IPs advertised over BGP | RAM upgrade |
| Proxmox cluster + Ceph | Highly available shared storage | Two more nodes and 10G networking |
