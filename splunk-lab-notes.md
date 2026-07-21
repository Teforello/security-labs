# Splunk: SIEM Fundamentals — Log Ingestion, Search, and Visualization

## Objective

Get hands-on with the core SIEM workflow that underlies most SOC log
analysis work: install a SIEM platform, ingest real log data, write
targeted searches, and turn raw events into a visual, reusable dashboard.

## Environment

- **Platform:** Ubuntu (native, no VM — Splunk doesn't execute anything
  untrusted, so isolation wasn't necessary here)
- **Software:** Splunk Enterprise Free (10.4.1)
- **Data source:** the host's own `/var/log/auth.log` — sudo sessions,
  cron activity, and systemd session events

## Installation

Standard `.deb` install:
```bash
sudo dpkg -i splunk-10.4.1-linux-amd64.deb
```

Splunk refused to start under `sudo`, flagging it as a deprecated,
discouraged pattern — running a service like Splunk as root unnecessarily
widens the blast radius if it's ever compromised. The correct fix was to
hand ownership of the install to a regular user and run it as that user
going forward:
```bash
sudo chown -R $USER:$USER /opt/splunk
/opt/splunk/bin/splunk start --accept-license
```

First-run setup created the admin account, generated Splunk's internal
TLS certificates, validated its default ports (8000, 8089, 8065, 8191),
and brought the web UI up at `localhost:8000`.

## Ingesting real log data

`/var/log/auth.log` is owned by `syslog:adm` by default, which the
browser-based upload dialog (running as a regular user) can't read
directly. The fix was to copy the file to a location the current user
owns before uploading it:
```bash
sudo cp /var/log/auth.log ~/auth_log_sample.txt
sudo chown $USER:$USER ~/auth_log_sample.txt
```

Through **Add Data → Upload**, Splunk's source-type preview correctly
auto-detected event boundaries and timestamps — each log line became a
distinct, properly timestamped event. Since the format wasn't one of
Splunk's built-in recognized types, it required saving as a custom source
type before indexing. The result: **144 events indexed** from a single
local file.

## Searching and correlating

A few targeted searches demonstrated the core SPL workflow, from broad to
specific:

```spl
source="auth_log_sample.txt" sudo
```
Filters to sudo-related activity specifically.

```spl
source="auth_log_sample.txt" "session opened"
```
Every session-open event across sudo, cron, and login activity —
39 matching events.

```spl
source="auth_log_sample.txt" "session opened" | timechart span=1h count
```
Pipes the filtered results into `timechart`, bucketing counts into
1-hour windows — the step that turns a list of individual events into a
time-series pattern worth visualizing.

## Visualization and dashboarding

The bucketed search rendered as a column chart showing clearly bursty
activity — long flat stretches punctuated by a few sharp spikes tied to
actual usage, rather than constant, evenly-distributed noise. This was
saved as a persistent dashboard panel (**Auth Activity Dashboard** →
**Session Open Per Hour**), the actual reusable deliverable of the
exercise.

## Findings

Authentication and privileged-session activity on a personal machine is
naturally bursty rather than continuous — a pattern that matters because
it's exactly the kind of baseline a SOC analyst needs to establish before
meaningful anomaly detection is possible. Notably, the log ingestion
process itself generated a visible event in the data (Splunk indexing a
log file that recorded the very act of copying that file), a small but
concrete reminder that any monitored system is also monitoring itself.

## How this differs from a production SIEM deployment

This lab intentionally used a single local log file to focus on the core
mechanics. A production SOC environment differs in several important
ways:

- **Many correlated sources** (firewall, EDR, cloud audit logs, DNS, VPN)
  feeding one platform, rather than a single file
- **Scheduled and real-time alerting** replacing one-off manual searches
- **Heavy noise-reduction tuning** — most real-world spikes are routine
  (nightly jobs, backups), and separating signal from noise at scale is
  arguably the hardest part of real SIEM work
- **Threat intelligence enrichment**, cross-referencing observed IPs and
  hashes against known-bad indicator feeds
- **Audience-specific dashboards** — a Tier 1 analyst's live triage view
  looks nothing like a manager's weekly summary, even drawing from the
  same underlying data

## Key takeaway

This exercise covered the complete SIEM loop — ingest, parse, search,
visualize, and persist as a dashboard — using two genuine Linux
permissions problems (root execution, file ownership) as real
troubleshooting rather than a scripted happy path. Both were resolved
using the same underlying fix: correct file/process ownership, a
foundational concept that recurs constantly in security tooling well
beyond Splunk specifically.
