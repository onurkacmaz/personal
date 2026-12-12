---
title: "Citrix patches six critical NetScaler flaws, citing AI-assisted code analysis"
description: What the six critical NetScaler ADC, Gateway and Console fixes cover, who needs to act, and what Citrix says about AI in its code review.
tags: [AI, Security, Patching]
---

On 11 December The Hacker News
[reported](https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html)
that Citrix fixed six critical flaws in NetScaler. Four are in NetScaler ADC,
Gateway and SVM (advisory CTX697390). Two are in NetScaler Console (advisory
CTX697402). Citrix says it is not aware of any exploitation.

## The flaws

| CVE | CVSS | Type | Condition |
|---|---|---|---|
| CVE-2026-141110 | 9.4 | Authentication bypass, unauthenticated access to restricted resources | Access to the NetScaler SVM Management IP |
| CVE-2026-141111 | 9.3 | Memory overflows, DoS and potential RCE | Configured as a Gateway or AAA virtual server |
| CVE-2026-141112 | 9.3 | Memory overflows, DoS and potential RCE | Load Balancing or Content Switching vserver, ADNS-type services, or large-scale NAT with SIP or RTSP ALG |
| CVE-2026-141113 | 9.3 | Memory-safety flaws in feature datapaths, information disclosure, DoS and potential RCE | The affected feature must be enabled (for example LSN/CGNAT, NAT64, tunnels, DHCP client, LLDP, SASP, HA, cluster netprofile) |
| CVE-2026-141122 | 9.4 | Memory overflows in Console and Console Agent | Access to the Console IP |
| CVE-2026-141123 | 9.4 | Injection flaws in Console and Console Agent, low-privileged user to root | Access to the Console IP |

Every RCE mention in the article is "potential". It does not claim confirmed
remote code execution. Several flaws also depend on a specific configuration, so
exposure differs from one deployment to the next.

## Fixed versions

- **ADC and Gateway 14.1:** 14.1-73.64 and later.
- **ADC and Gateway 13.1:** 13.1-64.43 and later.
- **ADC 14.1-FIPS:** 14.1-73.64 FIPS and later.
- **ADC 13.1-FIPS and 13.1-NDcPP:** 13.1-37.296 and later.
- **SVM:** 14.1-73.64 and later, or 13.1-64.43 and later.
- **NetScaler Console:** 14.1-74.36 and later.

Only customer-managed deployments are affected. Citrix says the releases include
hardening beyond the listed CVEs and strongly recommends upgrading.

## The AI angle

Citrix says its parent company, Cloud Software Group, added "advanced,
AI-assisted code analysis to proactively identify and remediate potential
vulnerabilities" to its secure development lifecycle. The article does not say
who found these flaws or how much the AI tooling contributed, so it would be a
stretch to credit the tooling with these specific findings.

## What to do

These are my suggestions, not Citrix's:

- **Inventory** every customer-managed NetScaler ADC, Gateway, SVM and Console
  instance, including FIPS and NDcPP builds.
- **Upgrade** to the fixed builds above, starting with anything reachable from
  the internet.
- **Check management exposure.** Two of the flaws need only network access to the
  SVM Management IP or the Console IP. Those addresses should not be reachable
  from untrusted networks.
- **Review enabled features** such as Gateway, AAA, LB/CS, CGNAT and tunnels, to
  see which CVEs apply while you schedule the upgrade.

## Takeaway

NetScaler appliances have been a frequent attack target, and this batch is
mostly memory-safety bugs in components that sit at the network edge. No
exploitation is known today, but publicly listed critical fixes give attackers a
reason to start diffing patches. The practical response is to patch quickly and
keep management interfaces off untrusted networks.
