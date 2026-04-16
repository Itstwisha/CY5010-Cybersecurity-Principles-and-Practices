# In-Class Task — iptables INPUT Filtering

## Objective
Configure iptables INPUT chain rules on a Docker container (endpoint client) with default DROP policy.

## Rules Configured

```bash
# Default policy — deny all
iptables -P INPUT DROP

# Allow loopback (always required)
iptables -A INPUT -i lo -j ACCEPT

# Allow DNS responses (UDP and TCP port 53 from localhost)
iptables -A INPUT -p udp -s localhost --sport domain -j ACCEPT
iptables -A INPUT -p tcp -s localhost --sport domain -j ACCEPT

# Allow SSH return traffic from webserver (port 17001, established)
iptables -A INPUT -p tcp -s webs_sharma.twi.project4 --sport 17001 \
  -m state --state ESTABLISHED -j ACCEPT

# Allow HTTP return traffic from webserver (established)
iptables -A INPUT -p tcp -s webs_sharma.twi.project4 --sport http \
  -m state --state ESTABLISHED -j ACCEPT

# Allow HTTPS return traffic from anywhere (established)
iptables -A INPUT -p tcp --sport https \
  -m state --state ESTABLISHED -j ACCEPT
```

## What Was Verified
| Test | Result |
|------|--------|
| SSH to 172.18.0.3:17001 | ✓ Allowed |
| HTTP to web_sharma.twi | ✓ Allowed |
| HTTPS to google.com | ✓ Allowed |
| SSH to login.ccs.neu.edu:22 | ✗ Blocked (timed out) |
| HTTP to neverssl.com | ✗ Blocked |

## Key Concepts
- **INPUT chain with default DROP** = deny-all-permit-by-exception (most secure baseline)
- **ESTABLISHED state on INPUT** = allows return traffic for connections I initiated outbound
- Rules are matched top-to-bottom — first match wins
- Stateful rules do NOT need to be symmetrical

## Professor's Endpoint Scenario (exam prep)
```bash
# Client users can SSH to NEU network servers on port 17001
iptables -A INPUT -p tcp -s 129.10.0.0/16 --sport 17001 \
  -m state --state ESTABLISHED -j ACCEPT

# Client users can access webserver (HTTP return)
iptables -A INPUT -p tcp --sport 80 \
  -m state --state ESTABLISHED -j ACCEPT

# Client users can access internet HTTPS only
iptables -A INPUT -p tcp --sport 443 \
  -m state --state ESTABLISHED -j ACCEPT
```
