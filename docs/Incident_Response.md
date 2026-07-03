# Incident Response Report

## Executive Summary

<div align="center">
  <table>
    <tr>
      <td align="center"><b>🏷️ Incident ID</b><br><code>#INC-2026-VT</code></td>
      <td align="center"><b>🔥 Severity</b><br>🔴 <b>CRITICAL</b></td>
      <td align="center"><b>📊 Status</b><br>🟢 <b>CONTAINED</b></td>
      <td align="center"><b>⏱️ Date Detected</b><br>06/30/2026</td>
    </tr>
  </table>
</div>

<br>

On the morning of June 27, 2026, the company faced a critical security incident originating from a sophisticated email phishing campaign. The attackers spoofed a notification from the Human Resources department, tricking a new employee into providing login credentials and inadvertently downloading malware onto their workstation.

Through this malware, the attacker gained a foothold on the device and began stealing sensitive passwords stored in memory. Fortunately, the Security Operations Center (SOC) promptly detected anomalous signs and immediately triggered the incident response process.

**Risk Assessment and Business Impact:** 
Thanks to the early detection and isolation of the device, the Incident Response (IR) team confirmed that there was no lateral movement to the company's critical data servers. However, if this incident had been discovered late, the attacker could have fully utilized the stolen passwords to seize control of the internal network. Potential consequences could have led to a massive customer data leak, Ransomware encryption, business operations disruption, and severe damage to partner trust and brand reputation.

**Resolution:** Currently, the incident is fully contained on a single computer (Ground Zero). The malware has been eradicated, and the stolen access rights have been revoked. Long-term security tightening measures, especially upgrading the email filtering system and multi-factor authentication methods, are being deployed to prevent future risks.

---

## Alert Context
At approximately **10:30 (UTC+7) on June 30, 2026**, the SOC system monitored and recorded anomalous PowerShell execution signs, accompanied by continuous failed login sessions on the **Vick Teem** account at the **DESKTOP-6UTEIGR** machine. Recognizing these as signs of a targeted attack, the SOC officially triggered the Incident Response (IR) process.

## Implementation Process
The incident response process strictly adheres to the NIST Incident Response Lifecycle framework. The goal is to ensure the investigation process is conducted methodically and professionally.

The phases of the process include:

<div align="center">
  <img src="../media/images/section2/NIST-incident-Response-Life.png" width="600">
  <p><i>The phases of the NIST Incident Response lifecycle</i></p>
</div>

## 2.1 Phase 1: Preparation

Tools such as **CDIR-Collector** and **Hayabusa** were prepared and ready for incident response.

**Forensic-safe Principle:** 
Only copy artifacts; do not analyze or modify data on the victim's machine. Minimize software installation on the victim's machine (minimal footprint). Keep a log of the entire collection process.

## 2.2 Phase 2: Detection and Analysis

Immediately upon receiving the alert from the SOC, the IR team was mobilized to approach the suspected machine. The priority objective in this phase is to isolate the crime scene regarding data and conduct Digital Forensics and Incident Response (DFIR) collection and analysis as quickly as possible before the attacker can erase their tracks. This process must absolutely adhere to the **forensic-safe** principle.

### Evidence Collection (Using CDIR-Collector)
To meet the above principle, the IR team utilized **CDIR-Collector**. This is a portable tool, run directly from a USB or network drive, helping to quickly copy critical artifacts without disrupting memory or other system files.

> **⚠️ Disclaimer:** This collection process prioritizes focusing on Windows Event Logs and the Registry. The reason is to keep the collected log volume concise, serving the rapid triaging of dangerous TTPs.

The core data collected includes:

**Windows Event Logs:** `Security.evtx`, `System.evtx`, `PowerShell/Operational.evtx`, `Sysmon/Operational.evtx`.

**Registry Hives:** `NTUSER.dat`, `SOFTWARE`, `SYSTEM`, `Amcache.hve`.

<div align="center">
  <img src="../media/images/section2/cdir-collector.png" width="800">
  <p><i>Running the CDIR-C tool for centralized evidence collection</i></p>
</div>

<div align="center">
  <img src="../media/images/section2/cdir-collected-folders.png" width="800">
  <p><i>Core data (Event Log, Registry) successfully extracted by CDIR</i></p>
</div>

### DFIR Analysis (Using Hayabusa)
After obtaining the raw data, manually reading logs using Event Viewer would be like finding a needle in a haystack. Therefore, the IR team utilized **Hayabusa** - a lightning-fast log analysis tool based on Sigma rules. The analysis method follows a standard investigation workflow:

<div align="center">
  <img src="../media/images/section2/triage-to-pivot.png" width="800">
  <p><i>The Triage -> Anchor -> Pivot investigation workflow</i></p>
</div>

**1. Triage & Identifying the Infected Machine:**
At the start, we don't rush to scan everything. The IR team will prioritize running Hayabusa with a narrow ruleset (only scanning High/Critical alerts). The goal is to filter out the noise, immediately finding the most obvious dangerous signs so the response team can isolate which machine is truly compromised, and simultaneously find the "anchor point" to trace the entire incident.

