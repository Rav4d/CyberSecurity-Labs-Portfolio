# Cybersecurity Project: Network Reconnaissance & Traffic Analysis

* **Target Environment:** TryHackMe Authorized Lab (`Pickle Rick`)
* **Target IP:** `10.130.156.215`
* **Status:** Completed

## 1. Executive Summary
Demonstrates foundational network security and reconnaissance skills by performing authorized scanning, live packet capture, and DNS enumeration against a TryHackMe lab target from a virtualized Kali Linux environment.

## 2. Tools & Environment
* **OS:** Kali Linux (Oracle VirtualBox)
* **VPN:** OpenVPN (`tun0` tunnel to TryHackMe)
* **Reconnaissance:** Nmap (`-sV`, `-sC`)
* **Traffic Capture & Analysis:** `tcpdump`, Wireshark
* **Layer 2 & DNS:** ARP (`arp -a`), `dig`, custom Bash scripting

## 3. Methodology & Execution

### Phase 1: Lab Setup & Verification
* Connected to the TryHackMe network via OpenVPN and verified connectivity with `ping` and interface details (`ip a`, focusing on `tun0`).

![VPN and Interface Verification](./VPN-interface-check.png)

### Phase 2: Reconnaissance (Nmap)
* Ran service and default script scans (`nmap -sV -sC`) against `10.130.156.215` and saved the output to `nmap_scan.txt`.
* **22/tcp (SSH):** Open — OpenSSH 8.2p1 Ubuntu (Ubuntu Linux protocol 2.0)
* **80/tcp (HTTP):** Open — Apache httpd 2.4.41 (Ubuntu), page title `"Rick is super cool"`
* **OS Hint:** Ubuntu / Linux

![Nmap Service and Script Scan](./Nmap-scan.png)

### Phase 3: Traffic Analysis (tcpdump & Wireshark)
* Captured traffic across the VPN tunnel using `tcpdump` while generating test activity (`ping -c 10 10.130.156.215`), then inspected packets in Wireshark.
* Tracked ICMP echo requests and replies between source (`192.168.154.215`) and destination (`10.130.156.215`), examining headers and TTL behavior.

![Wireshark ICMP Packet Capture](./Wireshark-icmp.png)

### Phase 4: ARP & DNS Enumeration
* Checked local Layer 2 address mappings using `arp -a`.
* Built and ran a custom Bash script using `dig +short` to automate subdomain checks, confirming active endpoints (`www`, `dev`) and filtering inactive ones.

![Bash DNS Enumeration Script](./DNS-enumeration-script.png)

![Bash DNS Enumeration Output](./dns-enum-output.png)

## 4. Key Takeaways
* Established isolated lab access over OpenVPN and verified routing via `tun0`.
* Mapped exposed services and versions cleanly using Nmap and saved raw scan output (`nmap_scan.txt`).
* Inspected network packets in `tcpdump` and Wireshark to connect protocol behavior to real traffic.
* Automated repetitive DNS checks with a Bash script and documented the full workflow.
