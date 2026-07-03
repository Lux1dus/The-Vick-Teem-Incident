# 1. Attack Simulation

**The project adopts the Assumed Breach model.** Hypothetical scenario: The victim, Vick Teem, falls into an AiTM (Adversary-in-The-Middle) phishing trap, has their Session Cookie stolen, and accidentally executes the payload `ChinhSachNhanSu_2026.pdf.lnk`. The technical simulations (using the Atomic Red Team framework) in this section will begin from the **Execution** phase onwards, aiming to generate accurate log data (artifacts) for the incident investigation and analysis process.

## 1.1 Execution Scenario

We will simulate 4 primary techniques:

| Technique ID | Tactic | Technique Name |
| :--- | :--- | :--- |
| **T1059.003** | Execution | Command and Scripting Interpreter |
| **T1087.001** | Discovery | Local Account Discovery |
| **T1003.001** | Credential Access | OS Credential Dumping |
| **T1547.001** | Persistence | Registry Run Keys / Startup Folder |

---

### 1.1.1 Technique T1059.003 (Command and Scripting Interpreter)

**Concept:** The attacker leverages legitimate, built-in command interpreters on Windows (such as `cmd.exe` or `powershell.exe`) to execute malicious code.

**Execution Behavior:** Running malicious scripts or passing commands directly into the terminal to interact with the system, download payloads, or alter security configurations.

**Traces Left Behind:** The system log (Sysmon Event ID 1 - Process Creation) will record the `cmd.exe` or `powershell.exe` processes being invoked along with anomalous parameters.

<div align="center">
  <img src="../media/images/section1/T1059.003-ART.png" width="800">
  <p><i>Command-line interface launching the PowerShell script (Atomic Red Team)</i></p>
</div>

<div align="center">
  <img src="../media/images/section1/T1059.003-EV.png" width="800">
  <p><i>Sysmon Event ID 1 recording the PowerShell process executing a batch script (T1059.003)</i></p>
</div>

---

### 1.1.2 Technique T1087.001 (Discovery: Local Account Discovery)

**Concept:** Gathering a list of local user accounts on the victim's machine to find targets for privilege escalation or lateral movement to other machines.

**Execution Behavior:** Using built-in system administration tools (LOLBins) such as `net user` or `net localgroup` commands to automatically enumerate accounts.

**Traces Left Behind:** Process creation logs (Sysmon Event ID 1) will capture distinctive command lines containing the `net user` keyword. Monitoring systems can easily detect this reconnaissance command sequence.

<table align="center" width="100%">
  <tr>
    <td align="center" width="50%">
      <img src="../media/images/section1/T1087..001-ART.png" width="100%"><br>
      <i>Executing Enumerate all accounts on Windows (Local)</i>
    </td>
    <td align="center" width="50%">
      <img src="../media/images/section1/T1087.001-EV.png" width="100%"><br>
      <i>Sysmon Event ID 1 detecting the reconnaissance command spawned from cmd.exe</i>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="../media/images/section1/T1087.001-EV-2.png" width="100%"><br>
      <i>Sysmon Event ID 1 detecting the account reconnaissance command (net user)</i>
    </td>
    <td align="center" width="50%">
      <img src="../media/images/section1/T1087.001-EV-3.png" width="100%"><br>
      <i>Sysmon Event ID 1 detecting the reconnaissance command via net1.exe</i>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="../media/images/section1/T1087.001-EV-4.png" width="100%"><br>
      <i>Sysmon Event ID 1 detecting the credential query command (cmdkey /list)</i>
    </td>
    <td align="center" width="50%">
      <img src="../media/images/section1/T1087.001-EV-5.png" width="100%"><br>
      <i>Sysmon Event ID 1 detecting the user group enumeration command (net localgroup)</i>
    </td>
  </tr>
</table>

---

### 1.1.3 Technique T1003.001 (Credential Access: OS Credential Dumping - LSASS Memory)

**Concept:** A technique to extract the memory of the `lsass.exe` (Local Security Authority Subsystem Service) system process in order to steal cleartext passwords or password hashes (NTLM hashes) of logged-in users.

**Execution Behavior:** The attacker uses tools like ProcDump, Mimikatz, or abuses the `comsvcs.dll` library file to dump LSASS memory into a file.

**Traces Left Behind:** Records LSASS access logs and the creation of a `.dmp` file in the Temp directory. Simultaneously, it records the execution of the `procdump.exe` process. These typically generate High/Critical severity alerts.

<div align="center">
  <img src="../media/images/section1/T1003.001-ART.png" width="800">
  <p><i>Executing LSASS.exe Memory Dump via ProcDump</i></p>
</div>

<table align="center" width="100%">
  <tr>
    <td align="center" width="50%">
      <img src="../media/images/section1/T1003.001-EV.png" width="100%"><br>
      <i>Sysmon Event ID 1 recording cmd.exe invoking the ProcDump tool</i>
    </td>
    <td align="center" width="50%">
      <img src="../media/images/section1/T1003.001-EV-2.png" width="100%"><br>
      <i>Sysmon Event ID 10 recording the ProcDump tool accessing LSASS memory</i>
    </td>
  </tr>
</table>

---

### 1.1.4 Technique T1547.001 (Persistence: Run Keys)

**Concept:** Establishing a persistence mechanism by configuring the malware to run stealthily automatically every time the operating system boots up or the user logs in.

**Execution Behavior:** Using the `reg.exe` tool to insert the malware file path into auto-start Registry keys. Typically, this targets the `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` branch.

**Traces Left Behind:** Sysmon Event ID 13 (Registry Event) logs will catch anomalous write (SetValue) actions into the Run/RunOnce Registry branches.

<div align="center">
  <img src="../media/images/section1/T1547.001-ART.png" width="800">
  <p><i>Executing Reg Key Run</i></p>
</div>

<table align="center" width="100%">
  <tr>
    <td align="center" width="50%">
      <img src="../media/images/section1/T1547.001-EV.png" width="100%"><br>
      <i>Sysmon Event ID 1 displaying the Registry write behavior for Persistence</i>
    </td>
    <td align="center" width="50%">
      <img src="../media/images/section1/T1547.001-EV-2.png" width="100%"><br>
      <i>Sysmon Event ID 13 displaying the Registry write behavior</i>
    </td>
  </tr>
</table>