<div align="center">
  <img src="../media/images/section2/haya-detect-high-alert.png" width="800">
  <p><i>Selecting the High/Critical priority ruleset with Hayabusa</i></p>
</div>

<div align="center">
  <img src="../media/images/section2/haya-rule-summary.png" width="800">
  <p><i>Results of Hayabusa's narrow ruleset run</i></p>
</div>

We can clearly observe how effectively Hayabusa filters out log noise, reducing the received alerts from the log files by **98.64%**. This helps the IR team pinpoint which machine is actually compromised, while finding the "anchor point" to unravel the entire case.

<div align="center">
  <img src="../media/images/section2/haya-rule-summary-2.png" width="800">
  <p><i>Hayabusa successfully filtered out log noise</i></p>
</div>

**2. Selecting the Anchor Event:**
Based on the High/Critical alerts, the analyst needs to pick the clearest event, undoubtedly the most malicious behavior, as the **Anchor Event**. 

We clearly observed that at 10:51 AM, a cluster of behaviors appeared using `ProcDump` to dump the memory of `lsass.exe`. 

<div align="center">
  <img src="../media/images/section2/Anchor-Event.png" width="800">
  <p><i>List of High severity alerts recorded on DESKTOP-6UTEIGR</i></p>
</div>

Based on this observation, we select that behavior cluster as the anchor point. In a normal environment, no regular user like Vick Teem has any legitimate need to dump LSASS memory into a file. This behavior is 100% credential theft and is the most destructive link in the chain.

**3. Pivoting Around the Anchor Event (Expanding the Investigation):**
Once we have a solid anchor point, the next question is: *What happened before LSASS was dumped? And what did the attacker do afterward?* 
If we only keep the High/Critical ruleset, we will be partially "blind" because reconnaissance behaviors (like typing the `net user` command) or planting persistence are usually only flagged as Low or Medium. **That is why we must expand the ruleset to all rules (option 4)**, limiting the scope around the DESKTOP-6UTEIGR machine and the timeline of the Anchor Event. This helps redraw the big picture seamlessly.

<div align="center">
  <img src="../media/images/section2/haya-detect-med-alert.png" width="800">
  <p><i>Selecting the 4th ruleset for more comprehensive logging</i></p>
</div>

<div align="center">
  <img src="../media/images/section2/haya-expanded-rule-summary.png" width="800">
  <p><i>Results of Hayabusa's comprehensive ruleset run</i></p>
</div>

### Reconstructing the Attack Timeline (Kill Chain)
Based on the new data collected by Hayabusa's comprehensive ruleset, combined with the previously identified anchor point, we clearly see the full malicious behavior chain (Kill Chain) of the attacker on DESKTOP-6UTEIGR:

<div align="center">
  <img src="../media/images/section2/recap-dfir-timeline.png" width="800">
  <p><i>Attack Timeline (Kill Chain)</i></p>
</div>

However, this is not the complete picture of the incident. The log analysis process using Hayabusa only helps us see what happened from the moment the attacker gained execution rights (Execution) on the machine. The biggest question right now is: **How did the attacker get into the system in the first place?**

After interviewing the user **Vick Teem**, the IR team clarified the crux of the matter: at 08:12 AM on June 27, 2026, Vick Teem received a spoofed email from the Human Resources Department asking him to read a summary of new policies. Unfamiliar with Security Awareness practices, he clicked the link in the email. This link led to a fake Microsoft 365 login page. After Vick Teem logged in, the system stole his session and automatically downloaded a `.zip` file.

To prove this testimony, the IR team retrieved the mailbox and analyzed the files, gathering the following artifacts:

<table align="center" width="100%">
  <tr>
    <td align="center" width="33%" valign="top">
      <img src="../media/images/section2/phising-artifact1.png" width="100%"><br>
      <i>Artifact 1: Email Header Analysis</i>
    </td>
    <td align="center" width="33%" valign="top">
      <img src="../media/images/section2/phising-artifact2.png" width="100%"><br>
      <i>Artifact 2: AiTM Attack Mechanism</i>
    </td>
    <td align="center" width="33%" valign="top">
      <img src="../media/images/section2/phising-artifact3.png" width="100%"><br>
      <i>Artifact 3: Payload Delivery Analysis</i>
    </td>
  </tr>
</table>

---

### Full Incident Timeline Reconstruction

Combining the Initial Access context (Email/AiTM analysis) and DFIR analysis (technical logs), we have successfully reconstructed the **entire attack lifecycle (Full Kill Chain)** on DESKTOP-6UTEIGR:

<div align="center">
  <img src="../media/images/section2/incident-timeline.png" width="1000">
  <p><i>Full Incident Timeline (Full Kill Chain Reconstruction)</i></p>
</div>

