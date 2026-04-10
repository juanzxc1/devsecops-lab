# Firewall Comparison: nftables vs firewalld vs FortiGate

## Overview

| Feature | nftables | firewalld | FortiGate |
|---|---|---|---|
| Type | Kernel-level framework | Frontend for nftables | Enterprise appliance |
| Interface | CLI / config file | CLI (firewall-cmd) | GUI + CLI |
| Default deny | `policy drop` | Zone target setting | Implicit deny at bottom of policy |
| IP groups | Named sets | Rich rules with source address | Address objects / groups |
| Stateful inspection | `ct state established,related` | Built-in (automatic) | Session table |
| Zones | No zone concept | public, trusted, dmz, internal, etc. | WAN, LAN, DMZ, custom zones |
| Logging | `log prefix` added to rules manually | `--set-log-denied=all` | Log & Report section in GUI |
| Persistence | Config file loaded at boot | `--permanent` flag per rule | Saved in running config |
| Learning curve | Steep — must understand packet flow | Moderate — abstracts complexity | Low — GUI driven |
| Best for | Full control, deep learning | Easier day-to-day management | Enterprise / production networks |

## How They Work Together

On Linux, firewalld is a frontend that generates nftables rules under the hood. When you run `firewall-cmd --add-service=ssh`, firewalld translates that into nftables rules automatically. You can see this with `nft list ruleset` — the rules firewalld creates are visible there.

FortiGate is a completely separate platform. It runs its own OS (FortiOS) on dedicated hardware or VMs. The concepts are the same (zones, policies, address objects, logging) but the implementation is different.

## Concept Mapping

| Concept | nftables | firewalld | FortiGate |
|---|---|---|---|
| Allow SSH | `tcp dport 22 accept` | `--add-service=ssh` | Policy: LAN to WAN, service SSH, action Accept |
| Block an IP | `ip saddr 1.2.3.4 drop` | Rich rule with `drop` | Address object + deny policy |
| Group of IPs | Named set (`set blocked_ips`) | Multiple rich rules | Address group |
| Rate limiting | `limit rate 5/second` | Rich rule with `limit value="3/m"` | DoS policy / rate limiting |
| Log drops | `log prefix "drop: "` | `--set-log-denied=all` | Enable logging on deny policy |
| Default deny | `policy drop` on chain | Zone target: drop/reject | Implicit deny (last rule) |

## Key Takeaways

1. **nftables** gives you the most control but requires understanding every detail
2. **firewalld** is practical for daily management — easier syntax, zone-based thinking
3. **FortiGate** concepts (zones, policies, address objects) map directly to Linux firewalls
4. Learning nftables first makes firewalld and enterprise firewalls easier to understand
5. The fundamentals are the same everywhere — default deny, stateful inspection, least privilege
