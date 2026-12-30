# Cybersecurity Home Lab — Purple Team Infrastructure

![Status](https://img.shields.io/badge/Status-Infrastructure%20Complete-brightgreen)
![Role](https://img.shields.io/badge/Focus-Purple%20Team%20%7C%20SOC%20%7C%20AD-blueviolet)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-00a9e0)
![OS](https://img.shields.io/badge/Servers-Windows%20Server%202022%20%7C%20Ubuntu%2026.04%20%7C%20Debian%2013-orange)
![Honeypot](https://img.shields.io/badge/Honeypot-Cowrie%20SSH-red)
![Containers](https://img.shields.io/badge/Containers-Docker-2496ED)

**Author:** Adrian  
**Date:** August 2026  
**Objective:** Design, deploy, and document a segmented network environment for Cybersecurity training (Red Team & Blue Team / Purple Team), focusing on secure Linux server administration, Docker container deployment, corporate Windows Server Active Directory management, and centralized SIEM telemetry with Wazuh.

> **Reference Documentation:** See [Technical Concepts Glossary](docs/Glossary.md) for a breakdown of the networking, Active Directory, and security concepts applied in this lab.

---

## Network & Lab Architecture

```mermaid
flowchart TB
    subgraph HomeNet["Home Network (Physical LAN)"]
        Host["Primary Host (Windows 11)<br/>i7-13650HX | 16 GB RAM | VirtualBox"]
        Mesh["Wi-Fi 7 Mesh Node<br/>(Ethernet Uplink)"]
        LinuxSrv["Secondary Physical Server (Headless)<br/>AMD Phenom II X4 | 4 GB RAM<br/>Ubuntu Server 26.04 LTS + Docker"]
        Honeypot["Dedicated Physical Honeypot (Headless)<br/>Intel Atom Z3735F | 2 GB RAM | 4W<br/>Debian 13 + Cowrie SSH Honeypot (10.0.0.45:2222)"]
        Host -- "SSH Administration" --> Mesh
        Mesh --- LinuxSrv
        Host -- "SSH Admin (22) & Attack Sim (2222)" --> Honeypot
    end

    subgraph LabNet["Isolated Internal Network (LabNetwork: 192.168.10.0/24)"]
        DC01["DC01 — Windows Server 2022<br/>192.168.10.10/24<br/>AD DS + DNS (ciberlab.local)<br/>Wazuh Agent (Active)"]
        SIEM["Wazuh SIEM Appliance<br/>192.168.10.20/24<br/>Log Aggregation, IDS, FIM"]
        DC01 -- "Port 1514/TCP (Telemetry & Logs)" --> SIEM
        SIEM -- "DNS Resolution (53)" --> DC01
    end

    Host -. "VirtualBox Hypervisor" .-> LabNet
```

---

## Phase 1: Infrastructure Analysis & Planning

Hardware resources were evaluated to optimize lab performance, separating workloads across two physical machines to prevent resource exhaustion.

### 1. Primary Host (Advanced Virtualization & Blue Team)
- **Hardware:** Intel Core i7-13650HX, 16 GB RAM, 1 TB Storage, NVIDIA RTX 4060.
- **Function:** VirtualBox hypervisor host for the corporate Windows Server Active Directory environment and monitoring tools (SIEM).

![Specs Primary Laptop](assets/images/media_1787554064954.png)

### 2. Secondary Physical Server (Targets & Web Applications)
- **Hardware:** AMD Phenom II X4, 4 GB RAM.
- **Function:** Repurposed as a **Headless** Linux server to host vulnerable web applications via Docker, freeing up crucial RAM on the primary host.

![Specs Old PC](assets/images/media_1787725184752.jpg)

---

## Phase 2: Physical Server Deployment (Linux Headless)

### 2.1 Installation Media Preparation
**Rufus** was used to flash a bootable USB drive with the **Ubuntu Server 26.04 LTS (64-bit)** image.

![USB Creation with Rufus](assets/images/media_1787728419790.png)

### 2.2 Network Configuration
During the bare-metal installation on legacy hardware, a network solution was implemented using a **Wi-Fi 7 Mesh node** connected directly via Ethernet to the server, providing low-latency connectivity and automatic IP assignment (DHCP) without running long cables.

![DHCP IP Assignment](assets/images/media_1787732381134.png)

### 2.3 Remote Access Configuration (SSH)
To fulfill the headless server requirement, **OpenSSH Server** was installed and configured, enabling full remote administration from the primary host and eliminating the need for attached peripherals (monitor/keyboard).

![SSH Configuration](assets/images/media_1787733038079.png)

### 2.4 Successful Access & Verification
The SSH connection was verified from the Windows 11 host via PowerShell, validating the cryptographic fingerprint and confirming minimal resource overhead (8% RAM usage).

![Successful SSH Access](assets/images/media_1787735200690.png)

---

## Phase 3: Docker Deployment (Infrastructure as Code)

To enable the rapid deployment of vulnerable web testing environments (e.g., OWASP Juice Shop, DVWA), the **Docker** engine was installed.
- Administrative privileges were granted to the local user by adding them to the `docker` group.
- Successful daemon communication was validated by pulling and executing the `hello-world` container.

![Docker Hello World](assets/images/media_1787794297020.png)

---

## Phase 4: Corporate Environment (Windows Server Active Directory)

### 4.1 Virtual Machine Creation (VirtualBox)
The official **Windows Server 2022 Evaluation** image was downloaded and provisioned on the primary host.
- **Configuration:** 4 GB RAM, 2 vCPUs, 50 GB Dynamically Allocated VDI.
- **Network Isolation:** An **Internal Network** adapter (`LabNetwork`) was configured to ensure lab traffic does not leak into the domestic home network.

![VirtualBox Storage Config](assets/images/media_1787797286135.png)

### 4.2 Operating System Deployment
A clean installation of the **Desktop Experience** edition was performed to facilitate administration with Microsoft's GUI tools.
- Hypervisor keyboard shortcut limitations (`Ctrl+Alt+Del`) were handled via VirtualBox Host key combinations for initial login.
- The server booted successfully, initializing *Server Manager*.

![Windows Server Desktop](assets/images/media_1787798114233.png)

### 4.3 Domain Controller Preparation
- Assigned Static IP (`192.168.10.10/24`) with loopback DNS (`127.0.0.1`).
- Renamed hostname to `DC01`.
- Installed **Active Directory Domain Services (AD DS)** and **DNS Server** roles.

### 4.4 Successful Domain Controller Promotion
The server was successfully promoted to a Domain Controller for the new forest `ciberlab.local`.
- Active Directory database (`NTDS.dit`) and `SYSVOL` directories were initialized.
- The system automatically rebooted to apply the new Directory Services architecture, transitioning from a standalone workgroup server to the authoritative Domain Controller.

![DC Promotion Success](assets/images/media_1787800770733.png)

### 4.5 Domain Validation
The configuration was validated upon reboot, confirming that authentication is processed centrally by the directory rather than the local SAM database.
- **Logon Interface:** The authentication prompt displayed `CIBERLAB\Administrator`, confirming domain binding.

![Domain Logon Screen](assets/images/media_1787802026017.png)

---

## Phase 5: Security Information and Event Management (SIEM) Deployment

### 5.1 SIEM Integration (Wazuh)
To fulfill Blue Team monitoring requirements, the open-source **Wazuh** platform was selected for log aggregation, intrusion detection, and vulnerability scanning.
- The official Wazuh virtual appliance (OVA) was imported into VirtualBox.
- **Resource Tuning:** The appliance was downscaled from the default 8 GB RAM to 4 GB RAM to prevent host OS starvation and ensure a stable simulation environment.
- **Network Alignment:** The SIEM was placed on the isolated `LabNetwork`.

![Wazuh OVA Boot](assets/images/media_1787803369957.png)

### 5.2 SIEM Network Configuration (Linux CLI)
The Wazuh appliance network interface (`eth0`) was manually configured to reside on the `LabNetwork` subnet using core Linux administration techniques, bypassing the removed `nmtui` utility.
- **Static IP Configuration:** Configured to `192.168.10.20/24` via direct modification of `/etc/sysconfig/network-scripts/ifcfg-eth0` using `nano`.
- **DNS Binding:** Bound to the Domain Controller (`192.168.10.10`) for local name resolution.

![Wazuh IP Configuration](assets/images/media_1787804395573.png)

### 5.3 Web Interface and Telemetry Validation
- Layer 3 connectivity between the Domain Controller and the SIEM was verified via ICMP ping.
- Access to the Wazuh web dashboard was established from within the isolated `LabNetwork` using the Domain Controller's browser, accepting the self-signed SSL certificate.

![Wazuh Dashboard](assets/images/media_1787805055505.png)

### 5.4 Endpoint Telemetry (Wazuh Agent)
To monitor the Domain Controller, the **Wazuh Agent** was deployed:
- **Air-Gapped Installation:** A temporary NAT interface was provisioned to bypass the air-gapped `LabNetwork` restriction, retrieve the installer via `Invoke-WebRequest`, and complete the installation.
- The temporary NAT interface was immediately removed post-installation to restore strict network isolation.
- The agent was registered with the SIEM node under the identifier `DC01`.

![Wazuh Agent Deployment](assets/images/media_1787805799784.png)

### 5.5 Active Telemetry Validation
Following agent deployment, the Wazuh Manager established a bidirectional communication channel with `DC01` on port `1514/TCP`.
- The agent status transitioned to **Active**, confirming that OSSEC logs, Windows Event Logs, and File Integrity Monitoring (FIM) data are actively streaming to the SIEM.

![Active Wazuh Agent](assets/images/media_1787806452850.png)

---

## Phase 6: Dedicated Physical SSH Honeypot (Cowrie)

To expand Blue Team deception and threat-intelligence capabilities with minimal power consumption (~4 W TDP for 24/7 operation), a repurposed OEM mini PC (**Intel Atom Z3735F**, 4 cores, 2 GB RAM, Realtek RTL8723BS SDIO Wi-Fi) was deployed as a dedicated headless SSH honeypot (`honeypot01`).

> **Security Architecture Decision (Segmentation):** Although 2 GB RAM could technically host both a honeypot and a network DNS sinkhole (Pi-hole), the mini PC was intentionally dedicated exclusively to deception (`Cowrie`) to preserve strict segmentation between decoy/attack-surface hosts and critical network infrastructure.

### 6.1 32-Bit UEFI Bootloader Engineering & Headless Debian 13 Deployment
Because Intel Bay Trail Atom systems ship with a **32-bit UEFI firmware** while modern 64-bit Linux ISOs (`amd64`) ship only `bootx64.efi`, standard bootable media fails to initialize.
- Flashed **Debian 13 (`debian-13.8.0-amd64-netinst.iso`)** to USB via Rufus (`GPT`, `UEFI non-CSM`, `FAT32`).
- Injected the 32-bit EFI bootloader (`bootia32.efi`) into `/EFI/boot/` to enable 64-bit OS installation on 32-bit UEFI hardware.
- Performed a minimal headless installation (`SSH server` + `standard system utilities` only) with native `r8723bs` / `non-free-firmware` Wi-Fi support.

![Debian 13 Bare-Metal Boot on Atom Z3735F](assets/images/phase6_debian_boot.jpg)

### 6.2 Headless Remote Administration
Verified SSH connectivity from the Windows 11 host to `honeypot01` (`10.0.0.45`), allowing peripherals to be disconnected for standalone 24/7 operation.

![Headless SSH Verification](assets/images/phase6_ssh_headless.png)

### 6.3 Cowrie SSH Honeypot Deployment (Least Privilege)
- Created a dedicated, unprivileged service account (`cowrie`, password login disabled) so the honeypot never executes with `root` privileges.
- Cloned the official **Cowrie** repository into an isolated Python 3.13 virtual environment (`cowrie-env`), installed dependencies, and launched the daemon listening on TCP port `2222` (keeping real administrative SSH isolated on port `22`).

![Cowrie Running](assets/images/phase6_cowrie_running.png)

### 6.4 Adversarial Simulation & Live Telemetry Validation
Simulated an interactive SSH intrusion from the primary host (`10.0.0.209`) targeting `10.0.0.45:2222`:
- **Attacker Perspective:** Cowrie accepted decoy credentials (`root/admin123false`) and presented an emulated Debian root shell (`root@svr04:~#`), allowing simulated post-exploitation commands (`whoami`, `uname -a`, `cat /etc/passwd`, `exit`) without touching the real host OS.

![Simulated Attacker Session](assets/images/phase6_attacker_session.png)

- **Defender Perspective (`cowrie.log`):** Confirmed real-time capture of source IP (`10.0.0.209`), remote SSH client banner (`OpenSSH_for_Windows_9.5`), **HASSH client fingerprint** (`701158e75b508e76f0410d5d22ef9df0`), attempted credentials, full command history, and a recorded **TTY session replay log** (`var/lib/cowrie/tty/...`).

![Cowrie Live Telemetry](assets/images/phase6_cowrie_telemetry.png)

### 6.5 24/7 Headless Stability & `systemd` Persistence
To resolve known Intel Bay Trail Linux freeze/HDMI-blanking bugs and guarantee unattended 24/7 operation:
- **GRUB Kernel Hardening:** Appended `nomodeset intel_idle.max_cstate=1` to `GRUB_CMDLINE_LINUX_DEFAULT` and ran `update-grub` to prevent Atom Z3735F C-state lockups.
- **24/7 Power & Wi-Fi Stability:** Masked `sleep.target`, `suspend.target`, `hibernate.target`, and `hybrid-sleep.target`, and disabled Realtek Wi-Fi power management (`options r8723bs rtw_power_mgnt=0 rtw_enusbss=0`).

![Bay Trail Hardening](assets/images/phase6_baytrail_hardening.png)

- **`systemd` Service Persistence:** Created and enabled `/etc/systemd/system/cowrie.service` (`Type=simple`, unprivileged `cowrie` user, auto-restart on failure) so Cowrie launches automatically on boot.

![Cowrie Systemd Service](assets/images/phase6_cowrie_systemd.png)

---

*Next phases will cover forwarding Cowrie JSON telemetry into Wazuh SIEM, deploying vulnerable Docker targets (OWASP Juice Shop / DVWA), and Purple Team detection engineering exercises.*
