# Suricata: Network Intrusion Detection — From Raw Alerts to a Confirmed Compromise

## Objective

Get hands-on with a network intrusion detection system (IDS): install
Suricata, run it against a real packet capture, and practice the part of
the job that matters most — separating genuine signal from the noise
that dominates most raw alert output.

## Environment

- **Platform:** Ubuntu (native — offline PCAP analysis doesn't need
  isolation)
- **Software:** Suricata, installed via `apt`
- **Data:** a packet capture from the **HackTheBox Sherlock "Telly"**
  (Very Easy, SOC/Network Forensics category) — a network forensics
  investigation scenario centered on a single evidence file,
  `monitoringservice_export_202610AM-11AM.pcapng`

## Setup

```bash
sudo apt install suricata -y
sudo suricata-update
```

The second command pulls in the free **Emerging Threats Open** ruleset —
Suricata ships with no active detection rules by default, so this step is
what actually gives it something to check traffic against.

## Running the analysis

```bash
sudo suricata -r capture.pcapng -k none -l ~/suricata-logs/
```

- `-r` reads from a saved file instead of live traffic
- `-k none` disables checksum validation — PCAPs frequently show
  technically "invalid" checksums due to hardware offloading happening
  after the capture point, which would otherwise cause Suricata to
  silently ignore large portions of legitimate traffic
- `-l` sets the output directory

This produced two output formats from a single pass: `fast.log` (a
simple, human-readable line per alert) and `eve.json` (structured JSON
with full per-event detail) — both generated simultaneously by Suricata's
default configuration, not one derived from the other.

## Triaging the alert volume

The raw run produced **1,531 alert lines** — far too many to review
individually. The goal was to collapse that into a ranked list of
distinct alert *types*, so the rare, unusual ones would stand out against
the common, repetitive ones.

```bash
awk -F'\[\*\*\] ' '{print $2}' fast.log \
  | sed -E 's/^\[[0-9]+:[0-9]+:[0-9]+\] //' \
  | sed -E 's/[[:space:]]+$//' \
  | sort | uniq -c | sort -rn | head -20
```

This strips each alert line down to just its signature name, then counts
how often each unique signature occurs. The result:

```
879 SURICATA TCPv4 invalid checksum
631 SURICATA UDPv4 invalid checksum
 12 SURICATA STREAM 3way handshake excessive different SYNs
  4 ET INFO Spotify P2P Client
  3 ET INFO Python SimpleHTTP ServerBanner
  1 GPL ATTACK_RESPONSE id check returned root
  1 ET INFO Possible Kali Linux hostname in DHCP Request Packet
```

**1,510 of the 1,531 alerts (99%) were checksum-validation noise** — a
benign artifact of how the capture was made, not malicious activity, and
immediately discardable. That left 21 alerts worth actually reviewing,
which is where the real investigation happened.

## Following the signal

The standout finding: `GPL ATTACK_RESPONSE id check returned root` — a
signature that fires when a response body contains the literal output of
the Linux `id` command showing `uid=0(root)`. Attackers commonly run
`id` immediately after gaining code execution specifically to confirm
success and privilege level, which makes this a strong indicator of
confirmed root-level compromise rather than an attempted one.

Pulling the full event detail from the structured log:
```bash
jq 'select(.alert.signature=="GPL ATTACK_RESPONSE id check returned root")' eve.json
```
revealed a connection on **port 23 (Telnet)** where the server's response
confirmed root access had been obtained.

From the connection's flow direction and the involved port, the two
hosts' roles could be inferred: the host that initiated the connection
was the attacker, and the host running the exposed Telnet service was
the compromised victim. Telnet's complete lack of encryption makes it a
long-standing, well-known weak point on poorly-secured network devices
(routers, cameras, embedded systems) — precisely the mechanism large
IoT botnets have exploited at scale: scan for open Telnet, try
default or weak credentials, obtain instant root with no exploit
required.

A second alert — `ET INFO Possible Kali Linux hostname in DHCP Request
Packet` — independently supported the same conclusion: a device
identifying itself as Kali Linux had requested a DHCP address on the
same network, consistent with the attacking host operating locally
rather than remotely.

## Key takeaway

Real alert volume is overwhelmingly noise — in this case, 99% of it.
The actual analytical skill isn't reading every alert, it's rapidly
recognizing and discarding categories that don't matter so that the rare,
meaningful ones surface. Structured logging (`eve.json` queried with
`jq`) proved far more reliable for this than text-log parsing once a
specific field needed to be isolated — a preference worth carrying into
any future log analysis work, Suricata or otherwise.
