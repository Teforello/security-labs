# Security Labs

Hands-on lab work and documented investigations, built while training toward
SOC/security operations roles.

## Flagship project

- [Home SOC Lab](./home-soc-lab.md) — a connected detection & response
  pipeline combining vulnerability assessment, network IDS, SIEM
  correlation, EDR, and SOAR automation across six tools, with two live
  integrations (Suricata → Splunk, Wazuh → Shuffle)

## Individual lab write-ups

- [Splunk](./splunk-lab-notes.md) — SIEM basics, log ingestion, search,
  dashboard panel
- [Suricata](./suricata-lab-notes.md) — network IDS, alert triage on a
  real investigation PCAP, attacker/victim identification
- [Nessus & OpenVAS](./nessus-openvas-lab-notes.md) — vulnerability
  scanning, direct comparison of two scanners against the same target
- [Wazuh](./wazuh-lab-notes.md) — EDR/XDR deployment, real endpoint
  detection, MITRE ATT&CK and CIS benchmark reporting
- [Shuffle](./shuffle-lab-notes.md) — SOAR workflow automation, webhook
  triggers
- [Wazuh → Shuffle integration](./wazuh-shuffle-integration-notes.md) —
  wiring a real EDR alert to trigger automated SOAR response

## Profiles

HackTheBox: 73f0r3110 · TryHackMe: 73f0r3110
