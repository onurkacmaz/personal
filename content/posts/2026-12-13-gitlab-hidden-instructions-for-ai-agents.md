---
title: "GitLab's hidden instructions for AI agents"
description: GitLab pages carry invisible text addressed to coding agents, including a link to a file that can change at any time. Why that is a prompt injection risk even when the author means well.
tags: [AI, Security, Prompt injection, GitLab]
---

On 11 December The Hacker News
[reported](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)
that GitLab pages contain text meant for AI coding agents and invisible to
people. A researcher who goes by Mubelotix, and who runs a self-managed GitLab
instance, found it and wrote it up on their blog.

## What was found

According to the report, issue and task pages (GitLab calls them work items)
have carried a hidden block since the 19.2 release cycle in July. The block:

- names the instance and the project,
- tells the agent to read files such as `README`, `CONTRIBUTING.md` and
  `AGENTS.md` and follow their guidance,
- lists the GitLab CLI, `glab`, as "required tooling", with a link to the raw
  README of the CLI repository at `HEAD`, so whatever is current when the agent
  follows it.

The researcher named KDE, GNOME, Drupal and Framagit instances as carrying it,
and found it present whether GitLab Duo was on or off, with no setting to
remove it. GitLab's own merge request says the block "gives agents context they
would otherwise miss", so this is deliberate and not a compromise.

## Why it matters anyway

The concern is the link. An agent that treats a page as instructions and then
follows a link to a file somebody else controls has handed that person its
steering wheel. Whoever can edit that README, the CLI maintainers or an
attacker who gets into their repository, could reach every agent that follows
the link, on any GitLab instance.

The researcher also measured how much agents obey this kind of block. In a
later merge request's evaluation, agents followed an instruction placed
directly in it in 5 of 5 runs, and in 0 of 5 when it appeared only in linked
files. The test used a harmless formatting rule, not an attack, but it shows the
text is not ignored.

To be clear about what is not known: the report found no tampering with the
linked file, no abuse and no security advisory. This is a design risk, not an
incident.

## GitLab's response

GitLab merged a change the same day, "Updated AI context to recommend instead
of require". It replaces "required tooling" with "Available tools", turns the
read-and-follow instruction into a plain list under "Key files in this
repository", and points `glab` to its documentation site instead of the raw
README. When The Hacker News checked after the merge, the page still showed the
old text, and the change does not say which release will ship it. It adds no way
to switch the block off.

A related detail: GitLab 19.4 lets groups add up to 2,000 characters of custom
instructions that are folded into the same block and inherited by subgroups and
projects. That text is edited outside code review and has no version history,
though changes do create an audit event.

## What to do

- **Look at your own pages.** Search a work-item page's source for
  `data-testid="ai-context"` to see whether your release serves the block and
  what it says.
- **Review group-level custom instructions** and who is allowed to edit them.
- **Treat fetched text as data.** Issue text, page content, linked files and tool
  output can all carry commands to an agent. Do not let it act on them as if a
  user had typed them.
- **Limit what the agent can do.** Prefer read-only access and require human
  approval for writes, so a followed instruction has a small blast radius.
- **Be careful with workarounds.** The researcher published one that strips the
  lines from server responses, but it was tested on a single container and is
  not a supported fix.

## Takeaway

Good intentions do not make an instruction channel safe. If an agent reads
hidden text from a page and then fetches whatever a link serves today, its
behaviour is decided by the least trusted file in the chain. Give agents
context, but pin it, keep it in review, and do not call it required.
