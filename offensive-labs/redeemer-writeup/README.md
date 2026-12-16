
# Hack The Box — Redeemer (Starting Point)

## Overview
**Redeemer** is an entry-level Linux machine from the Hack The Box Starting Point track focusing on unauthenticated **Redis** enumeration. The goal of this lab is to connect to the target network, discover an exposed Redis database service, inspect its databases and keys without authentication, and retrieve the flag.

## Tools & Environment
- **Environment:** Kali Linux (OpenVPN connection to HTB lab network)
- **Target IP:** `10.129.136.187`
- **Tools Used:** `nmap`, `redis-cli`

---

## Step-by-Step Walkthrough

### 1. Lab Setup & Network Connection
After spawning the **Redeemer** target instance and connecting to the Hack The Box lab network via VPN, the target machine was assigned the IP address `10.129.136.187`.

*Why this matters:* Verifying that the VPN tunnel (`tun0`) is active and confirming the target IP ensures all subsequent network scans target the right machine.

---

### 2. Port & Service Enumeration (`Nmap`)
Next, I ran a full TCP port scan across all ports (`-p-`) with a higher scan rate and timing template to discover open services on the target:

```bash
sudo nmap -p- --min-rate 1000 -T4 10.129.136.187
```

**Findings:**
- **Port `6379/tcp` (Open):** Running **Redis** in-memory data store service.

*Why this matters:* Redis is designed for fast, low-latency access and does not require authentication by default. Exposing port `6379` without authentication or network restrictions allows anyone who can reach the port to read or modify stored data.

---

### 3. Connecting to Redis & Enumerating Data
To interact with the Redis service remotely, I opened a connection from the terminal:

```bash
redis-cli -h 10.129.136.187
```

Once connected to the Redis prompt, I selected database `0`, checked server statistics with `INFO` (seeing 4 keys in the database), listed all keys in the database, and retrieved `flag`:

```text
SELECT 0
INFO
KEYS *
GET flag
```

Submitting the retrieved flag completed the **Redeemer** machine.

---

## Key Takeaways & Remediation
- **Main lesson learned:** Scanning beyond standard top ports (`-p-`) and checking unauthenticated database services can quickly expose sensitive data stored in memory.
- **How to fix this in a real environment:**
  - **Bind to localhost or trusted interfaces:** Configure `bind 127.0.0.1` (or an internal management interface) in `redis.conf` instead of exposing **Redis** across untrusted networks.
  - **Enable authentication and ACLs:** Require strong authentication (`requirepass` or Redis ACLs) so unauthenticated clients cannot inspect keys or run commands.
  - **Restrict network access:** Limit access to management ports using firewall rules so only authorized hosts can reach them.
