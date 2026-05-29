[README.md](https://github.com/user-attachments/files/28390512/README.md)
# Cybersecurity Labs Portfolio

Bachelor of Cyber Security and Behaviour : Western Sydney University (Expected Nov 2026)
Lab environment: 4-VM Wazuh stack (Kali attacker, Ubuntu listener with Zeek + Suricata, Windows 10, Wazuh Server) on VMware Workstation, subnet 192.168.239.0/24.

---

## Lab 2 : Malicious Traffic Generation and Detection

**Goal:** Detect common attack patterns (recon, brute force, web scanning) against a home lab server using a layered SIEM stack.

**Tools:** Kali Linux, Nmap, Hydra, Nikto, Wazuh v4.14.3, Zeek, Suricata, Ubuntu 22.04

**What I did:**
1. Confirmed all agents (Listener, Kali, Windows 10) were active and reporting to Wazuh before generating any traffic.
2. Ran `nmap -sU -F` from Kali against the Listener VM and Windows 10 to simulate network reconnaissance.
3. Launched an SSH brute force with Hydra from Kali against the Listener VM (192.168.239.142).
4. Ran Nikto against a Python HTTP server on the Listener VM to simulate web vulnerability scanning.
5. Reviewed Wazuh alerts and Suricata `eve.json` to confirm which rules fired and where gaps existed.

**What I found:**
- Zeek rule 100904 caught the Nmap scan against the Listener VM and mapped it to T1046. The same scan against Windows 10 produced no alert: Zeek only triggers on locally rejected connections, so cross-VM scans to other hosts are a detection gap without routing all traffic through the Listener.
- Hydra SSH brute force was caught by Wazuh rules 5760 and 2502, with a clear spike visible in the timeline.
- Nikto fired Suricata rule 86700 with 9,193 hits across three MITRE techniques (T1595.002, T1110, T1046), but the breadth of that single rule means some technique tags are tangential : noted rather than over-engineered.

**What I learned:** Detection coverage depends entirely on traffic visibility; if packets do not pass through your sensor, the rule does not matter.

**Skills it proves:** `log analysis` | `threat detection` | `SIEM configuration` | `MITRE ATT&CK mapping` | `incident documentation`

---

## Lab 3 : Phishing and Credential Theft

**Goal:** Simulate a credential harvesting attack using a cloned login page and detect it across network and host-based tools.

**Tools:** Kali Linux, Social-Engineer Toolkit (SET), Zeek, Suricata, Windows Event Viewer, Wazuh

**What I did:**
1. Used SET Credential Harvester to clone the Facebook login page on the Kali attacker machine.
2. Directed a test user on the Windows 10 VM to submit credentials to the cloned site.
3. Captured the harvested credentials in SET's terminal output.
4. Reviewed Zeek `conn.log` and Suricata `eve.json` for network-side indicators (unexpected HTTP POST to attacker IP).
5. Checked Windows Event Viewer for host-side artefacts and correlated findings across all three sources.

**What I found:**
- Network logs showed the HTTP POST from the Windows 10 VM (192.168.239.128) to the Kali attacker (192.168.239.130), providing a clear network indicator of compromise.
- Windows Event Viewer captured browser and network activity confirming the credential submission on the host side.
- Correlation across Zeek, Suricata and Windows logs produced a complete kill-chain picture: delivery, execution and exfiltration all visible in different sources.

**What I learned:** A phishing attack is trivially simple to execute and only detectable after the fact without user-behaviour controls or DNS filtering in place.

**Skills it proves:** `threat detection` | `log analysis` | `incident response` | `network traffic analysis` | `kill-chain analysis`

---

## Lab 4 : Insider Threat and Data Exfiltration

**Goal:** Simulate a malicious insider performing system enumeration and data exfiltration, then identify the detection artefacts left behind.

**Tools:** Kali Linux, Metasploit (psexec, msfvenom), Wazuh, Zeek, Suricata

**What I did:**
1. Gained initial access to the Windows 10 VM from Kali using Metasploit psexec with valid credentials.
2. Ran system enumeration commands mapped to T1082 (System Information Discovery).
3. Staged and exfiltrated a file over the network, covering T1020 (Automated Exfiltration), T1048 and T1041 (Exfiltration over C2 Channel).
4. Attempted log clearing to simulate T1070 (Indicator Removal).
5. Reviewed Wazuh alerts and Zeek connection logs for detection artefacts across the full attack chain.

**What I found:**
- Wazuh flagged the psexec lateral movement and the log-clearing attempt.
- Exfiltration over the existing C2 channel blended with normal traffic in Zeek `conn.log` : only anomalous volume distinguished it, highlighting why baseline baselining matters.
- Absence of Sysmon on the Windows agent meant process-level telemetry was not available, creating a visibility gap for the enumeration phase.

**What I learned:** Credential-based lateral movement is nearly silent without endpoint telemetry like Sysmon; network logs alone are not sufficient.

**Skills it proves:** `threat detection` | `log analysis` | `incident response` | `MITRE ATT&CK mapping` | `network traffic analysis`

---

## Exercise 1 : Governance, Risk and Compliance (Purple Team)

**Goal:** Validate PCI DSS network segmentation, patch management controls and brute force detection using a full purple-team approach (red attack, blue detection, GRC documentation).

**Tools:** Kali Linux, Metasploit, sqlmap, Wazuh v4.14.3, Splunk Enterprise 10.2.1, Splunk Universal Forwarder, Active Directory (Windows Server 2019, lab.local), DVWA

**What I did:**
1. Red team: used Metasploit `ms17_010_eternalblue` to test patch management; confirmed EternalBlue was not present after patching, but two VMware Tools CVEs (CVE-2025-41244, CVE-2025-41246) remained, representing a third-party patch gap.
2. Red team: used `smb_login` with a custom wordlist : 9,504 attempts in 5 minutes triggered account lockout, confirming the lockout policy was enforced. Wazuh rule 60204 fired on the brute force pattern.
3. Red team: ran sqlmap against DVWA to test integrity controls; used `auxiliary/scanner/ssh/ssh_login` to test segmentation : SSH reached all Linux VMs, confirming no network-layer segmentation.
4. Blue team: built three Splunk correlation rules (SQL injection detection, high-volume DVWA access, privilege escalation via Event IDs 4672/4673) and a PCI DSS segmentation dashboard using `firewall_logs` index.
5. GRC documentation: mapped all findings to ISO 27001 Annex A controls and the NIST CSF five-function model; exported Wazuh SCA results (24% CIS compliance, 84 passed / 263 failed) as CSV for auditor evidence.

**What I found:**
- Patch management gap: Windows Server had one hotfix from 2022 with no automated update enforcement; resolved manually, but VMware Tools CVEs remained (governance gap in third-party software).
- Privilege escalation: all 6 getsystem techniques blocked, but Wazuh generated zero alerts : a critical detection gap. Sysmon absence is the root cause.
- Segmentation: SSH reached all VMs, meaning PCI DSS segmentation was not enforced at the network layer; Wazuh detected every attempt, so detection controls were working even when preventive controls were not.
- Brute force: account lockout triggered after 9,504 SMB attempts; Wazuh rule 60204 confirmed.
- SCA: CIS Windows Server 2019 policy file had format incompatibilities with Wazuh v4.14.3, so the 24% compliance score is from a prior compatible scan : documented as a tooling gap rather than a control gap.

**What I learned:** A SIEM can only detect what reaches it; preventive controls that silently block attacks without generating events create a false sense of security.

**Skills it proves:** `GRC` | `risk assessment` | `compliance frameworks (ISO 27001, NIST CSF, PCI DSS)` | `SIEM configuration` | `log analysis` | `threat detection` | `vulnerability management` | `audit evidence collection`

---

## IAM Lab : Identity and Access Management (Blue Team)

**Goal:** Build an enterprise-grade IAM environment covering identity lifecycle management, privileged access, MFA enforcement and automated deprovisioning.

**Tools:** Active Directory (Windows Server 2019), Okta Integrator Free Plan, Duo Security, Kerberos, Impacket (`GetUserSPNs.py`), Wazuh, PowerShell

**What I did:**
1. Promoted a Windows Server 2019 domain controller for `lab.local`; built OU structure (`OU=IAM ting`) with sub-OUs for Users, Groups and Computers; created standard user `user.jmay1` and added `squil` to Domain Admins.
2. Simulated a Kerberoasting attack by registering an SPN on `user.jmay1` (`MSSQLSvc/...`) and extracting the TGS hash with Impacket. Confirmed RC4 encryption exposed an offline-crackable hash, then remediated by enforcing AES-only encryption (msDS-SupportedEncryptionTypes = 24) per-account and via domain-wide GPO.
3. Integrated Okta with AD via the Okta AD Agent; configured JIT provisioning, hourly sync, geolocation-based conditional access (`Lab-Conditional-Access` policy), and auto-deprovisioning. Verified deprovisioning by disabling `user.jmay1` in AD and confirming Okta deactivated the account within the scheduled sync window.
4. Installed Duo Security on the Windows Server 2019 and configured it for RDP MFA. Enabled RDP via registry (`fDenyTSConnections = 0`) and tested end-to-end login with push notification approval.
5. Documented all IAM controls against Nielsen's heuristics, Secure-by-Design and Privacy-by-Design principles in the assessment report.

**What I found:**
- Kerberoasting produced a crackable RC4 hash before remediation; after enforcing AES-only, `GetUserSPNs.py` returned an AES-256 hash that is computationally infeasible to crack offline with standard tooling.
- JIT deprovisioning worked as designed: disabling an account in AD propagated to Okta within the 60-minute sync window, with no manual intervention required in Okta.
- Duo MFA intercepted the RDP session correctly; the push notification appeared on the enrolled device before the session was established.
- Free-tier policy restrictions in Duo limited some advanced policy configurations, which would not apply in a licensed enterprise deployment.

**What I learned:** Automated identity lifecycle management removes the human delay that makes stale accounts one of the most common audit findings; the control is only as fast as the sync interval.

**Skills it proves:** `identity and access management (IAM)` | `privileged access management (PAM)` | `multi-factor authentication (MFA)` | `Active Directory administration` | `Joiner-Mover-Leaver (JML) lifecycle` | `access governance` | `conditional access policy configuration` | `threat detection`

---

## Lab 7 : Crisis Communication Simulation

**Goal:** Practise structured incident communication under a ransomware scenario, producing stakeholder-appropriate outputs for internal and external audiences.

**Tools:** Incident factsheet framework, communications team briefing, public media statement and FAQ templates

**What I did:**
1. Received a simulated ransomware scenario with partial information and a tight timeline.
2. Produced a Phase 1 internal factsheet documenting confirmed facts, unknowns and immediate containment actions for the communications team.
3. Drafted Q&A briefing notes for the communications team covering likely media and stakeholder questions.
4. Produced a Phase 2 holding media statement and public FAQ calibrated to disclose required information without speculation or premature attribution.
5. Reviewed drafts against crisis communication principles: accuracy, consistency, audience-appropriate language and avoiding commitment on unconfirmed facts.

**What I found:**
- The hardest part is not the writing : it is discipline around what not to say when facts are still unknown. Speculative statements in early communications become liabilities.
- Audience segmentation matters: the internal factsheet and the public statement serve different purposes and must be drafted separately, even when the underlying facts are the same.

**What I learned:** In an incident, the communications team needs facts, not conclusions : your job is to tell them what you know, what you do not know and what you are doing about it.

**Skills it proves:** `incident response` | `crisis communication` | `stakeholder management` | `security documentation` | `risk communication`

---

*Environment: VMware Workstation, Ubuntu 22.04, Windows Server 2019, Windows 10, Kali Linux 2024*
*SIEM stack: Wazuh v4.14.3, Splunk Enterprise 10.2.1, Zeek, Suricata*
*Certifications in progress: CISSP, CRISC, SC-200*
