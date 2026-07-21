# Shuffle: Building and Verifying a Real SOAR Automation

## Objective

Get hands-on with a SOAR (Security Orchestration, Automation, and
Response) platform by building a trigger-to-action workflow, and prove
it actually executes end-to-end when fired from outside the platform —
not just from an internal "run" button, which is a meaningfully weaker
test.

## Environment

Shuffle's free cloud tier (shuffler.io) — no self-hosting required,
a deliberate contrast to the Docker-heavy setups used elsewhere in this
project. **Shuffle Core** (the manual workflow builder) was chosen over
**Shuffle Security** (a pre-built, guided use-case product), since the
goal was constructing something from scratch rather than following a
template.

## Building the workflow

1. Created a new workflow with a **Webhook** trigger — this generates a
   unique URL that, when hit, fires the workflow. This is the standard
   mechanism by which a real SOAR playbook gets triggered by an external
   event, such as a SIEM or EDR platform calling a webhook the moment it
   detects something.
2. Connected the trigger to a **Shuffle Tools** action
   (`repeat_back_to_me`) — a built-in action requiring no external API
   keys, ideal for confirming the pipeline mechanics work before wiring
   in a real integration.
3. Saved the workflow.

## Verifying it actually works — two different tests

**Internal test first:** running the workflow through Shuffle's own
built-in test mechanism returned `Status: FINISHED` with the expected
`"Hello world!"` result. This confirmed the workflow's internal logic was
correct, but it's a meaningfully weaker proof than it might seem — it
doesn't confirm the workflow is actually reachable from the outside
world.

**External test, which failed first and revealed something worth
knowing:**
```bash
curl -X POST <webhook_url> -d '{"test":"from my own terminal"}'
```
```json
{"success": false, "reason": "Hook doesn't exist. Make sure to start it!"}
```
The webhook trigger has its own separate **Start/Stop** toggle, distinct
from simply saving the workflow — internal test runs don't require it to
be active, but a genuine external request does. After starting the
webhook, the same `curl` command succeeded:
```json
{"success": true, "execution_id": "692fde41-2bbb-4626-b9c9-84e3f785fdaf"}
```
Confirmed in Shuffle's run history: the same execution ID, `FINISHED`,
the same result — this time genuinely triggered by an external system
(a terminal, over the internet) rather than a button inside the builder.

## Why the distinction matters

A workflow that only "works" when run manually inside its own builder
provides false confidence — in a real deployment, nothing manually clicks
"run" when an attacker does something suspicious; the whole point of
SOAR is that the trigger fires itself. Verifying the actual external
path, not just the internal test button, is what separates "I built
something that looks correct" from "I built something that actually
functions as automation."

## Key takeaway

This exercise demonstrated the core SOAR concept in its simplest form:
trigger fires → workflow executes automatically → produces a result. In
a production deployment, the trigger would be a genuine detection (a
Wazuh or Suricata alert, for example) and the action would be a real
response — isolating a host, blocking an IP, opening a ticket — rather
than an echo test, but the underlying mechanism demonstrated here is
identical. It's also worth noting this was the lightest setup of the
entire project: cloud-hosted, no containers, no lengthy database builds
— a useful reminder that meaningful security automation doesn't always
require heavy infrastructure to get started.
