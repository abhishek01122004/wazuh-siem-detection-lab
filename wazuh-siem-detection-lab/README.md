# Wazuh SIEM Detection Lab

A self-directed, single-PC home lab built to practice detection engineering and incident
response using **Wazuh 5.0** (SIEM/XDR), simulating real attacker behaviour, identifying a
detection gap, engineering a custom detection rule, and wiring up an automated response
that blocks a brute-force attacker's IP — all without manual intervention.

📄 **Full write-up:** [report.pdf](./report.pdf)

## Architecture

![Lab architecture](./architecture-diagram.png)

Three VirtualBox VMs on an isolated host-only network (`vboxnet0`), each with a separate
NAT adapter for internet access only:

| VM | Role | Resources |
|---|---|---|
| Wazuh Server | SIEM manager + dashboard | 4 GB RAM, 2 CPU |
| Ubuntu Server 22.04 LTS | Victim endpoint + Wazuh agent | 2 GB RAM, 1 CPU, 15 GB disk |
| Kali Linux | Attacker | 2 GB RAM, 2 CPU |

## What's inside

- **Attack simulation** — SSH brute force, login attempts against a non-existent user,
  an Nmap port scan, privilege escalation/persistence, and File Integrity Monitoring (FIM)
  tamper detection.
- **Detection gap analysis** — the Nmap scan produced no alert by default, since Wazuh's
  host-based agent reads logs, not raw network traffic. Documented with a recommended fix
  (pairing a network IDS such as Suricata alongside the host agent).
- **Custom detection rule** ([`rules/custom-lab.yaml`](./rules/custom-lab.yaml)) — closes
  a real gap in the built-in ruleset: the stock `linux` integration only flags a
  *successful* root SSH login, not repeated *failed* root login attempts. Written in
  Wazuh 5.0's YAML rule format, mapped to MITRE ATT&CK T1110 (Brute Force), and promoted
  through the Draft → Test → Custom pipeline.
- **Automated Active Response** — a monitor watches for repeated SSH authentication
  failures and triggers `block-ip`, which blocks the attacker's IP (falling back from
  `firewalld` to `iptables` automatically) for a 180-second stateful window.

## Results at a glance

| Attack | Technique (MITRE ATT&CK) | Detected by default? |
|---|---|---|
| SSH brute force (valid user) | T1110 – Brute Force | ✅ Yes |
| SSH brute force (non-existent user) | T1110 – Brute Force | ✅ Yes |
| Nmap port scan | T1046 – Network Service Discovery | ❌ No — documented gap |
| Privilege escalation / persistence | T1136 / Account Manipulation | ✅ Yes |
| File tampering (create/modify/delete) | — (FIM) | ✅ Yes |
| Failed root SSH login | T1110 – Brute Force | ⚠️ Only after custom rule |

## Screenshots

| | |
|---|---|
| ![Attack 1](./screenshots/attack-1-bruteforce.png) SSH brute force | ![Attack 5](./screenshots/attack-5-fim.png) FIM: created/modified/deleted |
| ![Custom rule](./screenshots/custom-rule-triggered.png) Custom rule firing (High, Brute Force) | ![Active response](./screenshots/active-response-blocked.png) Attacker IP blocked (100% packet loss) |

More screenshots, covering every attack and the full custom-rule and active-response
build process, are in [`screenshots/`](./screenshots).

## Reproducing this lab

1. Build three VirtualBox VMs as above, on a shared host-only network (`vboxnet0`) plus
   individual NAT adapters.
2. Install the Wazuh server from the official OVA; install Ubuntu Server with OpenSSH
   enabled and a Wazuh agent; install Kali Linux.
3. Confirm the agent shows **Active** in the Wazuh dashboard.
4. Run the attacks (commands are in [report.pdf](./report.pdf), Section 3).
5. Import [`rules/custom-lab.yaml`](./rules/custom-lab.yaml) via **Ruleset management →
   Rules → Create rule → YAML Editor**, under a new `System Activity` integration, and
   promote it Draft → Test → Custom.
6. Create a matching detector bound to that integration.
7. Configure an Active Response (`block-ip`, Local, Stateful, 180s) and an Alerting
   Monitor (Extraction Query, `wazuh-findings-v5-system-activity`, 1-minute interval)
   as described in the report (Section 5).

## Key lessons

- Host-based SIEM detection is log-dependent — reconnaissance that produces no log entry
  needs network-layer visibility a host agent alone can't provide.
- Wazuh 5.0 detectors bind to exactly one integration each — extending coverage with a
  custom rule set requires a new detector, not editing an existing one.
- Active Response monitors only evaluate findings generated *after* they're created —
  testing requires re-triggering the attack once the monitor is live.

## Tech stack

Wazuh 5.0 (SIEM/XDR) · Oracle VirtualBox 7.x · Kali Linux · Ubuntu Server 22.04 LTS ·
Hydra · Nmap · YAML · iptables

## Author

**Abhishek Gopalakrishnan**
[LinkedIn](https://www.linkedin.com/in/abhishek-gopalakrishnan-3a96033b6) ·
[GitHub](https://github.com/abhishek01122004) · abhuiyer@gmail.com
