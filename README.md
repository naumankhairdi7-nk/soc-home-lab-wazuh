# SOC Home Lab: Wazuh SIEM Deployment, SSH Brute-Force Detection & Incident Response

## Executive Summary
Designed, deployed, and operated an end-to-end Security Operations Center (SOC) home lab on **Google Cloud Platform (GCP)** using **Wazuh SIEM** (Manager, OpenSearch Indexer, and Dashboard). To validate real-world detection engineering and alert triage workflows, I simulated an **SSH brute-force attack** from an isolated attacker VM against a monitored Linux endpoint, investigated the triggered high-severity alerts, remediated a critical SIEM storage outage (`Errno 28`), and documented a full NIST-aligned incident response and hardening playbook.

---

## Lab Architecture & Environment

All workloads run inside a dedicated GCP VPC (`us-central1-a`) using internal private IPs for lateral traffic and Identity-Aware Proxy (IAP) tunneling for secure administration.

| Hostname | Role | Internal IP | OS / Stack | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`siem-vm`** | Wazuh SIEM Server | `10.0.0.2` | Ubuntu 22.04.5 LTS | All-in-one Wazuh Manager, Indexer (OpenSearch), and Dashboard (HTTPS/443) |
| **`linux-victim`** | Monitored Endpoint | `10.0.0.3` | Ubuntu 22.04 LTS | Target SSH server running the Wazuh Agent |
| **`attacker-vm`** | Red Team / Adversary | `10.0.0.4` | Linux | Executes simulated SSH brute-force attacks using THC Hydra |

**Data Flow:**
`attacker-vm (10.0.0.4)` --[SSH/22 Brute Force]--> `linux-victim (10.0.0.3)` --[Wazuh Agent / Auth Logs]--> `siem-vm (10.0.0.2)` --> **Wazuh Dashboard (HTTPS)**

---

## Attack Simulation (Red Team Phase)

To generate realistic authentication telemetry against `linux-victim` (`10.0.0.3`), a dictionary attack was launched from `attacker-vm` (`10.0.0.4`) against OpenSSH using **THC Hydra** with a non-existent username (`testuser`) and 4 concurrent threads:

```bash
seq 1 15 > pass.txt
hydra -l testuser -P pass.txt -t 4 ssh://10.0.0.3
