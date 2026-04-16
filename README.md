# CY5010 — Foundations of Information Assurance
**Northeastern University | Khoury College of Computer Sciences**  
**MS Cybersecurity | Spring 2026**

---

## About This Repository

Personal study notes, lab documentation, and concept summaries from CY5010.  
All content here is written in my own words based on my own understanding and lab work.  
No professor materials, assignment PDFs, or exam content are reproduced here.

---

## Modules Covered

| Module | Topics |
|--------|--------|
| [Network Security](./1-Network-Security/) | Firewalls, DoS attacks, WiFi security, IPSec vs TLS, Onion Routing, DMZ, iptables |
| [Software Security](./2-Software-Security/) | Buffer overflow, TOCTOU, XSS, shell injection, SDLC, secure coding |
| [Privacy, Law & Ethics](./3-Privacy-Law-Ethics/) | Privacy vs confidentiality, RAND principles, IP law, ethical reasoning |
| [Management & IR](./4-Management-IR/) | Security plans, BCP vs DRP, MTD/RTO/RPO, NIST 800-61 IR lifecycle |

---

## Labs & Tasks

| Lab | Description |
|-----|-------------|
| [Lab 4 — iptables Proxy](./labs/lab4-iptables-proxy/) | Configured Linux gateway with NAT and iptables to proxy internal VM internet traffic |
| [Lab 5 — Web Security CTF](./labs/lab5-web-ctf/) | Web exploitation challenges: input validation, auth bypass, server-side logic flaws |
| [Demo Lab 1 — Buffer Overflow](./labs/demo-lab1-buffer-overflow/) | Demonstrated stack-based buffer overflow; disabled stack canary and ASLR |
| [Demo Lab 2 — Internal Pen Test](./labs/demo-lab2-internal-pentest/) | Internal penetration test using reverse shell and Sliver C2 framework |

### In-Class Tasks

| Task | Description |
|------|-------------|
| [iptables INPUT Filtering](./in-class-tasks/iptables-filtering/) | Configured endpoint-level INPUT chain rules with default DROP policy |
| [XSS Task](./in-class-tasks/xss-task/) | Demonstrated reflected and stored XSS on a local Flask app |
| [TOCTOU Task](./in-class-tasks/toctou-task/) | Exploited a race condition using symlink swap on a SUID binary |

---

## Tools Used

`iptables` `nmap` `netcat` `Sliver` `gcc` `gdb` `Python` `Docker` `Kali Linux`

---

## Author
**Twisha Sharma**  
[GitHub](https://github.com/Itstwisha) | [LinkedIn](https://linkedin.com/in/twisha-sharma)
