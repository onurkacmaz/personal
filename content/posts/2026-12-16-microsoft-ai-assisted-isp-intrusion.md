---
title: "AI-assisted intrusion: three servers in 13 minutes"
description: What Microsoft's report on an AI-assisted attack on an internet service provider shows, and what defenders can take from it.
tags: [AI, Security, Incident response]
---

On 2 December The Hacker News
[covered](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html)
a report from Microsoft Threat Intelligence, dated 1 December, about an intrusion
at an internet service provider (ISP) that Microsoft does not name. The attacker
used CyberStrikeAI, an AI-native security testing platform. The techniques were
mostly familiar. The speed and the persistence were not.

## What happened

- The attacker went after a custom PHP application on a Linux server, first to
  scout it and to recover database access material.
- About seven minutes after the first recovered command, the attacker was
  querying subscriber records: phone numbers, account identifiers, names,
  addresses, connection locations and network identifiers.
- PHP web shells were then placed on three peer servers within 13 minutes. Native
  executables were deployed too.
- When direct outbound connections failed, the attacker found a peer with
  different reachability and built an internal relay through it.

Data collection, expansion to peers and relay setup ran at the same time, not
one after another.

## What made it different

Microsoft describes an attacker that adapted quickly after each failure:

- It changed accounts, service names and routes after failed database logins.
- It reused discovery results across tasks and repaired a parser that broke on
  case, spacing and multiple addresses.
- It checked runtime limits and available libraries, then revised a database
  probe's timeout and output limits.
- It tested a custom network-management client against a simulated local reply.
- It read the first server's application configuration, found an upload handler
  on connected web endpoints and reused that path on several servers.

The activity centred on the application's own database helper and code path,
which it used to reach a database on another host. It did not run broad host
discovery.

## What Microsoft does and does not say

- **Not fully autonomous.** Microsoft found AI helped with specific parts of the
  operation but no evidence that it ran the whole thing. The report also does not
  show how work was split between the operator and the AI.
- **A larger footprint.** The fast adaptation plus duplicated effort left more
  behavioral traces than a quieter operator would.
- **Infrastructure.** The compromised hosts talked to `2.26.80[.]51` and
  `internet-money[.]xyz`, which served a CyberStrikeAI console. Over the past
  month the actor swapped that console for a modified ARTEX build, rebranded
  "Hounded". ThreatBook acquired the open-source CyberStrikeAI in late September
  and says it is discontinuing the tool after its abuse.
- **Not a one-off.** Microsoft saw seven other high-tempo intrusions that may
  involve AI-enabled offensive tooling. Targets included a government entity, a
  retailer, a telecom provider, a payment provider, a national rail operator, a
  business school, a university and a shared hosting provider. Microsoft says
  this shows a broad pattern, not one campaign or one actor.

## What to do

The article lists no specific Microsoft recommendations, so these are my
inferences from the report, not Microsoft's advice:

- **Block or hunt the indicators** above in DNS and proxy logs.
- **Treat web application servers as a way into the database tier.** Keep
  database credentials out of readable config files, and limit which hosts can
  reach the database.
- **Watch for upload handlers and new web shells** on every server in a group,
  not only on the first one that was hit.
- **Alert on tempo.** Many failed logins followed by changed accounts and routes
  within minutes is a signal in itself.
- **Segment peer servers** so one compromised host cannot reach or relay through
  its neighbours freely.

CISA says defense in depth matters more as attackers extend their reach. The FBI
has announced a 90-day campaign, "Countershift", with six focus areas, among them
securing machine identities and defending at machine speed.

## Takeaway

Nothing in this chain needed a new vulnerability class. What AI changed was the
cost of trying again: each failure was followed within moments by a changed
credential, tool or route. Defenses that rely on the attacker being slow, or
giving up after a failed login, count for less now.
