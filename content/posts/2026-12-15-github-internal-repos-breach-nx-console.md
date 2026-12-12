---
title: "GitHub's breach: a chain of supply chain attacks"
description: How a poisoned VS Code extension led to the theft of about 4,300 GitHub internal repositories, what was exposed and what to check.
tags: [Security, Supply chain, GitHub, npm]
---

On 11 December The Hacker News
[reported](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html)
that GitHub has finished its review of an intrusion that began in May 2026. About
4,300 internal repositories were copied, roughly 500 more than first reported.
A group calling itself TeamPCP claimed the attack, according to OX Security's
analysis. GitHub has not named the attacker.

## How it happened

The intrusion was a chain, and each link was a supply chain compromise:

1. **11 May:** malicious versions of 42 `@tanstack/*` npm packages installed a
   credential stealer on developer machines. They were pulled the same day.
2. **18 May:** one of the stolen tokens belonged to a contributor to the Nx
   Console VS Code extension. The attacker used it to publish version 18.95.0 to
   both extension marketplaces. It was pulled within an hour.
3. **Auto-update did the rest.** The malicious build reached a GitHub
   employee's laptop and stole a GitHub CLI OAuth token. With it, and with
   compromised bot credentials, the attacker copied internal repositories and ran
   workflows in 11 of them that printed the secrets available to those workflows.

The extension flaw is CVE-2026-48027 (CVSS 9.3). It has been in CISA's Known
Exploited Vulnerabilities catalog since 27 May.

## What was exposed

- Mostly operational and administrative material: account setup, support,
  platform administration and configuration. Some records have names and
  business contact details, and some have excerpts of support conversations.
- One repository held the private key that signs GitHub Enterprise Server update
  packages. GitHub replaced the key in May and published rotation instructions
  on 26 May. It reports no misuse.
- GitHub says nothing hosted inside customer enterprises, organizations or
  repositories was affected. Affected customers were told through their security
  contacts, and the number of customers has not been disclosed.

## GitHub's response

GitHub says it contained the intrusion by 23 May, rotated and revoked
credentials, reimaged affected laptops and fixed a limited number of flaws found
in the exposed code. Since 10 June it has enforced pinning of third-party GitHub
Actions to full commit SHAs, across about 1,950 internal repositories.

Still in progress: an allowlist for VS Code extensions, automatic revocation of
tokens that behave unusually, workflow logs that cannot be erased, and limits on
Slack integrations.

## What to do

- **Nx Console users:** if you ever installed 18.95.0, update to 18.100.0 and
  rotate every credential that machine could reach.
- **GitHub Enterprise Server admins:** if the signing-key swap is not done yet,
  do it now with GitHub's instructions.
- **Pin Actions to commit SHAs** in your own workflows.
- **Turn off silent auto-update** for editor extensions on machines that hold
  production credentials, or restrict them to an allowlist.
- **Prefer short-lived tokens** over long-lived CLI or OAuth tokens, so a
  stolen one expires on its own.

## Takeaway

No single step here was exotic. A stolen npm token became a stolen extension
publish right, which became a stolen employee token. Developer tools run with
the developer's access, so their update channels deserve the same care as
production dependencies.
