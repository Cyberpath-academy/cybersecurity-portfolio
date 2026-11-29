# Hack The Box — Meow (Starting Point)

## Overview
**Meow** is an entry-level Linux machine from the Hack The Box Starting Point track. The goal of this lab is to connect to the target network, enumerate exposed services, identify an unauthenticated remote access service (**Telnet**), and retrieve the flag located in the root directory.

## Tools & Environment
* **Environment:** Hack The Box Pwnbox (Parrot OS)
* **Target IP:** `10.129.131.18`
* **Tools Used:** `nmap`, `telnet`

---

## Step-by-Step Walkthrough

### 1. Lab Setup & Network Connection
After spawning the **Meow** target instance and connecting to the Hack The Box lab network via Pwnbox, the target machine was assigned the IP address `10.129.131.18`.

![Target Setup](images/meow-1.png)

*Why this matters:* Verifying that the connection is active and confirming the target IP ensures all subsequent network scans target the right machine.

---

### 2. Port & Service Enumeration (`Nmap`)
Next, I ran an Nmap scan with service version detection (`-sV`) and default scripts (`-sC`) to discover open ports and running services on the target:

```bash
nmap -sV -sC 10.129.131.18
```

![Nmap Scan Results](https://github.com/Cyberpath-academy/cybersecurity-portfolio/blob/main/meow-writeup/images/meow-2.png?raw=true)

**Findings:**
* **Port `23/tcp` (Open):** Running **Linux telnetd** (Telnet service).
* **Operating System:** Linux.

*Why this matters:* Telnet transmits data—including usernames and passwords—in plain text. Finding Telnet exposed without strict controls is an immediate security concern.

---

### 3. Connecting via Telnet
To see how the Telnet service was configured, I opened a connection from the terminal:

```bash
telnet 10.129.131.18
```

At the `Meow login:` prompt, I entered **`root`** and gained access without needing a password.

![Telnet Root Login](images/meow-3.png)

---

### 4. Post-Exploitation & Retrieving the Flag
Once connected as `root`, I checked the current user, listed the files in the directory, and read `flag.txt`:

```bash
whoami
ls
cat flag.txt
```

![Flag Enumeration](images/meow-4.png)

Submitting the flag completed the **Meow** machine.

![Machine Solved](images/meow-5.png)

---

## Key Takeaways & Remediation
* **Main lesson learned:** Always start with structured enumeration (`nmap -sV -sC`) before jumping into complex tools. Simple misconfigurations—such as an unauthenticated account—can expose the entire system.
* **How to fix this in a real environment:**
  * **Replace Telnet with SSH:** Disable `telnetd` and use **SSH** with key-based authentication so sessions are encrypted.
  * **Enforce strong authentication:** Do not allow blank passwords or unrestricted `root` access over remote management services.
  * **Restrict network access:** Limit access to management ports using firewall rules so only authorized hosts can reach them.
