# Lab 4 — Linux Proxy with iptables NAT

## What I Built
Configured a Linux VM as a network proxy/gateway using iptables NAT.  
Internal VM routes all internet traffic through the proxy.

## Architecture
```
Internal VM (192.168.x.x) → Proxy/Gateway (eth0 external, eth1 internal) → Internet
```

## Key Commands

### Enable IP forwarding
```bash
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
# Make persistent:
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
```

### NAT — MASQUERADE outbound traffic
```bash
# Replace internal VM's source IP with proxy's external IP
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

### Allow internal traffic to reach internet (port 443)
```bash
iptables -A FORWARD -p tcp --dport 443 -j ACCEPT
```

### Allow return traffic — the key rule
```bash
# ESTABLISHED,RELATED allows responses back without knowing server IP in advance
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

### Default DROP
```bash
iptables -P FORWARD DROP
```

### Save rules persistently
```bash
sudo apt install iptables-persistent
sudo iptables-save > /etc/iptables/rules.v4
```

### Verify connectivity (no credentials needed — just check port responds)
```bash
nc -zv cy5010.ccs.neu.edu 10020
```

## How Return Traffic Works Without Knowing Server IP
The `--ctstate ESTABLISHED,RELATED` rule uses the kernel's connection tracking table.  
When the internal VM sends a request, conntrack records the connection.  
When the server responds from an unknown IP, conntrack recognizes it as belonging to an existing connection → allows it through.  
This is what makes iptables a **stateful firewall** — no need for symmetrical rules.

## Concepts Demonstrated
- NAT (Network Address Translation) — MASQUERADE hides internal IPs
- Stateful packet inspection — ESTABLISHED,RELATED
- FORWARD chain — for routed/proxied traffic (not INPUT/OUTPUT)
- Default deny policy
