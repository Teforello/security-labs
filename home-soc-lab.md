# Home SOC Lab: A Connected Detection & Response Pipeline

## Overview

This project documents a self-built home security operations lab combining
vulnerability assessment, network intrusion detection, log correlation,
endpoint detection and response (EDR), and security orchestration and
automated response (SOAR) — six tools across three functional pillars,
with two of them wired into genuine, automatically-triggering pipelines
rather than standalone demos.

The goal wasn't just to install six tools. It was to understand how they
fit together the way a real SOC environment does: overlapping coverage,
one tool's output feeding another, and automated response replacing
manual triage where possible.

## Architecture

```
 Vulnerability Assessment          Network Detection            Endpoint Detection & Response
 ─────────────────────────         ──────────────────            ──────────────────────────────
   Home router                       Network traffic (PCAP)         Windows 10 PC
        │                                  │                              │
        ▼                                  ▼                              ▼
  Nessus  +  OpenVAS                    Suricata                       Wazuh agent
  (both evaluated)                   (network IDS)                    (EDR/XDR)
        │                                  │                              │
        ▼                                  ▼                              ▼
   OpenVAS                              Splunk                        Shuffle
 (standardized scanner)             (SIEM correlation)              (SOAR automation)
```

Two of these arrows are live, working pipelines, not just a diagram:
**Suricata's alerts are ingested into Splunk**, where a correlation rule
identifies multi-signal indicators of compromise; and **Wazuh's alert
engine automatically calls a Shuffle webhook**, triggering an automated
workflow with zero manual intervention.

## Pillar 1: Vulnerability Assessment

**Tools:** Nessus Essentials, OpenVAS (Greenbone Community Edition)
**Target:** a home network router

Both scanners were deliberately run against the same target to compare
results directly, rather than assuming either one alone gave complete
coverage.

| | Nessus | OpenVAS |
|---|---|---|
| Medium finding | SSL Certificate Cannot Be Trusted (port 443/HTTPS) | Cleartext Transmission of Sensitive Info via HTTP (port 80) |
| Low finding | DHCP Server Detection | TCP Timestamps Information Disclosure |
| Setup | Tenable's own installer, activation-code registration | Docker Compose, full NVD CVE database built from scratch on first run |

Both Medium findings point at the same underlying weakness from
different angles: the router's admin login isn't fully protected in
transit — the certificate meant to secure it can't be verified as
trustworthy, and the login page is separately reachable over
unencrypted HTTP, meaning credentials could be intercepted by anyone
observing traffic on the network.

**Zero overlap in findings** — the single most important result of this
comparison. Nessus's plugin logic flagged the HTTPS certificate trust
chain; OpenVAS's flagged the HTTP login form's lack of forced encryption.
Reading the certificate chain returned by Nessus also identified the
router as a ZTE device, self-signed by ZTE's own internal factory CA —
the same certificate almost certainly reused across every unit of that
model.

**Decision: standardized on OpenVAS going forward.** Nessus Essentials
ties its license to one active installation at a time, which doesn't fit
a persistent home lab; OpenVAS is fully self-hosted with no such
restriction. Both tools remain part of the evaluation record — the
decision itself, backed by a real side-by-side comparison, is the
deliverable here, not "ran two scanners."

## Pillar 2: Network Detection → SIEM Correlation

**Tools:** Suricata, Splunk
**Data:** HackTheBox Sherlock "Telly" (retired) — a network forensics
investigation PCAP

Suricata was run offline against the PCAP using the free Emerging Threats
Open ruleset, producing 1,531 raw alerts. Triaging that volume was the
actual exercise: **1,510 of them (99%)** were a benign checksum-validation
artifact specific to how the PCAP was captured — not malicious activity.
The remaining 21 contained the real signal, most notably:

- `GPL ATTACK_RESPONSE id check returned root` — a Telnet session where
  the server's response confirmed root-level access was obtained, a
  strong indicator of a successful, confirmed compromise rather than a
  mere attempt
- `ET INFO Possible Kali Linux hostname in DHCP Request Packet` — the
  attacking device's own DHCP request leaked its OS identity

From the flow direction and port (23/Telnet — a protocol with no
encryption at all), the two hosts in this exchange were identified:
`192.168.72.131` as the attacker, `192.168.72.136` as the compromised
victim.

**Connecting it to Splunk:** Suricata's structured `eve.json` output
(not the flatter `fast.log`) was ingested into Splunk as a second data
source. A correlation search was then built:

```spl
source="eve.json" alert.signature=*
| stats dc(alert.signature) as distinct_alerts, values(alert.signature) as alert_types by src_ip
| where distinct_alerts > 1
| sort -distinct_alerts
```

