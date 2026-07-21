# Wazuh: Deploying a Real EDR Agent and Detecting a Live Security Event

## Objective

Get hands-on with an EDR/XDR platform — not just installing it, but
deploying a real agent to a genuine second machine and understanding
what makes endpoint detection architecturally different from every other
tool used so far in this project.

## Environment

- **Manager:** Ubuntu laptop, deployed via Docker Compose (Wazuh's
  official single-node setup)
- **Agent/endpoint:** a separate, physical Windows 10 PC on the same home
  network — deliberately not a VM on the same laptop, both to avoid
  resource contention with the manager's own containers and because a
  genuinely separate machine makes the eventual test more meaningful

## Why this tool is architecturally different

Every previous tool in this project either analyzed data already on the
local machine (Splunk, Suricata) or scanned a target purely from outside
over the network (Nessus, OpenVAS). Wazuh requires something different:
a small **agent** installed directly on the machine you want visibility
into. This is the actual definition of "endpoint" in EDR — deep
host-level detail (file changes, process activity, Windows Event Logs)
simply isn't observable from outside; it requires software running on
the endpoint itself.

## Manager deployment

One required prerequisite, easy to miss: the Wazuh indexer is
OpenSearch-based and needs a higher virtual memory map count than Ubuntu
ships with by default. Skipping this causes the indexer container to
silently exit immediately after starting, with no error message pointing
at the actual cause.

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

With that in place:
```bash
git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.6 --single-branch
cd wazuh-docker/single-node
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```

Worth noting: another heavy Docker stack (OpenVAS) was already running on
the same laptop from an earlier lab — it was deliberately paused first to
avoid contention between two large multi-container deployments
competing for the same limited resources. Compared to OpenVAS's roughly
two-hour first-time setup, Wazuh's manager was up and reachable in well
under thirty minutes, since it doesn't carry the same one-time large
database import.

## Deploying the agent

Through the dashboard's agent-deployment wizard, a Windows installer
command was generated and run directly on the target PC:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.6-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='<manager LAN IP>'
NET START Wazuh
```

The critical detail here: the manager address has to be the manager's
actual **LAN IP**, not `localhost` — on the Windows machine, `localhost`
would simply point back to itself. The agent connected successfully on
the first attempt, showing as active in the dashboard within about a
minute, with no firewall issues to work around.

## Detecting a real security event

A deliberate test: locking the Windows PC's screen and entering the
wrong password several times before logging in correctly.

**Result, roughly 1–2 minutes later:** the dashboard showed the matching
number of authentication failures, each logged under rule **"Logon
Failure - Unknown user or bad password"** (rule ID 60122, severity
level 5) — mapping back to Windows Event ID 4625 under the hood, parsed
and classified by Wazuh's own rule engine.

**Why this matters:** this is the exact detection pattern that underlies
brute-force and credential-stuffing alerting in a real SOC — a single
failed login is unremarkable, but the same rule engine is what would
flag a much larger burst of failures as a genuine attack pattern. Seeing
the full chain — raw OS event → agent parsing → manager rule match →
dashboard alert, inside about a minute — demonstrated the complete
detection pipeline a SOC analyst relies on daily.

## What the agent surfaced automatically, with no manual trigger

A few modules had already generated real results simply from normal
system activity, without any deliberate test:

- **MITRE ATT&CK mapping** — tactics (Impact, Defense Evasion,
  Persistence) already tagged against observed activity, useful for
  quickly framing findings in terms attackers' behavior rather than raw
  technical detail
- **Vulnerability detection** — 6 High and 2 Medium findings, mostly in
  installed desktop software rather than server-side services — a
  reminder that vulnerability exposure isn't limited to servers and
  network devices; everyday endpoint software carries real risk too
- **Security Configuration Assessment** — an automatic CIS Windows 10
  Benchmark scan, scoring 110 passed / 309 failed (26%). This is expected
  for a personal, non-hardened machine — the CIS benchmark is
  intentionally strict, and a low score here reflects normal desktop
  configuration rather than a specific flaw

## An open thread: File Integrity Monitoring

An attempt to trigger File Integrity Monitoring (creating, modifying,
and deleting a test file in a realtime-monitored directory) did not
produce a visible event in the dashboard, despite the underlying file
operations executing cleanly and FIM confirmed running well before the
test. Checking the agent's local log ruled out an initial-scan-still-in-
progress explanation.

The next diagnostic step — checking whether the event reached the
manager's own alert log directly, rather than relying on the dashboard
search — was identified but not yet completed. Left deliberately as an
open item rather than glossed over: knowing *where* to look next when a
result is inconclusive (agent log → manager log → dashboard search, in
that order) is itself the relevant skill, independent of whether this
specific case gets resolved.

## A reasoned-through (not tested) limitation: network visibility

Considered running a network scan from a separate machine against the
Windows agent to see whether Wazuh would detect it, but reasoned through
the expected outcome instead of running it: Wazuh's agent is
fundamentally host-based — it has no visibility into raw network traffic
arriving at the machine, and Windows doesn't log most incoming scan
activity to its own Security Event Log by default. The agent would very
likely see nothing.

This is precisely why real security architectures pair host-based EDR
with network-based intrusion detection (like Suricata, covered
separately in this project) — each covers a blind spot the other has.
Reasoning through an expected limitation, rather than needing to
empirically verify every claim by trial, is itself a useful skill worth
demonstrating.

## Key takeaway

This lab produced a complete, real detection pipeline: a deliberately
caused security event on a genuine second machine was detected,
classified, and surfaced on a dashboard within about a minute — with the
specific rule ID and severity level behind it identifiable, not just a
generic alert. Combined with the reasoning about EDR's host-based blind
spot, this lab is as much about understanding *where* endpoint detection
fits in a broader security architecture as it is about the tool itself.
