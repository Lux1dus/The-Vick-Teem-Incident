#### ⚠️ Disclaimer

This project is a Proof of Concept (PoC) developed entirely for educational purposes, cybersecurity research, and testing in controlled and authorized environments. The author assumes no liability for any misuse, damage, or illegal activities arising from the use of the techniques in this project.

<br>

---

# 🛡️ The Vick Teem Incident: Full-Stack DFIR & Threat Hunting (PoC)

<div align="left">
  <img src="https://img.shields.io/badge/Atomic_Red_Team-Framework-red?style=for-the-badge" alt="Atomic Red Team" />
  <img src="https://img.shields.io/badge/Hayabusa-Threat_Hunting-8E75B2?style=for-the-badge&logo=wazuh" alt="Hayabusa" />
  <img src="https://img.shields.io/badge/CDIR_Collector-Forensics-003B57?style=for-the-badge" alt="CDIR-Collector" />
  <img src="https://img.shields.io/badge/Windows_Event_Logs-Telemetry-00A9E5?style=for-the-badge&logo=windows" alt="Windows Event Logs" />
  <img src="https://img.shields.io/badge/Sysmon-Monitoring-black?style=for-the-badge" alt="Sysmon" />
  <img src="https://img.shields.io/badge/MITRE_ATT&CK-Framework-394EFF?style=for-the-badge" alt="MITRE ATT&CK" />
</div>

---

## I. The Backstory & Motivation

### Acknowledgments
A special thanks to [nhujoi](https://github.com/nhujoi) for providing immense motivation and foundational ideas to kickstart this project.

### Origin of the Idea
In real-world cyberattacks, possessing a massive amount of logs is simply not enough. Advanced techniques like **AiTM Phishing**, **Fileless Malware**, or abusing **LOLBins** (Living-off-the-Land) often leave very faint traces, sinking amidst tens of thousands of legitimate operating system events. Without a proper Incident Response (IR) methodology, SOC analysts can easily find themselves looking for a "needle in a haystack".

Facing the reality where these attack techniques are becoming increasingly sophisticated, merely studying theory or owning a log collection system is insufficient. This project was born from a relentless desire to step out of the comfort zone, putting myself in the "eye of the storm" of a real-world security incident to directly hone and elevate my DFIR (Digital Forensics and Incident Response) skills.

Instead of playing the role of an observer, manually reconstructing the crime scene and dissecting every trace is the best way for me to understand the attacker's mindset and master defense methodologies.

### Project Goals
**The Vick Teem Incident** project does not focus on creating a new tool, but acts as a sandbox to cultivate practical combat thinking. Core objectives include:
* Demonstrating how to set up real-world attack techniques, from Initial Access to Persistence.
* Practicing forensic evidence collection in a safe and non-destructive manner.
* Honing the "Anchor -> Pivot" investigation mindset using the high-speed log analysis tool, Hayabusa.
* Building a professional IR report that meets the standards of the **NIST Incident Response Lifecycle**.

---

## II. Project Overview

The project adopts the **Assumed Breach** model and is divided into 2 main phases:

| Phase | Core Objective | Description |
| :---: | :--- | :--- |
| **1** | **Attack Simulation** | Using the Atomic Red Team framework to simulate a targeted attack chain, generating realistic telemetry data on the system. |
| **2** | **Incident Response** | The Blue Team triggers the log collection process using CDIR-Collector, analyzes with Hayabusa, and reconstructs the Kill-chain to contain and eradicate the threat. |

---

## III. Core Methods & Documentation

The entire process, from the Red Team's attack to the Blue Team's investigation, has been meticulously documented in the `docs/` directory:

1. **[👉 Phase 1: Attack Simulation](./docs/Attack_Simulation.md)** 
   Records the scenario where the Red Team uses TTPs (Command Execution, Discovery, Credential Dumping, Persistence) to create intrusion artifacts.

2. **[👉 Phase 2: Incident Response Report](./docs/Incident_Response.md)**
   Written from the perspective of an investigating expert (Blue Team), reporting the complete process of evidence collection, anchor point analysis, timeline reconstruction, and direct response actions (Containment, Eradication, Recovery) as well as security recommendations.

---

## IV. Current Limitations

Like any Proof of Concept project, this model still has several limitations compared to a large-scale enterprise environment:

| Limitation | Technical Cause | Risk / Consequence |
| :--- | :--- | :--- |
| **Narrow Analysis Scope** | The project focuses solely on System Log analysis (Windows Event Logs / Sysmon / Registry). | Causes "blind spots" if attackers use stealth techniques deep in memory (Rootkits) or encrypt network traffic that logs cannot capture. |
| **Lack of Memory Forensics** | Missing the step of extracting and analyzing the entire RAM (Live RAM Forensics) using specialized tools like Volatility. | Valuable information such as decryption keys or malware residing entirely in RAM could be missed. |
| **Manual Collection Process** | Using CDIR-Collector is still a manual triggering process upon receiving an alert. | In reality, lateral movement attacks require automated EDR tools to isolate and collect logs immediately on a large scale. |

---

## V. Future Roadmap

To upgrade the project from a PoC to a more comprehensive DFIR pipeline, the following roadmap is planned:

| Phase | Upgrade | Technical Description | Core Objective |
| :---: | :--- | :--- | :--- |
| **3** | **Network Forensics** | Incorporate network traffic analysis (PCAP) using Wireshark/Zeek. | Detect communication traces to the attacker's Command and Control (C2 Beacons) servers. |
| **4** | **Memory Forensics** | Integrate system RAM dumping and analysis via Volatility 3. | Uncover maliciously injected processes (Process Injection) hidden entirely in memory. |
| **5** | **Automated SOAR** | Connect the SIEM with platforms like n8n or Shuffle to automate the analysis and host isolation process. | Optimize Mean Time To Respond (MTTR) from hours down to seconds. |

---

## VI. Key Learnings & Concepts

After completing the attack and defense lifecycle of this project, the core practical skills of a Blue Teamer / DFIR Analyst have been solidified:

| Area | Skills & Practical Experience |
| :--- | :--- |
| **Incident Response (NIST)** | Clear understanding of the boundaries and purposes of the 4 incident response phases. Mastered the core **forensic-safe** principle during evidence collection (preserving the crime scene). |
| **Threat Hunting & Log Analysis** | Proficient in the Triage -> Anchor -> Pivot methodology. Learned how to turn tens of thousands of chaotic Event Viewer logs into a clear Kill-chain leveraging Hayabusa and Sigma rules. |
| **MITRE ATT&CK Mapping** | Ability to comprehend technical behaviors (e.g., `procdump` accessing `lsass.exe`) and accurately map them to the MITRE matrix (T1003.001) for a strategic view of the attacker's operations. |
| **Enterprise Security Posture** | Understood why technical risks (like lacking MFA leading to AiTM phishing) can result in business disasters (Ransomware, Data Breach), enabling appropriate hardening recommendations. |

---

<p align="center">
  <b>Documentation created for educational purposes, technical research, and community knowledge sharing.</b>
</p>
