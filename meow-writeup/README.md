# Hack The Box — Meow (Starting Point: Tier 0)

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

![Target Setup](images/01-target-setup.png)

*Why this matters:* Verifying that the VPN/Pwnbox connection is active and confirming the target IP ensures all subsequent network scans reach the right host.

---

### 2. Port & Service Enumeration (`Nmap`)
Next, I ran an Nmap scan with service version detection (`-sV`) and default scripts (`-sC`) to discover open ports and running services on the target:

```bash
nmap -sV -sC 10.129.131.18
