# Cybersecurity Portfolio

Welcome to my cybersecurity portfolio repository. Here you will find hands-on offensive security write-ups, defensive SOC incident investigation reports, and practical exercises focused on building real-world skills in ethical hacking, penetration testing, and blue team triage.

## What's Inside

- **Offensive Lab Write-Ups:** Step-by-step walkthroughs documenting reconnaissance, enumeration, exploitation methodology, and remediation steps.
- **SOC Incident Reports:** Structured Tier-1 alert investigations covering phishing analysis, log correlation, IOC extraction, MITRE ATT&CK mapping, and containment plans.

## Featured Write-Ups & Reports

### Offensive Security (Penetration Testing)

| Lab / Machine | Platform | Focus Area | Write-Up |
| :--- | :--- | :--- | :--- |
| **Meow** | Hack The Box (Starting Point — Tier 0) | Network enumeration, Telnet access, basic remediation | [View Write-Up](meow-writeup/README.md) |
| **Redeemer** | Hack The Box (Starting Point — Tier 0) | Service enumeration, unauthenticated Redis access, key extraction | [View Write-Up](redeemer-writeup/README.md) |

### Defensive Security (SOC & Incident Response)

| Alert ID | Scenario | Focus Area | Report |
| :--- | :--- | :--- | :--- |
| **SOC-108** | Outbound Connection to Uncategorized External IP | Spear-phishing triage, endpoint/firewall log correlation, IOCs & containment | [View Report](SOC%20Reports/SOC-108%3A%20Outbound%20Connection%20to%20Uncategorized%20External%20IP)[cite: 10] |

## Repository Structure

```text
├── SOC Reports/
│   └── SOC-108: Outbound Connection to Uncategorized External IP
├── meow-writeup/
│   ├── images/
│   └── README.md
├── redeemer-writeup/
│   └── README.md
└── README.md
