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
