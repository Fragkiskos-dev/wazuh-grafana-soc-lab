# wazuh-grafana-soc-lab

# 🛡️ Enterprise-Style SOC Home Lab (Wazuh, Grafana, Splunk & Suricata)

A hands-on Security Operations Center (SOC) home lab designed to simulate real-world Tier-1/Tier-2 alert triage, host-based intrusion detection, network traffic inspection, and adversary emulation mapped to the **MITRE ATT&CK** framework.

---

## 🏗️ Lab Architecture & Stack

* **SIEM / XDR:** Wazuh Manager (`InfinityGear`) & Wazuh Indexer
* **Observability & SOC Dashboarding:** Grafana (Custom SOC Overview Dashboard)
* **Secondary SIEM & Log Analysis:** Splunk Enterprise
* **Network IDS/IPS & Firewall:** Suricata IDS, pfSense / FortiGate firewall telemetry
* **Monitored Endpoints:**
  * Linux Manager / Sensor (`InfinityGear`)
  * Windows Server (`WIN-SERVER`)
  * Windows Endpoint (`WIN-BM2LB0B5L2H`)

---

## 📊 Key Capabilities & Dashboards

### 1. Custom Grafana SOC Overview (`Wazuh SOC Overview - InfinityGear`)
Built a custom Grafana dashboard connected to Wazuh telemetry to streamline Tier-1 alert monitoring and triage:
* **Connected Agents Health Monitor:** Real-time tracking of `ACTIVE` vs. `DISCONNECTED` endpoints across Linux and Windows hosts.
* **Alert Volume & Severity Triage:** Live counters for total hourly alert volume and **High-Severity Alerts (Level 7+)** with time-series spike visualization.
* **Live Security Events Feed:** Real-time log stream displaying timestamp, agent ID, Wazuh Rule ID, severity level, and rule descriptions (e.g., `netstat` listening port changes via Rule `533`, `systemd` service state changes via Rule `40704`, and SELinux audit events via Rule `80730`).

### 2. Threat Hunting & MITRE ATT&CK Detection Validation
Executed simulated Windows attack behaviors on lab endpoints to validate rule firing, severity escalation, and MITRE ATT&CK mapping inside Wazuh Threat Hunting:
* **Execution & Defense Evasion:** PowerShell execution, Process Injection, and Disabling/Modifying Security Tools
* **Command & Control / Staging:** Ingress Tool Transfer
* **Discovery & Privilege/Persistence:** Account Discovery, Valid Accounts, Windows Service creation/modification, and Domain Policy Modification
* **Critical Alert Escalation:** Validated **Level 12+ critical alerts** for immediate incident escalation workflows.

---

## 🔍 Tier-1 Triage Workflow Practiced
1. **Monitor & Detect:** Identify anomalous spikes in Grafana or critical severity alerts (Level 7–12+) in Wazuh.
2. **Investigate & Enrich:** Inspect process trees, parent/child execution chains, listening ports, and source/destination IPs.
3. **Map & Classify:** Correlate activity against MITRE ATT&CK tactics and separate benign administrative activity (false positives) from true positives.
4. **Document & Escalate:** Record structured incident notes with remediation recommendations.

---

## 📸 Dashboard Previews
*(Tip: Upload your two screenshots to an `/images` folder in your repo and link them below!)*
* `images/grafana-soc-overview.png` – Custom Grafana Wazuh SOC Overview
* `images/wazuh-threat-hunting.png` – Wazuh Threat Hunting & MITRE ATT&CK Breakdown
