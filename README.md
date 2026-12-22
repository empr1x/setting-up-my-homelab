# Setting Up My Homelab

This repository documents the systems in my Proxmox homelab. Each guide has its own folder, with setup steps, screenshots, validation, and troubleshooting together on one page.

## My network

![Homelab network: home router to the OPNsense VM, then a VLAN-aware bridge carrying seven VLANs with one machine shown in each](docs/networking/images/00-homelab-network.png)

Everything runs on one Proxmox host with a single network card. OPNsense runs on it as a virtual machine and acts as the firewall and router between my home network and the lab. Inside Proxmox, a VLAN-aware bridge (`vmbr1`) takes the place of a physical managed switch and carries seven VLANs:

| VLAN | Network | Used for |
| --- | --- | --- |
| 10 | ai | AI tools and models |
| 20 | blue (SOC) | Security monitoring |
| 30 | cloud | Cloud and DevOps practice |
| 40 | deception | Decoy systems |
| 50 | guests | General use |
| 60 | targets | Deliberately vulnerable machines to attack |
| 70 | manager | Management and core services |

OPNsense hands out addresses with Dnsmasq, controls traffic with firewall rules and watches it with Suricata. I reach the lab remotely through Tailscale subnet routes, so no ports are opened on my home router.

## Guides

| Area | Guide | Covers |
| --- | --- | --- |
| Networking | [OPNsense VLANs with one NIC](docs/networking/README.md) | Internal VLAN bridge, six networks, DHCP, firewall rules, and remote access |
| Monitoring | [Prometheus and Grafana on Proxmox](docs/monitoring/README.md) | Exporters, dashboards, alerts, and troubleshooting |

Each guide's screenshots appear beside the relevant steps. Future guides, including Pi-hole, can be added in their own folder under `docs/` and linked here.
