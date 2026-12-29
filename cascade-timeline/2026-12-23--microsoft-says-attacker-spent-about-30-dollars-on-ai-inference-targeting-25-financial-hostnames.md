---
type: timeline_event
id: 2026-12-23--microsoft-says-attacker-spent-about-30-dollars-on-ai-inference-targeting-25-financial-hostnames
date: '2026-12-23'
title: Microsoft Estimates an Attacker Spent $30 on AI Inference to Target 25 Financial-Institution Hostnames
importance: 6
status: confirmed
verification: source-verified
event_date_claim: c1
captured_by: capture-watch
cluster: ai-cyber-capability
date_is_publication_date: true
claims:
- id: c1
  type: date
  value: '2026-12-23'
  span: 'Published: 2026-12-23 (article:published_time)'
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c2
  type: figure
  value: $30
  span: Despite this volume, we estimate the cost of inference was just $30 over five days, targeting 25 distinct hostnames belonging to financial institutions across the globe.
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  read: fetched
  source_kind: primary
  qualifier: cost of inference
  outcome: verified
  checked: '2026-12-29'
- id: c3
  type: figure
  value: '25'
  span: Despite this volume, we estimate the cost of inference was just $30 over five days, targeting 25 distinct hostnames belonging to financial institutions across the globe.
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  read: fetched
  source_kind: primary
  qualifier: distinct hostnames
  outcome: verified
  checked: '2026-12-29'
- id: c4
  type: figure
  value: 17,000
  span: a single installation made more than 17,000 model calls to generate 360+ replies in just under five days, for an estimated inference cost of about $30.
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  read: fetched
  source_kind: primary
  qualifier: model calls
  outcome: verified
  checked: '2026-12-29'
- id: c5
  type: figure
  value: 1.6 billion
  span: Nearly 1.6 billion tokens were consumed over the period
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  read: fetched
  source_kind: primary
  qualifier: tokens
  outcome: verified
  checked: '2026-12-29'
- id: c6
  type: attribution
  value: hundreds of open attacker-controlled servers
  span: We have identified hundreds of open attacker-controlled servers hosting AOFs.
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c7
  type: figure
  value: 19.25 million
  span: described an export of approximately 19.25 million records from six tables in a production database, reportedly exfiltrated in just nine minutes.
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  read: fetched
  source_kind: primary
  qualifier: records
  outcome: verified
  checked: '2026-12-29'
- id: c8
  type: attribution
  value: passports, bank statements
  span: The records include passports, bank statements and documents collected as part of know-your-customer (KYC) verification processes.
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c9
  type: attribution
  value: referred the situation to the appropriate law enforcement
  span: Microsoft Digital Crimes Unit referred the situation to the appropriate law enforcement to take action.
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c10
  type: attribution
  value: doesn’t say whether the hacker got into any of the addresses
  span: Microsoft doesn’t name them, and it doesn’t say whether the hacker got into any of the addresses.
  url: https://tech-ish.com/2026/12/26/microsoft-hacker-ai-attack-30-dollars/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c11
  type: figure
  value: five days
  span: Despite this volume, we estimate the cost of inference was just $30 over five days
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
tags:
- cybersecurity
- ai-enabled-attacks
- cyberstrikeai
- artex
- financial-sector
actors:
- Microsoft
sources:
- title: 'Behind the prompts: What agentic attackers’ own conversations reveal'
  url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal
  publisher: Microsoft Security Blog
  date: '2026-12-23'
  tier: 1
- title: A hacker’s AI attack on financial institutions cost about USD 30, Microsoft estimates
  url: https://tech-ish.com/2026/12/26/microsoft-hacker-ai-attack-30-dollars/
  publisher: Tech-ish
  date: '2026-12-26'
  tier: 3
related_events:
- 2026-11-13--fbi-flash-warns-artex-open-source-ai-agent-framework-weaponized-to-automate-intrusions
---

Microsoft published research estimating that one attacker using the CyberStrikeAI agent framework spent just $30 on model inference over five days while targeting 25 distinct hostnames belonging to financial institutions. The installation made more than 17,000 model calls and consumed nearly 1.6 billion tokens. The figure covers inference only. Microsoft does not name the institutions, and Tech-ish noted that it does not say whether the attacker got into any of them.

The company said it had identified hundreds of open attacker-controlled servers hosting such frameworks. In a separate case, on a server running ARTEX, it found records including passports, bank statements and identity-verification documents. A task summary recovered there described an export of approximately 19.25 million records. Microsoft said it referred that case to law enforcement.
