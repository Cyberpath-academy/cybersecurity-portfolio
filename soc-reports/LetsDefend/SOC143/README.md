# LetsDefend — SOC143: Password Stealer Detected

| Metadata | Details |
| :--- | :--- |
| **Platform** | LetsDefend (SOC Simulation) |
| **Alert ID** | `SOC143` (`EventID: 90`) |
| **Severity** | Medium |
| **Alert Type** | Exchange |
| **Date & Time** | April 26, 2021 — 23:03:14 (+03:00) |
| **Target User** | `ellie@letsdefend.io` |
| **Verdict** | **True Positive** (Malicious HTML Credential Stealer — Unopened) |
| **Containment** | Not Required (No Execution Observed) |

---

## 1. Executive Summary

On **April 26, 2021, at 23:03:14 (+03:00)**, an Exchange alert (`SOC143 - Password Stealer Detected`) triggered for an inbound email delivered (`Device Action: Allowed`) to **`ellie@letsdefend.io`** from a spoofed address (**`bill@microsoft.com`**) originating from IP **`180.76.101.229`**. Static and sandbox analysis of the attached HTML file (`Ellie@letsdefend.io_63963965Application.HTML`) confirmed it is a **malicious credential-harvesting phishing page** flagged by **29/61** security vendors on VirusTotal. Cross-referencing **Endpoint Security** and **Log Management** confirmed that the attachment was never opened or executed on the user's workstation, resulting in a **True Positive** closure with no host containment required.

---

## 2. Alert Details & Initial Triage

Inspecting the alert metadata in the **Monitoring** queue revealed the following initial indicators:

- **Rule Name:** `SOC143 - Password Stealer Detected`
- **SMTP Source IP:** `180.76.101.229`
- **Source Address:** `bill@microsoft.com` (Spoofed brand impersonation)
- **Destination Address:** `ellie@letsdefend.io`
- **Email Subject:** `.`
- **Device Action:** `Allowed` (Delivered to inbox)

![Alert Details](images/01-alert-details.png)

---

## 3. Malware & Threat Intelligence Analysis

After retrieving the password-protected attachment safely from **Email Security**, the file hashes were extracted without executing the sample on the host machine and analyzed using **VirusTotal**:

- **File Name:** `Ellie@letsdefend.io_63963965Application.HTML` (`3.97 KB`)
- **MD5 Hash:** `bd05664f01205fa90774f42468a8743a`
- **SHA-256 Hash:** `58c45547bccce5eb16d84bae13eb0c2813ffe03e34eae622b65468a6b289ca37`
- **VirusTotal Detection Score:** **29 / 61** vendors flagged the file as malicious

![VirusTotal Detection](images/02-virustotal-detection.png)

### Dynamic Sandbox Behavior
Reviewing the **Behavior** tab on VirusTotal confirmed dynamic sandbox detections (**Zenbox**: `MALWARE PHISHING`) along with external network callbacks (`10 DNS` queries, `7 IP` contacts, including `dl.dropboxusercontent.com` and `bzib.nelreports.net`) designed to harvest and exfiltrate user credentials when opened in a browser.

![VirusTotal Behavior](images/03-virustotal-behavior.png)

---

## 4. Endpoint & Network Log Correlation

Because `Device Action` was set to `Allowed`, the investigation pivoted to verify whether `ellie@letsdefend.io` interacted with the attachment:

1. **Endpoint Security (EDR):** Searched for `ellie` to inspect browser history, processes, and network connections around `2021-04-26 23:03`. No compromised workstation or browser execution telemetry was present.
2. **Log Management (SIEM):** Queried logs for `180.76.101.229` and associated contacted domains (`dl.dropboxusercontent.com`, `bzib.nelreports.net`) on `2021-04-26`. No outbound HTTP/DNS connections originated from the internal network.

**Conclusion:** While the phishing email bypassed the email gateway, the recipient never opened the HTML attachment. Therefore, no endpoint infection occurred and **Containment** was not required.

---

## 5. Indicators of Compromise (IOCs)

| Indicator Type | Value | Description |
| :--- | :--- | :--- |
| **IP Address** | `180.76.101.229` | External SMTP server IP sending the phishing email |
| **E-mail Sender** | `bill@microsoft.com` | Spoofed sender address impersonating Microsoft |
| **MD5 Hash** | `bd05664f01205fa90774f42468a8743a` | Malicious HTML attachment (`Ellie@letsdefend.io_63963965Application.HTML`) |
| **SHA-256 Hash** | `58c45547bccce5eb16d84bae13eb0c2813ffe03e34eae622b65468a6b289ca37` | SHA-256 hash of the HTML credential stealer |

![Artifacts Recorded](images/04-artifacts-closed.png)

---

## 6. MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique Name | Observed Evidence |
| :--- | :--- | :--- | :--- |
| **Initial Access** | `T1566.001` | Phishing: Spearphishing Attachment | Malicious `.HTML` attachment delivered via spoofed email |

---

## 7. Remediation & Lessons Learned

1. **Email Gateway & Perimeter Blocking:** Block SMTP source IP `180.76.101.229`, enforce strict **SPF / DKIM / DMARC** policies to reject spoofed `microsoft.com` emails, and quarantine `Ellie@letsdefend.io_63963965Application.HTML` across all mailboxes.
2. **Attachment Policy Hardening:** Quarantine or strip external `.html` / `.htm` email attachments by default, as attackers frequently use HTML smuggling and credential-harvesting pages to bypass traditional executable filters.
3. **Key Analyst Takeaway:** Even when a malicious email is delivered (`Allowed`), always verify endpoint and network logs before triggering host isolation—confirming whether the payload was actually executed prevents unnecessary business disruption.
