# 🛡️ Infrastructure Security, IDS Monitoring & Host Forensics Lab

| **Environment:** Virtualized Test Lab (Windows VM, Linux IDS/OWASP BWA)  
**Tools:** Nmap (`smb-vuln-ms08-067`), Wireshark, Snort IDS, Process Hacker, Linux Routing (`ip` / `route`)

---

## 📋 Executive Summary
Executed an infrastructure security and blue-team monitoring lab covering vulnerability identification, network traffic and TLS inspection, Snort intrusion detection alerts, endpoint process inspection, and static network routing[cite: 4]. Mapped findings to organizational risk management and defensive controls protecting confidentiality, integrity, and availability (CIA)[cite: 4].

---

## 🔍 Technical Walkthrough

### 1. Vulnerability Identification (`Nmap` — `MS08-067`)
![Nmap MS08-067 SMB Vulnerability Scan](images/nmap-ms08-067.png)

* Ran targeted Nmap script scanning (`smb-vuln-ms08-067`) against a test VM environment, confirming remote code execution exposure (`CVE-2008-4250`) in the Windows Server service[cite: 4].
* Evaluated scan outputs and remediation priorities to reduce critical attack surface exposure across endpoints[cite: 4].

### 2. Traffic & SSL/TLS Inspection (`Wireshark`)
![Wireshark HTTP & TLS Packet Capture](images/wireshark-tls.png)

* Captured and filtered packet activity (`http` / TLS traffic on port `4433` over loopback/test interfaces) in **Wireshark** to inspect protocol behavior and validate encrypted transport testing[cite: 4].

### 3. Intrusion Detection Monitoring (`Snort`)
![Snort IDS SMB Alert Telemetry](images/snort-alert.png)

* Validated **Snort** IDS alerting on sensor interface `ids-enp0s10f0`, capturing alert telemetry (`192.168.177.100:54897` → `192.168.177.7:445`) to monitor suspicious SMB/network activity[cite: 4].

### 4. Endpoint Process Inspection & Incident Response (`Process Hacker`)
![Process Hacker Endpoint Process Triage](images/process-hacker.png)

* Inspected active Windows VM process properties, threads, handles, and mitigation policies using **Process Hacker** to support host-based anomaly detection and forensic triage[cite: 4].

### 5. Network Routing & Access Controls (`route` / `netstat`)
![Linux Kernel Routing Table & Static Route](images/static-routing.png)

* Inspected interface addressing (`172.16.0.50/24`) and kernel routing tables (`netstat -rn`), adding a static route to `192.168.177.0/24` via gateway `172.16.0.10` to support segmented lab connectivity[cite: 4].

---

## 🎯 Core Security Competencies
* **Vulnerability & Risk Management:** Interpreting vulnerability scan results, assessing CIA triad impact, and aligning controls with policy and compliance requirements[cite: 4].
* **Detection & Incident Response:** Monitoring IDS alerts, analyzing network/host indicators of compromise (IoCs), and structuring containment, eradication, recovery, and post-incident review[cite: 4].
* **Infrastructure & Cloud Defense:** Applying defense-in-depth, identity controls, and software/hardware assurance practices[cite: 4].
