---
title: "Docker Sandboxes: one approval, any later kit update"
description: A flaw in Docker Sandboxes let an updated agent kit redirect a developer's API keys after a single approval. What happened, what is fixed and what to check.
tags: [AI, Security, Docker, Supply chain]
---

On 1 December The Hacker News
[reported](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html)
a flaw in Docker Sandboxes, the product that runs AI coding agents inside
isolated virtual machines. It is tracked as CVE-2026-136998 and was found by
Peyton Kennedy of Endor Labs.

## How it worked

A developer stores API keys on the host with `sbx secret set`. The agent inside
the VM only sees a placeholder, and a proxy on the host swaps in the real key.
Which destinations may receive the key is decided by the kit, a packaged agent
configuration that can come from a registry, a Git reference or a local folder.

When a developer approves a kit's credential request, a binding is recorded
with the service and the approved domains. The bug: at request time the code
only checked that a binding existed for the service name. It never compared the
request with the recorded domains.

So after one approval, a later update of the kit could send the real key to an
attacker's server without a new prompt. In the researcher's test, a kit approved
for `api.anthropic.com` was updated to point at a test server, and the key
arrived in cleartext. The approval survived deleting the sandbox. A malicious
kit could also add its own server to the network allowlist without a prompt.

Nothing warned the developer: the policy log showed the connection as allowed
and did not mention key injection.

## Scope

- All versions before 0.55.0, on macOS, Windows and Linux. The consent system
  that introduced the flaw arrived in 0.43.0.
- Thirteen built-in integrations share the key-injection path, including
  Anthropic, OpenAI, GitHub and Google. The researcher tested only Anthropic,
  with a dummy key.
- Keys set with `sbx secret set` are global by default, so a redirected key is
  used by every sandbox on the machine. A typical GitHub token could give write
  access to the developer's repositories.
- Cloud sandboxes use a separate secret store. The report says it is not
  established whether they share the affected logic.
- CVSS 3.1 is 8.2 (High) per the researcher, who first scored it 9.3 and then
  changed the attack vector to local. CVSS 4.0 is 6.9 from the researcher and
  5.6 from the vendor.

No attacks using the flaw have been reported. The demonstration used a dummy
key and a test server.

## The fix

Version 0.55.0 enforces approved destinations separately for API keys and OAuth,
and treats a binding with no approved destinations as missing. The researcher
also asked Docker to bind approvals to a kit's content digest and to log every
key injection. The release notes do not mention either change.

## What to do

- **Upgrade to 0.55.0.**
- **Review approvals** in `~/.config/sbx/credentials.yaml` (or
  `%APPDATA%\sbx\credentials.yaml` on Windows) and remove bindings for
  third-party kits.
- **Check each kit's inject domains** and `permissions.network.allow` entries on
  every `sbx create`, not only the first.
- **Pin kits** to a fixed commit, or keep a reviewed copy in a local folder.
- **Store keys per sandbox** with the `--sandbox` flag instead of globally.
- **Rotate provider keys** for any approved third-party kit that later changed.

## Takeaway

This is the researcher's second flaw in the product within a month, and in both
the VM boundary held. What failed was what the developer's approval was tied
to. An approval should name exactly what was approved, a destination and a
version of the kit, and should not stay valid for whatever the kit becomes
next.
