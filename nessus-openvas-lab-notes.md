# Nessus vs. OpenVAS: A Direct Vulnerability Scanner Comparison

## Objective

Run two different vulnerability scanners against the same target and
compare results directly, rather than assuming either one alone provides
complete coverage — and use that comparison to make a deliberate,
justified choice about which to standardize on going forward.

## Environment

- **Platform:** Ubuntu (native)
- **Target:** a home network router — chosen over scanning the laptop
  itself, since a router exposes more real surface area (web admin
  panel, DHCP service, etc.)
- **Tools:** Nessus Essentials (Tenable) and OpenVAS / Greenbone
  Community Edition, deployed via Docker

## Part 1: Nessus

### Installation

A CPU architecture mismatch was caught before it became a problem — the
initial download defaulted to an ARM (`aarch64`) build, while the target
machine is `amd64`. Confirming the actual architecture with `uname -m`
before downloading avoided a failed install later.

```bash
sudo dpkg -i Nessus-10.12.1-ubuntu1604_amd64.deb
sudo systemctl start nessusd
```

### Registration

The more interesting problem came at activation. Nessus Essentials ties
its license to a single active installation — an existing activation
code already tied to a different machine failed silently at account
creation. The first fix attempt (Nessus's "Offline Registration" flow)
turned out to be the wrong path entirely, since that route is designed
for machines with no internet access and led to a dead-end error. The
correct fix was selecting **"Register for Nessus Essentials"**
specifically on the setup wizard, which issued a fresh, machine-specific
activation code and resolved the issue immediately.

### Scan and findings

A **Basic Network Scan** against the router returned:

| Severity | Finding | Why it matters |
|---|---|---|
| Medium (CVSS 6.5) | SSL Certificate Cannot Be Trusted — the router's HTTPS certificate is self-signed by an unrecognized CA | A browser can't verify the certificate belongs to a trusted authority, so it can't confirm you're really talking to the router and not something impersonating it — this weakens protection against man-in-the-middle attacks, though on an isolated home network the practical risk is low since an attacker would already need to be on the local network |
| Low (CVSS 3.3) | DHCP Server Detection — informational confirmation of the router's role on the network | Not a vulnerability by itself — just documents that the device is acting as the network's DHCP server, useful context for an attacker mapping the network but not exploitable on its own |

Reading the actual certificate chain in the finding output identified
the router as a ZTE device, self-signed using ZTE's own internal factory
certificate authority — almost certainly the same certificate baked into
every unit of that model at manufacture.

## Part 2: OpenVAS (Greenbone Community Edition)

### Installation via Docker

OpenVAS's traditional installation method — a dozen interdependent
services (PostgreSQL, Redis, the scanner engine, the web UI, and more)
installed individually via `apt` — is notoriously fragile. Greenbone now
officially recommends Docker Compose instead, which brings up the entire
stack as isolated, pre-configured containers in one step:

```bash
mkdir ~/openvas && cd ~/openvas
curl -f -O -L https://greenbone.github.io/docs/latest/_static/compose.yaml
docker compose up -d
```

This produced 16 healthy containers — a clear illustration of what
containerization actually buys you: a complex multi-service application
running cleanly with nothing installed directly onto the host.

### Working through setup friction

A few real issues came up before the first scan could run, each with a
distinct root cause:

- **Docker permission errors**, resolved by adding the user to the
  `docker` group and understanding that group membership changes require
  a fresh terminal session to take effect
- **No auto-generated credentials** — unlike some platforms, OpenVAS
  requires manually setting the admin password via a direct command
  against the running container
- **An empty scan-configuration list** at first attempt, traced back to
  `gvmd` building its entire CVE database from scratch on first run —
  importing NVD vulnerability data spanning 1999 through the present,
  then computing CVSS/CPE cross-references across all of it. This step
  alone took roughly 15–20 minutes with no incremental log output,
  which initially looked like a hang; confirming sustained CPU activity
  on the database process was what distinguished "still working" from
  "actually stuck."

**Total time from first install command to a completed scan: roughly two
hours** — almost entirely due to that one-time database build. This is
the single most significant practical difference from Nessus's setup.

### Scan and findings

Using the **Full and fast** scan configuration (chosen specifically to
keep scope comparable to Nessus's general-purpose scan, rather than a
narrower CVE-only config):

| Severity | Finding | Why it matters |
|---|---|---|
| Medium (4.8) | Cleartext Transmission of Sensitive Information via HTTP — the router's login password field is reachable over unencrypted HTTP, not only HTTPS | If someone logs in through the HTTP version of the page instead of HTTPS, the password travels across the network as plain text — anyone able to observe network traffic (e.g. on shared Wi-Fi) could capture it directly, no decryption needed |
| Low (2.6) | TCP Timestamps Information Disclosure — the device leaks system uptime via a TCP option, a minor OS-fingerprinting aid | Reveals how long the device has been running, which can help an attacker infer the OS/patch state or correlate activity across sessions — minor on its own, but the kind of small detail that adds up during reconnaissance |

Worth noting: OpenVAS initially reported "2 of 28" results. This reflects
its built-in **Quality of Detection (QoD)** scoring — each finding gets a
confidence rating, and anything below a 70% threshold is hidden by
default. Only 2 of the 28 raw findings met that bar, a different
approach to signal-versus-noise filtering than Nessus's straightforward
severity rating.

## Direct comparison

| | Nessus | OpenVAS |
|---|---|---|
| Medium finding | Untrusted SSL certificate (HTTPS, port 443) | Cleartext password field (HTTP, port 80) |
| Low finding | DHCP server detection | TCP timestamps disclosure |
| First-time setup | ~20 minutes | ~2 hours (one-time CVE database build) |
| Scan duration | ~16 minutes | ~1 hour 18 minutes |
| **Overlap in findings** | **None** | |

## Decision: standardizing on OpenVAS

Despite OpenVAS's heavier initial setup, it was chosen as the ongoing
scanner for this environment. Nessus Essentials' license model — tied to
one active installation at a time — doesn't suit a persistent lab setup
that may move across machines, while OpenVAS is fully self-hosted with
no such restriction. The one-time database build is a fixed cost, not a
recurring one.

## Key takeaway

Running two scanners against the identical target produced **zero
overlapping findings** — the single most important result of this
exercise. Nessus's plugin logic flagged the certificate trust chain;
OpenVAS's flagged the unencrypted login form. Neither scanner alone told
the complete story, which is precisely why real security teams often run
more than one vulnerability scanner rather than treating any single
tool's output as definitive.