| Time | Tactic | Technique | Behavioral Analysis |
| :--- | :--- | :--- | :--- |
| 06/27/2026 08:12 AM | **Initial Access** | Phishing (T1566.002)<br>AiTM (T1557)<br>Malicious File (T1204.002) | Victim fell for a spoofed email. Session cookie was stolen, forcing the automatic download of the disguised file `ChinhSachNhanSu_2026.pdf.lnk`. |
| 06/30/2026 10:36 AM | **Execution** | Command/Scripting (T1059.003) | Victim accidentally double-clicked the LNK file, triggering `powershell.exe` to run malware, giving the hacker a foothold. |
| 06/30/2026 10:40 AM | **Discovery** | Account Discovery (T1087.001) | Using built-in tools (`net user`, `net localgroup`, `cmdkey /list`) to probe accounts and network policies. |
| 06/30/2026 10:51 AM | **Credential Access** | OS Credential Dumping (T1003.001) | **(Anchor Event)** Hacker dumped OS memory via `procdump.exe` to steal user NTLM hashes. |
| 06/30/2026 10:59 AM | **Persistence** | Registry Run Keys (T1547.001) | Hacker overwrote the Registry (`Run` keys branch) ensuring the payload automatically reactivates every time the computer boots. |

**MITRE ATT&CK Navigator Mapping:**
To gain a strategic view of the attacker's modus operandi (TTPs), all techniques in the Kill Chain were mapped onto the MITRE ATT&CK matrix:

<div align="center">
  <img src="../media/images/section2/mitre-navigator-1.png" width="1000">
  <p><i>MITRE ATT&CK Navigator Map (Part 1)</i></p>
</div>

<div align="center">
  <img src="../media/images/section2/mitre-navigator-2.png" width="1000">
  <p><i>MITRE ATT&CK Navigator Map (Part 2)</i></p>
</div>

**Scope of Impact:** Through in-depth analysis of login logs (Logon Summary), no anomalous network traffic or unauthorized login behaviors to other devices in the domain (No Lateral Movement) were recorded. The intrusion was confirmed to be contained solely on the DESKTOP-6UTEIGR endpoint.

## 2.3 Phase 3: Containment, Eradication & Recovery

Based on the reconstructed big picture (Kill Chain) from technical logs and offline evidence, the IR team began executing specific response measures:

### 1. Containment

**Network Isolation:** Immediately isolated the **DESKTOP-6UTEIGR** machine from the internal network. Thanks to early detection and the confirmation of "No Lateral Movement" in Phase 2, this move ensured the malware was completely locked down at Ground Zero.

**Account Suspension:** Temporarily locked the `Vick Teem` account on the Active Directory and Microsoft 365 systems. This prevents the attacker from further abusing the Session Cookie stolen from the AiTM campaign to eavesdrop on emails or SharePoint.

**Block IoCs:** Added the malicious IP address (`198.51.100.45`) and the phishing domain (`login.owlwatch-portal-internal.xyz`) to the company-wide Firewall/Proxy Blacklist to block C2 connections and prevent other employees from falling into the trap.

### 2. Eradication

**Remove Persistence (T1547.001):** Located and deleted the illicit keys in the `Run` Registry branch (created at 10:59) to dismantle the malware's auto-start mechanism.

**Clean Up Artifacts:** Terminated malicious processes, deleted the payload `.zip` file, and the disguised `ChinhSachNhanSu_2026.pdf.lnk` shortcut file. Concurrently searched for and deleted the `lsass_dump.dmp` file dumped in the Temp directory.

**Revoke Session:** Revoked all valid active sessions of the `Vick Teem` account to completely invalidate the AiTM Cookie held by the hacker.

### 3. Recovery

**Reset Credential:** Forced a new password reset for `Vick Teem` and reconfigured their MFA device.

**Restore & Monitor:** After confirming the DESKTOP-6UTEIGR machine was clean of malware, reconnected it to the internal network and placed it on a special monitoring list (High Monitoring) on the EDR for 48 hours.

---

## 2.4 Phase 4: Post-Incident Activity

This incident exposed several weaknesses in both technical processes and human factors. The IR team proposed long-term remediation actions:

**Fix Email Security Vulnerabilities (Mitigating T1566.002):** Shift the DMARC/SPF/DKIM policies from "Warning" mode to "Hard Reject". Any IP spoofed email that fails authentication must be dropped directly at the Mail Gateway, not allowed to reach the user's Inbox.

**Prevent AiTM Phishing (Mitigating T1557):** Traditional OTP MFA proved ineffective against Reverse Proxies. The company needs to upgrade authentication methods to **FIDO2 (Security Keys)** or apply Conditional Access policies (Only allowing logins from Compliant Devices).

**Fine-tune SIEM/EDR Alerting Rules:** Write Critical-level alert rules for any behavior using `procdump.exe` or anomalous processes attempting to acquire handles (access) to the `lsass.exe` memory (Mitigating T1003.001). Set up alerts for modifications to Run/RunOnce Registry keys originating from command interpreters like `powershell.exe` or `cmd.exe`.

**Security Awareness Training:** The infection incident stemmed from a new employee lacking vigilance. An immediate training session for the entire company should be organized on how to identify Phishing emails (examining Return-Paths, Typo-squatting) and absolute rules against curiously double-clicking strange files with `.lnk` extensions.
