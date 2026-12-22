# SOC Home Lab: Wazuh SIEM & SSH Brute-Force Detection

---

## 1. Overview
Built a cloud-based Security Operations Center (SOC) home lab on Google Cloud Platform (GCP) using Wazuh SIEM to monitor Linux endpoints, simulate an SSH brute-force attack, and practice alert triage.

---

## 2. Lab Architecture
| Hostname | Role | Internal IP | Purpose |
| :--- | :--- | :--- | :--- |
| `siem-vm` | Wazuh SIEM | `10.0.0.2` | Manager, Indexer, and Dashboard |
| `linux-victim` | Monitored Host | `10.0.0.3` | Target SSH server running Wazuh Agent |
| `attacker-vm` | Attacker Host | `10.0.0.4` | Runs SSH brute-force simulation with Hydra |

---

## 3. Attack Simulation
* **Source:** `attacker-vm` (`10.0.0.4`)
* **Target:** `linux-victim` (`10.0.0.3`)
* **Technique:** SSH Brute Force (MITRE ATT&CK `T1110.001`)
* **Command:**
```bash
seq 1 15 > pass.txt
hydra -l testuser -P pass.txt -t 4 ssh://10.0.0.3
```

---

## 4. Detection & Alerts
Queried in Wazuh **Threat Hunting -> Events** using:
```kql
rule.id:(5710 OR 5712 OR 5760 OR 5763 OR 2502)
```

* **Rule `5710` (Level 5):** `sshd: Attempt to login using a non-existent user`
* **Rule `2502` (Level 10):** `syslog: User missed the password more than one time`

### Proof
![Alerts](Alerts.png)
![Dashboard](Dashboard.png)

---

## 5. SOC Triage Playbook (What to Do With Alerts)
1. Confirm source IP (`10.0.0.4`), target (`linux-victim`), and username (`testuser`).
2. Check whether any successful login occurred after the failed attempts.
3. Classify as **True Positive - Brute-Force Attempt** (no compromise if no session opened).
4. Block the source IP at the firewall or enable Wazuh Active Response.

---

## 6. Hardening & Recommendations
* Disable SSH password login; use SSH keys only.
* Restrict SSH (port 22) to IAP/VPN ranges.
* Enable Fail2ban or Wazuh Active Response for repeated auth failures.
* Review Wazuh SCA baseline checks to harden `linux-victim`.
