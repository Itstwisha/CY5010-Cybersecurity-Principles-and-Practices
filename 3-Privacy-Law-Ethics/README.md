# Privacy, Law & Ethics — My Notes

## Privacy vs Confidentiality

| | Confidentiality | Privacy |
|--|-----------------|---------|
| What it is | Technical property — restricts access | Individual's RIGHT to control access |
| Applied by | Organization/system | Belongs to the individual |
| Scope | Fixed — data is protected or not | Subjective — varies by individual |
| Key word | Restriction | Control |

> Privacy = a **right** to **control** authorized access to personal information.  
> You can have confidentiality without privacy (org restricts data but individual has no control over it).

---

## Data Subject vs Data Owner/Controller

| Role | Definition | Example |
|------|-----------|---------|
| **Data Subject** | Person the data is ABOUT | You are the subject of your own birthdate |
| **Data Owner/Controller** | Entity responsible for protecting the data | Northeastern's Data Protection Officer |

---

## RAND 1973 — 8 Fair Information Principles

| # | Principle | What it means |
|---|-----------|--------------|
| 1 | Collection Limitation | Collect only what's needed, lawfully and fairly |
| 2 | Data Quality | Data must be accurate, relevant, complete, up to date |
| 3 | Purpose Specification | State purpose upfront; destroy data when no longer needed |
| 4 | Use Limitation | No other use without consent or legal authority |
| 5 | Security Safeguards | Protect against loss, corruption, misuse |
| 6 | Openness | People can find out what data is collected and how |
| 7 | Individual Participation | Subjects can access and challenge their own data |
| 8 | Accountability | A designated controller is accountable for compliance |

Memory: **CDPUSOIA**

---

## Laws & Regulations

| Law | Covers |
|-----|--------|
| 1974 U.S. Privacy Act | ALL personal data in the **U.S. federal government** only |
| Massachusetts 940 CMR 27.00 | Consumer/employee data for Massachusetts residents |
| HIPAA | Electronic Protected Health Information (ePHI) |

> **Common trap:** 1974 Privacy Act covers **federal government only** — not private companies.

---

## Intellectual Property

| Type | Protects | Requires | Duration |
|------|----------|----------|----------|
| **Copyright** | Expression of an idea (the actual work) | Distribution/public availability — automatic upon creation | Life + 70 years |
| **Patent** | The idea/invention itself | Filing + public disclosure (patent office) | ~20 years |
| **Trade Secret** | Formulas, methods, business info | Must NEVER be disclosed — secrecy is the protection | Indefinite (while secret) |

> **Key exam trap:** Copyright = expression. Patent = idea. Opposite of what feels intuitive.  
> Trade Secret = no registration, no disclosure. Patent = must disclose publicly.

### Work-for-Hire (Patents)
Employer owns the patent when ALL four conditions are met:
1. Employer has supervisory relationship (controls HOW work is done)
2. Employer has right to fire
3. Employer arranged the work BEFORE it was created
4. Written contract states employer hired for this work

---

## Chain of Custody
- Tracks every person who had custody of evidence from seizure to courtroom
- Must be complete and unbroken to prove authenticity in court
- Digital evidence is especially difficult — must prove it hasn't been altered
- Hash values help but must themselves be documented in the chain

---

## Ethical Reasoning

| Theory | Also called | Core idea | Key words |
|--------|-------------|-----------|-----------|
| **Consequence-based** | Teleological / Utilitarian | Choose action producing greatest good and least harm | "greatest good", "least harm", outcomes matter |
| **Rule-based** | Deontological / Kantian | Certain things are inherently right/wrong regardless of outcome | "inherently", "always right/wrong", rules matter |

### Applying to cybersecurity
- Admin reads employee emails to catch malware spreader:
  - Consequence: justified (greater good for org)
  - Rule: not justified (privacy is an inherent right)

---

## FTC-Compliant Privacy Notice — 4 Required Elements
1. **Organization name** + any third parties
2. **Purpose** — WHY you want the data
3. **Processing activities** — WHAT you will do with it
4. **Withdrawal** — that consent can be withdrawn at any time

---

## Privacy by Design — RFID Example
For a library access card, the card should broadcast ONLY a unique identifier (NUID).  
No name, no personal details — any nearby reader at the correct frequency can capture the signal.  
Access decision is made server-side via online lookup. Minimum necessary data principle.