Rather than counting raw alert volume, this groups alerts by source IP and
counts how many *distinct kinds* of alerts each IP triggered — a
repeated identical alert doesn't inflate the score, but a source doing
several *different* suspicious things does. This independently
re-confirmed both hosts identified during manual PCAP analysis, this time
purely from aggregate log data: `192.168.72.136` triggered 4 distinct
alert types (including the root-access confirmation and a Python
SimpleHTTP server — a common post-compromise staging step), and
`192.168.72.131` triggered 3 (including the Kali DHCP leak) — while every
other IP in the capture triggered only one repeating, harmless alert type.

## Pillar 3: Endpoint Detection & Response → SOAR Automation

**Tools:** Wazuh (manager + Windows agent), Shuffle
**Target:** a physical Windows 10 PC, kept separate from the lab
laptop specifically to avoid resource contention

A Wazuh agent was deployed to a genuine second machine on the home
network — deliberately not a VM on the same host, since EDR is a
host-based visibility model fundamentally different from the
network-based tools above (an EDR agent has no visibility into raw
network traffic, and correspondingly a NIDS like Suricata has no
visibility into what's happening inside a specific endpoint — the two
are complementary, not redundant).

A deliberate failed-login test (Windows Event ID 4625) was detected within
about a minute, correctly classified under Wazuh rule 60122
("Logon Failure - Unknown user or bad password", severity level 5) — the
same detection pattern that underlies real-world brute-force and
credential-stuffing alerting.

**Connecting it to Shuffle:** a custom Wazuh integration script was
written and registered in `ossec.conf` to call a Shuffle webhook
whenever an alert of level 5 or higher fires. Getting this working
end-to-end required two real fixes:

1. The manager's minimal container had no `pip`/package manager, so the
   script was rewritten to use Python's built-in `urllib` instead of the
   third-party `requests` library — zero dependencies.
2. Wazuh's documented argument convention (`alert_file`, `api_key`,
   `hook_url` at fixed positions) didn't match this environment's actual
   behavior — confirmed by enabling Wazuh's integrator debug logging and
   reading the real invocation. Rather than chase the "correct" documented
   index, the script was made to scan all provided arguments and pick out
   whichever one starts with `http` — resilient to argument order instead
   of dependent on it.

**Result:** triggering a real failed login on the Windows PC now
automatically produces a Shuffle execution with the real rule
description, severity, and agent name — no manual trigger, no `curl`,
no human in the loop. A second, unplanned Windows event ("User account
changed", level 8) was forwarded automatically during testing too,
confirming the integration generalizes rather than being narrowly tied
to one test case.

## Automation, Lightweight Edition: SOAR Without Heavy Infrastructure

Shuffle was run via its free cloud tier rather than self-hosted — a
deliberate contrast to the Docker-heavy setups elsewhere in this project.
A simple webhook-triggered workflow was built and verified two ways:
first via an internal test run, then by genuinely triggering it from an
external terminal with `curl`, confirming the difference between "runs
when I click a button inside the tool" and "actually reachable and
triggerable from the outside world" — the latter being the only one that
actually matters for a real detection-to-response pipeline.

## Key challenges and how they were resolved

| Challenge | Resolution |
|---|---|
| Nessus activation code tied to a different machine | Registered fresh through the correct "Register for Nessus Essentials" flow rather than the wrong "Offline Registration" path |
| OpenVAS's full NVD CVE database import (1999–2026) appeared to hang | Confirmed via `top` that PostgreSQL was genuinely at 100% CPU, not frozen — let it run to completion (~2 hours) rather than restarting blindly |
| Docker permission errors (recurring) | `usermod -aG docker`, understanding that group changes require a fresh session (`newgrp` or new terminal) to take effect |
| Wazuh dashboard container killed (exit 137 / OOM) | Diagnosed via `docker compose ps -a` and exit code interpretation; resolved with a targeted restart |
| Docker networking `EBUSY` DNS errors after repeated start/stop cycling | Full `docker compose down` + `up -d` to rebuild the internal network cleanly, without losing persisted data volumes |
| Wazuh integration script argument order didn't match documentation | Enabled Wazuh's own debug logging to observe real behavior instead of trusting docs; rewrote script to be order-independent |

## Skills demonstrated

- Vulnerability scanning and comparative analysis (Nessus, OpenVAS)
- Network intrusion detection and alert triage at scale (Suricata)
- SIEM log ingestion, SPL correlation search construction (Splunk)
- EDR/XDR deployment across a real multi-machine environment (Wazuh)
- SOAR workflow design and webhook-based automation (Shuffle)
- Docker and Docker Compose for multi-container security tooling
- Reading and interpreting X.509 certificates, Windows Event IDs, and
  Suricata/Snort-style rule signatures
- Systematic troubleshooting: exit code interpretation, debug logging,
  resource monitoring (`top`, `free`, `sensors`), and distinguishing
  environment issues from application-level bugs
