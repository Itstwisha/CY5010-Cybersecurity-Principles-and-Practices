# Security Management & Incident Response — My Notes

## Security Plan

### Purpose (CIA framing)
- **Confidentiality:** Ensure confidentiality of sensitive information managed by the system
- **Integrity:** Protect against unauthorized modification — intentional or unintentional
- **Availability:** Establish countermeasures ensuring authorized access, preventing operational disruption

### 7 Components
| # | Component | What it covers |
|---|-----------|---------------|
| 1 | Policy | Goals and commitment of people involved |
| 2 | Current State | Security status at time of writing (baseline) |
| 3 | Requirements | WHAT the system must do to achieve security goals |
| 4 | Recommended Controls | HOW to address vulnerabilities (maps to requirements) |
| 5 | Accountability | WHO is responsible for each security activity |
| 6 | Timetable | WHEN security functions are performed |
| 7 | Maintenance | Structure for periodically UPDATING the plan itself |

> **Exam trap:** The plan DOES cover its own management/maintenance (component 7). It also covers regular employees in Accountability — not just the security team.  
> A security plan has **no power of law** — it is an internal document only.

### Groups that must be represented in defining a security plan
✓ Representative Users  
✓ System Administrators  
✓ Data Entry Personnel  
✗ Competitors — external, never included

---

## Constraint vs Requirement vs Control

| Term | What it is | Key word | Example |
|------|-----------|----------|---------|
| **Constraint** | Limitation/boundary affecting implementation | Limits | "Budget is $10,000" |
| **Requirement** | WHAT the system must achieve | Outcome | "Authentication must withstand brute force" |
| **Control** | HOW — specific mechanism implementing a requirement | Implementation | "Passwords must be 12 characters" |

### Conversions (professor's examples)
```
Control → Requirement:
"Passwords must be 12 chars"     →  "Authentication must withstand brute force attacks"
"Firewall blocks all but 443"    →  "Web communications must be encrypted"

Requirement → Control:
"Least privilege for all users"  →  "Access control mechanisms limiting each user to minimum needed privileges"
"Protect data if stolen"         →  "Full disk encryption on every device (BitLocker/FileVault/dm-crypt)"
```

---

## BCP vs DRP

| | DRP | BCP |
|--|-----|-----|
| Restores | **IT systems** | **Business functions** |
| Scope | Technical recovery | Organizational survival |
| Triggered by | System/IT failure | When DRP fails or is too slow |
| Relationship | Subset of BCP | Contains DRP |

### When does BCP activate?
```
Disaster → IR starts → DRP runs → DRP fails/exceeds MTD → BCP activates
```
BCP does **NOT** run in parallel from the start. It is a fallback when DRP is insufficient.

> **Common trap:** BCP runs from the start of a disaster in parallel with IR — **FALSE**.  
> BCP activates only when DRP cannot restore operations within the MTD.

---

## MTD / RTO / RPO (NIST 800-34)

| Term | Measures | Set by | Rule |
|------|---------|--------|------|
| **MTD** — Maximum Tolerable Downtime | Max acceptable system downtime | Management | Business limit |
| **RTO** — Recovery Time Objective | How fast IT must restore system | IT | Must be < MTD |
| **RPO** — Recovery Point Objective | How old the backup can be (data loss) | IT/Business | Independent of RTO |

```
RPO ≤ RTO < MTD
```

> **RTO vs RPO:** RTO = how long the SYSTEM is down. RPO = how much DATA is lost. Completely independent.  
> If RTO is met, RPO is NOT automatically met.  
> MTD = 4 hours, RTO = 4 hours → **INVALID** — RTO must be strictly less than MTD.

---

## Incident Response Lifecycle (NIST 800-61)

### 4 Phases
```
Preparation → Detection & Analysis → Containment, Eradication, Recovery → Post-Incident Activity
      ↑                                                                              |
      └──────────────── Lessons learned feed back into Preparation ────────────────┘
```

| Phase | Key activities |
|-------|---------------|
| **1. Preparation** | IR policy, tools, team training, communication plans. **Ongoing — not one-time.** |
| **2. Detection & Analysis** | Use precursors and indicators to identify and scope the incident |
| **3. Containment, Eradication, Recovery** | Stop spread, remove threat, restore systems |
| **4. Post-Incident Activity** | Lessons learned, reporting, update controls |

### Precursor vs Indicator
| | Precursor | Indicator |
|--|-----------|-----------|
| Signals | Incident MAY OCCUR in future | Incident IS OCCURRING or HAS OCCURRED now |
| Example | Unpatched service discovered, port scanning detected | IDS alert, unusual outbound traffic, new admin account |
| Action | Harden before exploitation | Investigate immediately |

> Both are used in **Phase 2** — not different phases.

### Containment Strategies
| Strategy | When to use |
|----------|------------|
| **Potential Damage** | Disconnect immediately — ongoing damage, active exfiltration |
| **Evidence Preservation** | Preserve system state — prosecution is the goal |
| **Service Availability** | Keep running — business dependent on uptime, breach already occurred |

No single correct answer — justify based on: data sensitivity, business impact, prosecution intent, breach age.

### Phase timing notes
- Containment can start **before** analysis is complete — don't wait for full picture if damage is ongoing
- Recovery does **not** mean incident is closed — Post-Incident Activity still follows
- Eradication should generally complete **before** Recovery — otherwise attacker re-exploits restored system
- Preparation phase is **continuously updated** after each Post-Incident Activity
