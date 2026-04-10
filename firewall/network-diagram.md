# Network Diagram — Home Lab

## Topology

```
[Internet]
    |
[Router / Gateway — 192.168.1.1]
    |
    |--- [Debian Server — 192.168.1.2]
    |       - Pi-hole (DNS filtering)
    |       - nftables (kernel firewall)
    |       - firewalld (zone-based firewall)
    |       - Docker (Portainer)
    |
    |--- [Workstation — 192.168.1.3]
    |       - Only device with SSH access to server
    |
    |--- [Device — 192.168.1.6]
    |       - mDNS traffic observed
    |
    |--- [Device — 192.168.1.8]
    |       - mDNS traffic observed
    |
    |--- [Phone — 192.168.1.16]
    |       - SSH attempt rejected by firewall
    |
    |--- [Work Laptop — 192.168.1.34]
    |       - NetBIOS broadcasts (Windows)
    |       - mDNS traffic observed
```

## DNS Flow

All devices → Router (192.168.1.1) → Pi-hole (192.168.1.2:53) → Upstream DNS

Pi-hole filters ads and trackers at the DNS level before resolving queries.

## Firewall Layers

1. **nftables** — kernel-level packet filtering (Week 1)
2. **firewalld** — zone-based management on top of nftables (Week 2)
3. **Pi-hole** — DNS-level filtering (pre-Week 1)

## Access Control

| Source | SSH | HTTP/HTTPS | DNS |
|---|---|---|---|
| 192.168.1.3 (workstation) | Allowed | Allowed | Allowed |
| 192.168.1.0/24 (local network) | Blocked | Allowed | Allowed |
| External / internet | Blocked | Blocked | Blocked |
