# Network Security — My Notes

## Four Threat Categories
| Threat | What it means | Example |
|--------|---------------|---------|
| Interception | Unauthorized viewing | Eavesdropping, wiretapping |
| Modification | Unauthorized change | Packet tampering, replay attack |
| Fabrication | Unauthorized creation | Injecting fake packets |
| Interruption | Preventing authorized access | DoS, DDoS |

---

## DoS Attack Types

| Attack | How it works | Key detail |
|--------|-------------|------------|
| Ping flood | Overwhelm with ICMP echo requests | Hard to detect — ICMP has no flow control |
| Smurf | Broadcast ICMP with victim's spoofed IP | All hosts reply to victim |
| SYN flood | Many SYN packets, never complete handshake | Exhausts server **memory** (connection table), not bandwidth |
| Teardrop | Overlapping conflicting packet fragments | Cannot be reassembled → OS crash |
| DNS spoofing | Poison DNS cache → redirect to attacker IP | Causes DoS + phishing |
| Session hijacking | Inject into TCP stream using sequence numbers | Sends RST to real sender |
| Amplification | Spoofed small request → large response to victim | CharGEN, NTP, SNMP |
| DDoS | Botnets (Trojans on zombie machines) | Multiplied volumetric attack |

> **Key exam point:** SYN flood exhausts server **memory** (connection state table), not bandwidth.

---

## Firewall Types

| Type | What it checks | Key property |
|------|---------------|--------------|
| Packet-filtering (stateless) | Source/dest IP, port, protocol — per packet | No memory of connections |
| Stateful inspection | TCP connection state (SYN/ACK/FIN) + sequence numbers | Tracks connection table |
| Application proxy | Layer 7 — understands application protocol | Two TCP connections: client↔proxy↔server |
| Circuit-level gateway | Connection itself, between network and app layers | Does not support end-to-end TCP; used for VPN |
| Personal/host-based | Single machine's traffic | Requires OS to be running |

### Firewall as Reference Monitor
Three required properties:
1. **Always invoked** — cannot be bypassed
2. **Tamperproof** — cannot be modified
3. **Small and simple** — verifiable for correctness

### What Firewalls Cannot Do
- Cannot inspect encrypted traffic
- Cannot protect data outside the perimeter
- Do not need symmetrical rules (stateful tracks return traffic automatically)

---

## IPSec vs TLS

| | TLS | IPSec (VPN) |
|--|-----|-------------|
| Layer | Application/Transport | Network |
| Scope | One application's traffic | All traffic between two points |
| Transparency | App must be TLS-aware | Transparent to apps |
| Best for | Securing a specific app (HTTPS, API) | Connecting two networks (office-to-office) |
| Authenticates | Servers (client optional) | Network nodes (gateways) |

> **IPSec does NOT authenticate individual users** — the application must still do that separately.

---

## WiFi Security Evolution

### WEP (broken)
- Key only 40 or 104 bits effective (24 bits wasted on IV)
- Static key — never changed
- Only 16 million IV values → collisions
- RC4 misused → crackable in minutes
- No AP authentication

### WPA (improvement)
- PBKDF2 key hierarchy — new keys per session and per packet
- AES encryption
- 64-bit cryptographic integrity check
- 4-way handshake
- Still vulnerable: weak passwords, deauth attack (frames lack integrity)

### WPA2 → KRACK attack
- Adversary replays handshake message 3 → victim reinstalls used key → counters reset → replay/decrypt

### WPA3 (current)
- SAE (Simultaneous Authentication of Equals) — DragonFly key exchange
- PFS (Perfect Forward Secrecy)
- OWE — encrypted open networks
- 128-bit (Personal), 192-bit (Enterprise)

---

## Link vs End-to-End Encryption

| | Link Encryption | End-to-End Encryption |
|--|-----------------|----------------------|
| Where decrypted | At every intermediate node | Only at final destination |
| Applied by | Host/system | User application |
| Real example | WPA2 (laptop ↔ Access Point) | HTTPS/TLS (browser ↔ server) |

**Using both together:** Laptop browsing bank on WiFi = WPA2 (link) + HTTPS (end-to-end).

---

## Onion Routing (Tor)
- 3 intermediate nodes, each with one layer of asymmetric encryption
- Entry node: knows sender, NOT destination
- Exit node: knows destination, NOT sender
- Middle node: knows neither
- Last link (exit node → destination): **unencrypted** — still need HTTPS inside Tor

---

## DMZ Architecture
```
Internet → Firewall 1 → DMZ (web servers, email, FTP) → Firewall 2 → Internal network (databases)
```
- Use **different vendors** for the two firewalls (diversity reduces single point of failure)
- Web server: DMZ. Database: **never in DMZ** — always internal network

---

## iptables — Key Concepts

### Chains
- `INPUT` — traffic coming INTO this machine
- `OUTPUT` — traffic leaving FROM this machine  
- `FORWARD` — traffic passing THROUGH (routing/proxy)

### Targets
- `ACCEPT` — allow
- `DROP` — silently discard
- `LOG` — write to log, continue
- `MASQUERADE` — NAT (replace source IP with interface IP)

### Connection tracking (`-m conntrack`)
Loads the connection tracking module — gives iptables memory of existing connections.

| State | Meaning |
|-------|---------|
| `NEW` | First packet of a new connection |
| `ESTABLISHED` | Packet belongs to confirmed two-way connection (reply traffic) |
| `RELATED` | New connection spawned by existing one (FTP data channel, ICMP errors) |
| `INVALID` | Doesn't belong to any known connection |

> **Why ESTABLISHED,RELATED matters:** Allows return traffic for connections YOU initiated, without knowing the server's IP in advance. This is what makes stateful firewalls work without symmetrical rules.

### Rule order
First match wins. Default policy applies when no rule matches. Always put ACCEPT rules before DROP/default policy.
