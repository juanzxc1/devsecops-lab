# DevSecOps Home Lab

A 12-week hands-on project building a Security Operations Center (SOC) from scratch on a Debian 13 server.

## Hardware

- Fujitsu FMVNE7H6 | i5-3320M | 8GB RAM
- Debian 13 (Trixie) | XFCE desktop
- Single NIC (enp0s25)

## What's Running

- **Pi-hole** — Network-wide DNS ad blocking
- **nftables** — Kernel-level packet filtering with default deny
- **firewalld** — Zone-based firewall management with rich rules
- **Docker** — Container runtime for future SIEM stack

## Progress

| Week | Status | What I Built |
|------|--------|-------------|
| 1 | Done | nftables firewall ruleset, named sets, log analysis |
| 2 | In Progress | firewalld zones, rich rules, SSH hardening, logging |
| 3 | Upcoming | Suricata IDS |
| 4 | Upcoming | WireGuard VPN + Pi-hole over VPN |
| 5 | Upcoming | Grafana + Loki SIEM dashboard |
| 6 | Upcoming | Custom Python detection engine |
| 7 | Upcoming | Threat intelligence pipeline |
| 8 | Upcoming | Incident response playbooks |
| 9 | Upcoming | SOAR automation engine |
| 10 | Upcoming | Compliance scanner |
| 11 | Upcoming | Cloud security (AWS/Azure free tier) |
| 12 | Upcoming | Portfolio and career prep |

## Repo Structure

```
devsecops-lab/
  firewall/
    nftables.conf
    firewalld-rules.md
    nftables-vs-firewalld-vs-fortigate.md
    network-diagram.md
  ids/
  vpn/
  siem/
  detection-rules/
  automation/
  incident-playbooks/
  blog-posts/
```

## Technologies

Debian Linux, nftables, firewalld, Suricata, WireGuard, Pi-hole, Grafana, Loki, Docker, Python, Bash
