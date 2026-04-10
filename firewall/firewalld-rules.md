# firewalld Configuration — Week 2

## Zone: public (default, active)

### Interface
- enp0s25

### General Services Allowed
- dhcpv6-client
- dns (port 53)
- http (port 80)
- https (port 443)

### Ports
- 8080/tcp

### Rich Rules

```
# Drop known test malicious IP range
rule family="ipv4" source address="203.0.113.0/24" drop

# Allow HTTPS only from local network
rule family="ipv4" source address="192.168.1.0/24" port port="443" protocol="tcp" accept

# SSH restricted to single machine only
rule family="ipv4" source address="192.168.1.3" service name="ssh" accept

# Allow HTTP only from local network
rule family="ipv4" source address="192.168.1.0/24" port port="80" protocol="tcp" accept
```

### Security Hardening
- SSH removed from general services — only accessible from 192.168.1.3 via rich rule
- Log denied traffic enabled: `firewall-cmd --set-log-denied=all`

### Key Decisions
- SSH was intentionally removed from the general services list to prevent network-wide access
- Only 192.168.1.3 (primary workstation) can SSH into the server
- HTTP and HTTPS restricted to local subnet only
- Logging confirmed working — caught rejected SSH attempt from 192.168.1.16 (phone)
