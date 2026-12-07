---
type: timeline_event
id: 2026-11-17--nsa-classified-network-outage-dni-clayton-links-it-to-php2shell-patching
date: '2026-11-17'
title: NSA's Classified Internal Network Goes Offline; DNI Clayton Links the Outage to Patching After the PHP Flaws, While NSA Calls It Routine Maintenance
importance: 6
status: reported
event_date_claim: c0
source_published_date: '2026-11-18'
verification: source-verified
captured_by: capture-watch
cluster: ai-industry-policy
claims:
- id: c0
  type: date
  value: Tuesday
  span: The NSA's internal network, which is used to store and share classified information, went offline Tuesday, prompting the agency to stagger arrival times for some personnel at its headquarters at Fort Meade, Maryland.
  url: https://www.cbsnews.com/colorado/news/national-security-agency-network-outage-software-vulnerability/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-19'
- id: c1
  type: quote
  value: used to store and share classified information
  span: The NSA's internal network, which is used to store and share classified information, went offline Tuesday, prompting the agency to stagger arrival times for some personnel at its headquarters at Fort Meade, Maryland.
  url: https://www.cbsnews.com/colorado/news/national-security-agency-network-outage-software-vulnerability/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-19'
- id: c2
  type: attribution
  value: directly linked the NSA's classified network outage to urgent software updates
  span: Speaking on Fox Business Tuesday, Director of National Intelligence Jay Clayton directly linked the NSA's classified network outage to urgent software updates following the discovery of critical vulnerabilities in PHP.
  url: https://www.cbsnews.com/colorado/news/national-security-agency-network-outage-software-vulnerability/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-19'
- id: c3
  type: quote
  value: caused some of these systems to not come back up when you patch them as expected
  span: And the patching that has gone on following that has caused some of these systems to not come back up when you patch them as expected.
  url: https://www.cbsnews.com/colorado/news/national-security-agency-network-outage-software-vulnerability/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-19'
- id: c4
  type: quote
  value: That is what has happened at the NSA today.
  span: That is what has happened at the NSA today.
  url: https://www.cbsnews.com/colorado/news/national-security-agency-network-outage-software-vulnerability/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-19'
- id: c5
  type: quote
  value: temporary degradation during scheduled routine maintenance
  span: The NSA said Tuesday the agency had experienced a "temporary degradation during scheduled routine maintenance," adding that its mission/critical capabilities were still fully operational.
  url: https://www.cbsnews.com/colorado/news/national-security-agency-network-outage-software-vulnerability/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-19'
- id: c6
  type: attribution
  value: multiple sources told CBS News
  span: The National Security Agency's network outage Tuesday has been linked to an urgent patching of vulnerabilities in PHP, the programming language that powers the majority of all websites, multiple sources told CBS News.
  url: https://www.cbsnews.com/colorado/news/national-security-agency-network-outage-software-vulnerability/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-19'
- id: c7
  type: quote
  value: Code Gray
  span: There is no word yet on how long the agency will continue the staggered arrival schedule, known as "Code Gray."
  url: https://www.cbsnews.com/colorado/news/national-security-agency-network-outage-software-vulnerability/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-19'
- type: quote
  value: November 20, 2026, NSA Washington is operating under normal conditions with exceptions
  span: November 20, 2026, NSA Washington is operating under normal conditions with exceptions
  url: https://www.cnn.com/2026/11/20/politics/nsa-highly-classified-network-outage-resolved
  read: fetched
  source_kind: secondary
  id: u1
  outcome: verified
  checked: '2026-12-06'
- type: posture
  value: resolved
  span: has now been resolved, according to a source familiar with the matter and a voicemail inbox recording for employees at the main headquarters in Maryland
  url: https://www.cnn.com/2026/11/20/politics/nsa-highly-classified-network-outage-resolved
  read: fetched
  source_kind: secondary
  id: u2
  outcome: verified
  checked: '2026-12-06'
- type: posture
  value: took longer than anticipated
  span: patches necessary to resolve the outage took longer than anticipated, a senior administration official acknowledged
  url: https://www.cnn.com/2026/11/20/politics/nsa-highly-classified-network-outage-resolved
  read: fetched
  source_kind: secondary
  id: u3
  outcome: verified
  checked: '2026-12-06'
- type: figure
  value: almost four days
  span: the length of the outage — almost four days — was unusually long and disruptive, current and former officials said
  url: https://www.cnn.com/2026/11/20/politics/nsa-highly-classified-network-outage-resolved
  read: fetched
  source_kind: secondary
  id: u4
  outcome: verified
  checked: '2026-12-06'
- type: posture
  value: not a cyberattack
  span: Multiple current US officials briefed on this week’s outage said it was not a cyberattack
  url: https://www.cnn.com/2026/11/20/politics/nsa-highly-classified-network-outage-resolved
  read: fetched
  source_kind: secondary
  id: u5
  outcome: verified
  checked: '2026-12-06'
tags:
- cybersecurity
- php2shell
- nsa
- outages
- infrastructure
actors:
- National Security Agency
- Jay Clayton
sources:
- title: National Security Agency network outage linked to software vulnerability
  publisher: CBS News
  date: '2026-11-18'
  url: https://www.cbsnews.com/colorado/news/national-security-agency-network-outage-software-vulnerability/
  tier: 2
- title: Outage at NSA's highly classified communications network has been resolved, sources say
  url: https://www.cnn.com/2026/11/20/politics/nsa-highly-classified-network-outage-resolved
  publisher: CNN
  date: '2026-11-20'
  tier: 1
lane: Infrastructure Fragility
updates:
- date: '2026-11-20'
  date_kind: restoration date per a source and an employee voicemail (not an NSA statement)
  heading: 'CNN: NSANet restored Nov. 20, per one source and an employee voicemail; officials say patches took longer than anticipated'
  claims:
  - u1
  - u2
  - u3
  - u4
  - u5
  event_date_claim: u1
  verification: source-verified
  captured_by: capture-watch
  cluster: ai-industry-policy
---

On Tuesday, the NSA's internal network, which CBS News describes as "used to store and share classified information," went offline, and the agency staggered arrival times at Fort Meade, a schedule known as "Code Gray." The NSA said it had experienced a "temporary degradation during scheduled routine maintenance."

Director of National Intelligence Jay Clayton, speaking on Fox Business the same day, directly linked the NSA's classified network outage to urgent software updates. He said the patching that followed "caused some of these systems to not come back up when you patch them as expected." "That is what has happened at the NSA today." Multiple sources told CBS News the same. The PHP flaws and the patch order are at [[2026-10-21--cisa-alert-urges-immediate-patching-of-php2shell-php-flaws]] and [[2026-10-26--cisa-adds-php2shell-cves-to-kev-binding-federal-civilian-agencies-only-due-oct-29]].

## Update (2026-11-20, restoration date per a source and an employee voicemail (not an NSA statement)): CNN: NSANet restored Nov. 20, per one source and an employee voicemail; officials say patches took longer than anticipated

CNN reported that the outage had been resolved, according to a source familiar with the matter and a voicemail recording for employees at the Maryland headquarters: "November 20, 2026, NSA Washington is operating under normal conditions with exceptions." This is not an NSA statement. A senior administration official acknowledged that patches necessary to resolve the outage took longer than anticipated. CNN reported that the outage lasted almost four days, which current and former officials called unusually long and disruptive, and that multiple current US officials said it was not a cyberattack.
