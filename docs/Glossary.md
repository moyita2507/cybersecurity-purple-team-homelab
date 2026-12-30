# Technical Concepts Glossary — Cybersecurity Home Lab

This document serves as a quick reference explaining the "why" and "what for" behind each technology used in building this cybersecurity home lab.

---

## 1. Core Cybersecurity Concepts

- **Red Team:** The offensive security team. They simulate real-world attacker tactics, techniques, and procedures (TTPs) to identify vulnerabilities. In this project, **Kali / Parrot OS** is used for this role.
- **Blue Team:** The defensive security team. Their responsibility is to monitor, detect, and mitigate attacks using tools such as SIEMs (Wazuh, Splunk).
- **Purple Team:** A collaborative hybrid approach—attacking your own systems (Red) to observe how those attacks appear in defensive telemetry (Blue), iteratively improving detection engineering. This is the core objective of this lab.

---

## 2. Infrastructure & Networking

- **Hypervisor (VirtualBox):** Software that creates and runs virtual machines (VMs) inside a physical host, abstracting hardware resources (CPU, RAM, storage, networking) for guest operating systems.
- **Internal Network:** A hypervisor networking mode where VMs can only communicate with each other, completely isolated from the physical LAN and the internet.
  - *Lab Application:* Used to create a secure sandbox (`LabNetwork`) so simulated attacks or malware cannot escape to the home router.
- **DHCP (Dynamic Host Configuration Protocol):** A network protocol that automatically assigns IP addresses to devices joining a network.
- **Static IP:** A manually assigned, fixed IP address that does not change.
  - *Lab Application:* Critical infrastructure servers like the Domain Controller (`192.168.10.10`) and Wazuh SIEM (`192.168.10.20`) require static IPs so endpoints always know where to reach them.
- **127.0.0.1 (Localhost / Loopback):** The universal IP address referring to the local machine itself.
  - *Lab Application:* Configured as the primary DNS on `DC01` so the Domain Controller queries its own DNS service for local name resolution.

---

## 3. Servers & System Administration

- **Headless Server:** A server operated without a physical monitor, keyboard, or mouse, managed entirely via remote command-line interfaces.
  - *Lab Application:* The secondary Ubuntu Server runs headless, minimizing power consumption and RAM overhead.
- **SSH (Secure Shell):** A cryptographic network protocol for secure remote command-line administration.
  - *Lab Application:* Used from Windows PowerShell on the primary host to administer the headless Ubuntu server remotely.
- **Docker / Containers:** Containerization technology that packages an application and its dependencies into lightweight, isolated units.
  - *Lab Application:* Enables spinning up vulnerable web applications (e.g., OWASP Juice Shop, DVWA) in seconds for web security testing and tearing them down cleanly afterward.

---

## 4. Corporate Environment (Microsoft)

- **Active Directory Domain Services (AD DS):** Microsoft's centralized directory database storing users, credentials, permissions, and computer objects across an enterprise network.
- **Domain Controller (DC):** The server running Active Directory and handling centralized authentication and authorization.
  - *Lab Application:* `DC01` is the primary target for Red Team exercises (compromising the DC means full domain control) and the primary telemetry source for Blue Team monitoring.
- **Desktop Experience:** The Windows Server installation option that includes the full graphical user interface (GUI), as opposed to *Server Core* (CLI-only).

---

## 5. Advanced Active Directory Concepts

- **Forest:** The top-level logical container in Active Directory architecture, grouping one or more domain trees that share a common schema, global catalog, and security boundary.
  - *Lab Application:* Created a new forest from scratch (`ciberlab.local`) for a completely independent lab environment.
- **Root Domain:** The first domain created in a new Active Directory forest (e.g., `ciberlab.local`).
- **DSRM Password (Directory Services Restore Mode):** The local administrator password used to boot a Domain Controller into safe mode for Active Directory database recovery.
- **NTDS.dit:** The physical Active Directory database file containing all domain objects (users, groups, computers) and password hashes.
  - *Lab Application:* A high-value Red Team target for offline credential extraction.
- **SYSVOL:** A shared directory replicated across all Domain Controllers that stores Group Policy Objects (GPOs) and logon scripts.

---

## 6. SIEM & Endpoint Telemetry (Blue Team)

- **SIEM (Security Information and Event Management):** A centralized platform that collects, correlates, and analyzes security logs from servers, endpoints, and network devices to detect threats in real time.
  - *Lab Application:* **Wazuh** (`192.168.10.20`) aggregates telemetry from `DC01` inside `LabNetwork`.
- **Wazuh Agent / OSSEC:** A lightweight endpoint agent installed on monitored hosts (`DC01`) that streams Windows Event Logs, intrusion detection alerts, and system telemetry to the Wazuh Manager over TCP port `1514`.
- **FIM (File Integrity Monitoring):** A security control that monitors critical OS files and registry keys for unauthorized changes, helping detect malware persistence or tampering.
- **Air-Gapped Deployment:** Installing and operating systems without persistent internet connectivity to prevent data exfiltration or malware spread.
  - *Lab Application:* `DC01` used a temporary NAT interface solely to download the Wazuh Agent, then immediately returned to strict `LabNetwork` isolation.

---

## 7. Deception & Honeypot Engineering

- **Honeypot (Cowrie):** A decoy system intentionally designed to attract, engage, and log attackers in a controlled sandbox without exposing real production infrastructure.
  - *Lab Application:* Deployed **Cowrie** on a dedicated 4 W physical mini PC (`honeypot01`, `10.0.0.45:2222`) to capture SSH brute-force attempts and post-exploitation commands.
- **Principle of Least Privilege:** Running services with only the minimum permissions required.
  - *Lab Application:* Cowrie executes under a dedicated, unprivileged `cowrie` service account (disabled password login) inside an isolated Python virtual environment—never as `root`.
- **HASSH Fingerprint:** A network fingerprinting standard for SSH clients and servers that identifies the specific SSH software/tools used by an attacker regardless of IP address.
- **TTY Session Replay Log:** A timestamped recording of an attacker's interactive terminal session captured by Cowrie (`var/lib/cowrie/tty/`), enabling full forensic playback of attacker TTPs.
- **32-Bit UEFI (`bootia32.efi`):** A legacy firmware quirk on Intel Bay Trail (Atom) hardware where a 64-bit CPU ships with a 32-bit UEFI bootloader, requiring `bootia32.efi` in `/EFI/boot/` to boot modern 64-bit Linux installers.
- **`systemd` Service Persistence:** Managing background daemons via Linux `systemd` unit files (`/etc/systemd/system/*.service`) so critical security tools like Cowrie start automatically on boot and restart on failure.
- **Bay Trail C-State Hardening (`intel_idle.max_cstate=1`):** A Linux kernel boot parameter used to prevent hardware freeze/lockup bugs on Intel Atom Bay Trail CPUs during 24/7 headless operation.

