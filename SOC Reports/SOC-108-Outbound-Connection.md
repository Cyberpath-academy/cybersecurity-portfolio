# Incident Investigation Report — SOC-108: Outbound Connection to Uncategorized External IP

| Metadata | Details |
| :--- | :--- |
| **Alert ID** | `SOC-108` |
| **Severity** | Medium |
| **Date & Time** | December 16, 2026 — 09:14 UTC |
| **Affected Host** | `WS-FINANCE-04` (`10.10.20.45`) |
| **Affected User** | Sarah (`sarah@acmecorp.local`) |
| **Verdict** | **True Positive** (Spear-Phishing → Malware Execution → C2 & Exfiltration) |
| **Status** | Contained & Remediated |

---

## 1. Executive Summary

On **December 16, 2026, at 09:14 UTC**, an outbound connection alert triggered on workstation **`WS-FINANCE-04` (`10.10.20.45`)** communicating with an uncategorized external IP (`185.220.101.44`) over `TCP/443`. Investigation confirmed this incident is a **True Positive**. A finance analyst (`sarah@acmecorp.local`) received a spear-phishing email containing a weaponized Windows shortcut (`.lnk`) attachment disguised as a PDF invoice, which executed a hidden PowerShell payload, loaded a malicious DLL via `rundll32.exe`, enumerated internal network shares on `SRV-FILES-01`, and established Command & Control (C2) communication with potential data exfiltration (`~1.45 MB`).

---

## 2. Indicators of Compromise (IOCs)

| Indicator Type | Value | Context / Role in Attack |
| :--- | :--- | :--- |
| **Sender Domain** | `micros0ft-support.com` | Typosquatted domain used in spear-phishing email |
| **Sender Email** | `billing@micros0ft-support.com` | Spoofed billing address targeting the Finance department |
| **SMTP Source IP** | `91.214.124.88` | External mail server used to deliver the phishing email |
| **Malicious Attachment** | `Invoice_8841.pdf.lnk` | Weaponized Windows Shortcut disguised as a PDF invoice |
| **File Hash (SHA-256)** | `4f8a9c12e7b03d99a1c4e82b71f09a3c` | Hash of the delivered `.lnk` attachment |
| **Dropped Payload** | `C:\Users\sarah\AppData\Local\Temp\update.dll` | Malicious DLL executed via `rundll32.exe` |
| **C2 Server IP** | `185.220.101.44` | External Command & Control server (`TCP/443`) |

---

## 3. Investigation Timeline (UTC)

- **`09:02:11` — Initial Access (`Email Security Gateway — 10.10.0.10`)**
  An inbound email from `billing@micros0ft-support.com` (SMTP IP `91.214.124.88`) with the subject *"Urgent: Overdue Invoice #8841"* and attachment `Invoice_8841.pdf.lnk` bypassed email filtering and was marked `DELIVERED` to `sarah@acmecorp.local`.
- **`09:11:04` — Execution (`WS-FINANCE-04 — 10.10.20.45`)**
  The user opened the `.lnk` file via `explorer.exe`, spawning `cmd.exe` and executing a hidden, Base64-encoded PowerShell payload (`powershell.exe -NoP -W Hidden -Enc UwB0AGEAcgB0AC0AUAByAG8AYwBlAHMAcwA=`).
- **`09:11:07` — Defense Evasion & Payload Drop (`WS-FINANCE-04`)**
  PowerShell dropped `update.dll` into `C:\Users\sarah\AppData\Local\Temp\` and executed it using the signed Windows binary `rundll32.exe` (`DllRegisterServer`).
- **`09:13:49` — Discovery / Internal Reconnaissance (`WS-FINANCE-04`)**
  The compromised workstation executed `net.exe view \\SRV-FILES-01` to enumerate accessible SMB shares on the internal file server (`10.10.50.12`).
- **`09:14:02` — Command & Control (`Perimeter Firewall — 10.10.0.1`)**
  `WS-FINANCE-04` initiated an outbound `TCP/443` connection to `185.220.101.44` (`4,820 bytes` sent), consistent with an initial C2 check-in beacon.
- **`09:14:35` — Exfiltration / Secondary Transfer (`Perimeter Firewall — 10.10.0.1`)**
  A second outbound session to `185.220.101.44:443` transferred `1,459,200 bytes` (~1.45 MB) outside the corporate network.

---

## 4. MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique Name | Observed Evidence |
| :--- | :--- | :--- | :--- |
| **Initial Access** | `T1566.001` | Phishing: Spearphishing Attachment | `Invoice_8841.pdf.lnk` delivered via spoofed email |
| **Execution** | `T1059.001` | Command and Scripting Interpreter: PowerShell | Encoded PowerShell launched via `.lnk` shortcut |
| **Defense Evasion** | `T1218.011` | System Binary Proxy Execution: Rundll32 | `rundll32.exe` executing malicious `update.dll` |
| **Discovery** | `T1135` | Network Share Discovery | `net.exe view \\SRV-FILES-01` |
| **Command & Control** | `T1071.001` | Application Layer Protocol: Web Protocols | Outbound C2 traffic over `TCP/443` to `185.220.101.44` |
| **Exfiltration** | `T1041` | Exfiltration Over C2 Channel | `1,459,200 bytes` transferred over C2 session |

---

## 5. Containment, Eradication & Remediation

### Immediate Containment
1. **Endpoint Isolation:** Isolated `WS-FINANCE-04` (`10.10.20.45`) in the EDR console to sever active C2 traffic and block lateral movement toward `SRV-FILES-01`.
2. **Network & Email Blocking:** Blocked outbound traffic to `185.220.101.44` on the perimeter firewall; blocked `91.214.124.88` and `*@micros0ft-support.com` on the Email Security Gateway and purged `Invoice_8841.pdf.lnk` across all inboxes.
3. **Account Recovery:** Revoked active sessions and enforced a password and MFA reset for `sarah@acmecorp.local`.

### Eradication & Long-Term Prevention
1. **Forensic Review & Reimage:** Audited access logs on `SRV-FILES-01` to verify whether sensitive financial records were accessed prior to the `1.45 MB` outbound transfer, then reimaged `WS-FINANCE-04` from a clean gold image.
2. **Attachment Filtering:** Updated Email Security Gateway policies to block `.lnk` and double-extension attachments at the perimeter.
3. **PowerShell Hardening:** Enabled PowerShell Script Block Logging and enforced Constrained Language Mode for non-administrative workstations.
