# SOC Home Lab: Wazuh SIEM & SSH Brute-Force Detection

## Overview
Built a cloud-based Security Operations Center (SOC) home lab on **Google Cloud Platform (GCP)** using **Wazuh SIEM** to monitor Linux endpoints, simulate an SSH brute-force attack, and practice SOC alert triage.

## Architecture
| Hostname | Role | Internal IP | Purpose |
| :--- | :--- | :--- | :--- |
| `siem-vm` | Wazuh SIEM | `10.0.0.2` | Manager, Indexer, and Dashboard |
| `linux-victim` | Monitored Host | `10.0.0.3` | Target SSH server running Wazuh Agent |
| `attacker-vm` | Attacker Host | `10.0.0.4` | Runs SSH brute-force simulation with Hydra |

## Attack Simulation
* **Source:** `attacker-vm` (`10.0.0.4`)
* **Target:** `linux-victim` (`10.0.0.3`)
* **Technique:** SSH Brute Force (**MITRE ATT&CK `T1110.001`**)
* **Command:**
  ```bash
  seq 1 15 > pass.txt
  hydra -l testuser -P pass.txt -t 4 ssh://10.0.0.3
