# Wazuh → Shuffle: Wiring a Real EDR Detection to an Automated Response

## Objective

Turn two standalone demonstrations — Wazuh detecting a real endpoint
event, and a Shuffle workflow that runs when triggered — into a single
connected pipeline: a genuine security detection automatically
triggering a SOAR response, with no manual step in between. This is the
second of two live integrations built for this project, the first being
Suricata's alerts feeding into Splunk for correlation.

## Environment housekeeping first

Two environment issues needed resolving before the integration work could
even begin — worth documenting separately from the integration itself,
since they were infrastructure problems, not integration bugs:

- A separate vulnerability scanner's containers had restarted on their
  own and claimed a network port the Wazuh dashboard needed, requiring
  that stack to be stopped again first
- The Wazuh dashboard container had been killed (exit code 137 —
  consistent with the Linux kernel's out-of-memory killer stepping in
  after multiple heavy container stacks had been running across two
  days); a deeper Docker networking fault also required fully tearing
  down and rebuilding the stack's internal network to resolve cleanly,
  without losing any persisted data

## Building the integration

Wazuh supports custom integrations: a script placed in a specific
directory that the manager automatically calls whenever an alert matches
configured criteria (in this case, severity level 5 or higher — the same
threshold as the failed-login rule from the standalone Wazuh lab).

The first version of the script used the `requests` library and failed
immediately — the manager's container is a minimal image with no package
manager at all, so installing a missing dependency wasn't a realistic
option. It was rewritten to use Python's built-in `urllib.request`
instead, which requires nothing beyond a standard Python install.

## The real problem: documentation didn't match reality

Wazuh's documented convention specifies the script receives the alert
file path, an optional API key, and the destination webhook URL at fixed
argument positions. Following that convention exactly still failed, with
the webhook URL evidently landing in the wrong position.

Rather than keep guessing at argument order, Wazuh's own integrator
debug logging was enabled to observe the actual invocation directly. This
confirmed the real argument layout in this environment didn't match the
documented convention — a discrepancy other users have independently
reported for the same integration type.

**The fix wasn't finding the "correct" documented position — it was
removing the dependency on position entirely.** The script was rewritten
to scan all provided arguments and select whichever one starts with
`http`:

```python
webhook_url = None
for arg in sys.argv[1:]:
    if arg.startswith('http'):
        webhook_url = arg
        break
```

This makes the integration resilient to whatever argument order the
platform actually uses, rather than depending on documentation that
didn't hold up in practice.

## Confirmed working — automatic, end to end

Triggering the same failed-login test used in the standalone Wazuh lab
produced **two separate Shuffle executions automatically**, with no
manual trigger involved:

1. `rule_description: "Logon Failure - Unknown user or bad password"`,
   severity level 5
2. `rule_description: "User account changed"`, severity level 8 — a
   second, different Windows event that also crossed the alert threshold
   and was forwarded independently

The second, unplanned alert was itself a useful confirmation: it showed
the integration responds generically to any qualifying alert, rather than
being narrowly tied to the one specific rule it was built and tested
against.

## Why this matters

A detection that requires a human to notice it and manually decide to
respond is fundamentally slower than one that triggers its own response.
This integration demonstrates the actual mechanism behind that
speed-up: a real endpoint event flows from the Windows Security log,
through the Wazuh agent, through the manager's rule engine, through a
custom integration script, into an external automation platform —
entirely without a person in the loop. In a production environment, the
Shuffle side of this pipeline would extend into a genuine response (an
IP block, a ticket, a Slack alert to an analyst) rather than the simple
echo action used here, but the trigger mechanism demonstrated is
identical.

## Key takeaway

The debugging path here is worth calling out on its own: rather than
repeatedly guessing at which documented argument position was correct,
switching to the platform's own debug logging revealed the actual
behavior directly — and the resulting fix (parsing defensively instead of
trusting a fixed position) is a more robust solution than simply finding
the "right" index would have been. Combined with the Suricata → Splunk
correlation rule from earlier in this project, both planned live
connections in this lab's architecture are now genuinely working
pipelines, not just descriptions of how they would work.
