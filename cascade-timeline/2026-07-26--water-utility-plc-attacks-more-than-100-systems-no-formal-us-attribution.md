---
type: timeline_event
id: 2026-07-26--water-utility-plc-attacks-more-than-100-systems-no-formal-us-attribution
date: '2026-07-26'
title: Hackers hit internet-exposed controllers at more than 100 US water entities; no formal US government attribution
importance: 8
status: confirmed
cluster: ai-cyber-capability
event_date_claim: c1
tags:
- cybersecurity
- water-systems
- critical-infrastructure
- iran
- cisa
actors:
- Cybersecurity and Infrastructure Security Agency
- Federal Bureau of Investigation
- Environmental Protection Agency
- Dragos
- Clayton County Water Authority
- Donald Trump
- Tim Walz
capture_lanes:
- Surveillance
verification: source-verified
claims:
- id: c1
  type: date
  value: July 26-27, 2026
  span: 'July 26-27, 2026: Water and wastewater utilities across the U.S. report compromised internet-exposed'
  url: https://www.dragos.com/blog/turntag-ics-malware-struvite
  read: fetched
  source_kind: primary
  event_date: true
  outcome: verified
  checked: '2026-12-22'
- id: c2
  type: figure
  value: over a hundred
  span: Days earlier, a first wave had locked operators out of nearly 2,000 MicroLogix controllers at over a hundred water utilities across the United States, with victims reporting switching to manual operation, issuing boil water advisories, and plant shutdowns.
  url: https://www.dragos.com/blog/turntag-ics-malware-struvite
  read: fetched
  source_kind: primary
  qualifier: water utilities
  outcome: verified
  checked: '2026-12-22'
- id: c3
  type: figure
  value: over 300
  span: In one wave, STRUVITE ran TURNTAG against over 300 CompactLogix PLCs, interfering with controller configuration values and altering critical states.
  url: https://www.dragos.com/blog/turntag-ics-malware-struvite
  read: fetched
  source_kind: primary
  qualifier: controllers
  outcome: verified
  checked: '2026-12-22'
- id: c4
  type: figure
  value: at least 12
  span: Public reporting identified affected systems in at least 12 states, and CISA and the FBI issued alerts.
  url: https://www.dragos.com/blog/turntag-ics-malware-struvite
  read: fetched
  source_kind: primary
  qualifier: states
  outcome: verified
  checked: '2026-12-22'
- id: c5
  type: figure
  value: at least seven
  span: Since 27 July 2026, Water and Wastewater Sector (WWS) utility companies in at least seven states have reported incidents to the FBI, and some of that activity degraded water operations.
  url: https://www.fbi.gov/investigate/cyber/alerts/2026/malicious-cyber-actors-targeting-water-and-wastewater-sector-internet--facing-programmable-logic-controllers-causing-operational-disruptions
  read: fetched
  source_kind: primary
  qualifier: states
  outcome: verified
  checked: '2026-12-22'
- id: c6
  type: quote
  value: loss of pressure and flooding
  span: Operational effects reported to the FBI have included loss of pressure and flooding.
  url: https://www.fbi.gov/investigate/cyber/alerts/2026/malicious-cyber-actors-targeting-water-and-wastewater-sector-internet--facing-programmable-logic-controllers-causing-operational-disruptions
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-22'
- id: c7
  type: quote
  value: boil water notices and sustained manual operations
  span: This activity has resulted in boil water notices and sustained manual operations.
  url: https://www.cisa.gov/news-events/alerts/2026/07/30/cisa-urges-water-and-wastewater-systems-sector-protect-ot-against-activity-targeting-plcs
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-22'
- id: c8
  type: figure
  value: more than 100
  span: In July 2026, CISA observed malicious cyber activity targeting internet-exposed systems at more than 100 Water and Wastewater Systems (WWS) Sector entities, commonly via programmable logic controllers (PLCs) connected directly to a cellular modem.
  url: https://www.cisa.gov/resources-tools/resources/exposure-reduction
  read: fetched
  source_kind: primary
  qualifier: entities
  outcome: verified
  checked: '2026-12-22'
- id: c9
  type: date
  value: July 22, 2026
  span: The authoring agencies updated this advisory on July 22, 2026, to add new guidance on detecting malicious changes
  url: https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-097a
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-22'
- id: c10
  type: attribution
  value: Iranian-affiliated APT actors
  span: The authoring agencies assess a group of Iranian-affiliated APT actors is conducting this activity to cause disruptive effects within the United States.
  url: https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-097a
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-22'
- id: c11
  type: posture
  value: has not accused any specific group or nation
  span: The federal government has not accused any specific group or nation of launching the attacks on the water sector, though at this point, most experts agree that Iran is the most likely culprit.
  url: https://www.npr.org/2026/12/09/nx-s1-6069939/cyberattack-water-facilities-research
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-22'
- id: c12
  type: attribution
  value: has attributed to Iranian state-sponsored hackers
  span: malware used in the string of cyberattacks in July that hit more than a hundred water utilities in at least nine US states, which the US government has attributed to Iranian state-sponsored hackers.
  url: https://www.wired.com/story/the-malware-iran-used-to-hack-us-water-utilities-was-disruptive-simple-and-likely-ai-coded/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-22'
- id: c13
  type: attribution
  value: are confident
  span: U.S. intelligence agencies are confident that Iran’s Islamic Revolutionary Guard Corps is behind the campaign, but have not made a formal attribution, in part because there is still some debate about which group within the IRGC carried out the attacks, according to two people familiar with the matter.
  url: https://www.spokesman.com/stories/2026/aug/10/water-systems-are-ripe-for-cyberattacks-experts-wa/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-22'
- id: c14
  type: quote
  value: there may be a reluctance to make an attribution
  span: One of the people added that there may be a reluctance to make an attribution that contradicts the president’s public remarks.
  url: https://www.spokesman.com/stories/2026/aug/10/water-systems-are-ripe-for-cyberattacks-experts-wa/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-22'
- id: c15
  type: quote
  value: I don't think there was an Iranian cyberattack
  span: I don't think there was an Iranian cyberattack. I think that Minnesota ought to get its act together.
  url: https://time.com/article/2026/08/02/what-to-know-about-the-u-s-water-systems-cyberattacks/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-22'
- id: c16
  type: attribution
  value: has not corroborated any connection
  span: Public discussion associated some of this activity with CyberAv3ngers, a hacktivist persona that overlaps with the Dragos-tracked group BAUXITE. Dragos has not corroborated any connection and tracks STRUVITE as a separate group.
  url: https://www.dragos.com/blog/turntag-ics-malware-struvite
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-22'
- id: c17
  type: attribution
  value: highly likely
  span: And this morning, for the very first time, I can reveal that in July 2026, Iranian state actors highly likely carried out an offensive cyber attack against industrial devices around the world. And, as a result, a UK company was disrupted.
  url: https://www.gov.uk/government/speeches/security-minister-launches-national-cyber-action-plan
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-22'
- id: c18
  type: posture
  value: reduced water pressure in parts of the county
  span: The utility company says it is investigating the incident, which caused reduced water pressure in parts of the county. At the time, the CCWA issued a precautionary boil water advisory as a safety measure. Service was restored within hours after officials determined the water was safe to use.
  url: https://www.cbsnews.com/atlanta/news/fbi-warns-of-cyber-threats-to-water-utilities-as-clayton-county-investigates-possible-attack/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-22'
- id: c19
  type: posture
  value: Michigan, Minnesota, Georgia, New Jersey and South Dakota
  span: Those states include Michigan, Minnesota, Georgia, New Jersey and South Dakota.
  url: https://www.cbsnews.com/news/more-states-water-systems-cyberattacks-iran-backed-hackers/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-22'
- id: c20
  type: quote
  value: took an axe to CISA and left the U.S. exposed to cyber attacks
  span: '"DOGE took an axe to CISA and left the U.S. exposed to cyber attacks. Thankfully, our experts in Minnesota were able to identify the vulnerability quickly and work with local communities to stop it," Walz wrote.'
  url: https://abcnews.com/Politics/trump-blames-minnesota-governor-iran-cyberattacks-states-water/story?id=135266259
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-22'
- id: c21
  type: quote
  value: lost nearly one-third of its workforce
  span: has lost nearly one-third of its workforce, raising serious concerns about the agency’s ability to fulfill its mission
  url: https://democrats-homeland.house.gov/news/correspondence/as-americas-infrastructure-faces-cyber-threats-walkinshaw-thompson-ramirez-push-for-independent-review-of-cisa-workforce-cuts
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-22'
- id: c22
  type: posture
  value: A second wave ran TURNTAG
  span: A second wave ran TURNTAG against about 300 CompactLogix controllers. About 97 percent of targeted controllers show altered values.
  url: https://www.dragos.com/blog/turntag-ics-malware-struvite
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-22'
sources:
- title: 'TURNTAG ICS Malware: What Dragos Recommends Asset Owners Look For and Do'
  url: https://www.dragos.com/blog/turntag-ics-malware-struvite
  publisher: Dragos
  date: '2026-12-09'
  tier: 2
- title: 'PSA I-073026-PSA: Malicious Cyber Actors Targeting Water and Wastewater Sector PLCs'
  url: https://www.fbi.gov/investigate/cyber/alerts/2026/malicious-cyber-actors-targeting-water-and-wastewater-sector-internet--facing-programmable-logic-controllers-causing-operational-disruptions
  publisher: FBI and EPA
  date: '2026-07-30'
  tier: 1
- title: CISA Urges Water and Wastewater Systems Sector to Protect OT Against Activity Targeting PLCs
  url: https://www.cisa.gov/news-events/alerts/2026/07/30/cisa-urges-water-and-wastewater-systems-sector-protect-ot-against-activity-targeting-plcs
  publisher: CISA
  date: '2026-07-30'
  tier: 1
- title: 'AA26-097A: Iranian-Affiliated Cyber Actors Exploit PLCs Across US Critical Infrastructure (last revised July 22)'
  url: https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-097a
  publisher: CISA and partner agencies
  date: '2026-07-22'
  tier: 1
- title: Internet Exposure Reduction Guidance
  url: https://www.cisa.gov/resources-tools/resources/exposure-reduction
  publisher: CISA
  date: '2026-08-21'
  tier: 1
- title: Hacks on water facilities more widespread than previously thought, new research finds
  url: https://www.npr.org/2026/12/09/nx-s1-6069939/cyberattack-water-facilities-research
  publisher: NPR
  date: '2026-12-09'
  tier: 2
- title: The Malware Iran Used to Hack US Water Utilities Was Disruptive, Simple, and Likely AI-Coded
  url: https://www.wired.com/story/the-malware-iran-used-to-hack-us-water-utilities-was-disruptive-simple-and-likely-ai-coded/
  publisher: WIRED
  date: '2026-12-09'
  tier: 2
- title: Water systems are ripe for cyberattacks, experts warn (Washington Post syndication)
  url: https://www.spokesman.com/stories/2026/aug/10/water-systems-are-ripe-for-cyberattacks-experts-wa/
  publisher: The Spokesman-Review
  date: '2026-08-10'
  tier: 2
- title: Security Minister launches National Cyber Action Plan
  url: https://www.gov.uk/government/speeches/security-minister-launches-national-cyber-action-plan
  publisher: GOV.UK
  date: '2026-12-09'
  tier: 1
- title: What to Know About the U.S. Water Systems Cyberattacks
  url: https://time.com/article/2026/08/02/what-to-know-about-the-u-s-water-systems-cyberattacks/
  publisher: TIME
  date: '2026-08-02'
  tier: 2
- title: Trump blames Minnesota governor, not Iran, for cyberattacks
  url: https://abcnews.com/Politics/trump-blames-minnesota-governor-iran-cyberattacks-states-water/story?id=135266259
  publisher: ABC News
  date: '2026-08-01'
  tier: 2
- title: FBI warns of cyber threats to water utilities as Clayton County investigates
  url: https://www.cbsnews.com/atlanta/news/fbi-warns-of-cyber-threats-to-water-utilities-as-clayton-county-investigates-possible-attack/
  publisher: CBS News Atlanta
  date: '2026-08-04'
  tier: 2
- title: At least 12 states report cyberattacks on water systems, sources say
  url: https://www.cbsnews.com/news/more-states-water-systems-cyberattacks-iran-backed-hackers/
  publisher: CBS News
  date: '2026-08-05'
  tier: 2
- title: Walkinshaw, Thompson, Ramirez Push for Independent Review of CISA Workforce Cuts
  url: https://democrats-homeland.house.gov/news/correspondence/as-americas-infrastructure-faces-cyber-threats-walkinshaw-thompson-ramirez-push-for-independent-review-of-cisa-workforce-cuts
  publisher: House Homeland Security Committee Democrats
  date: '2026-08-21'
  tier: 1
---

Water and wastewater utilities across the United States reported compromised internet-exposed industrial controllers on July 26-27, 2026, according to Dragos.

**Scale.** The FBI and EPA said that utilities in at least seven states had reported incidents. CISA later said it observed activity in July targeting internet-exposed systems at more than 100 water and wastewater entities. Dragos says a first wave locked operators out of nearly 2,000 controllers at over a hundred water utilities. Dragos says a second wave ran malware it calls TURNTAG against about 300 other controllers. It says most showed altered values. Dragos cites public reporting of affected systems in at least 12 states. CBS News named Michigan, Minnesota, Georgia, New Jersey and South Dakota among them, citing unnamed sources.

**Harm.** The FBI and EPA said reported effects included loss of pressure and flooding. CISA said the activity resulted in boil water notices and sustained manual operations. Dragos says victims also reported plant shutdowns. The Clayton County (Ga.) Water Authority said it was investigating an incident that reduced pressure in parts of the county. It issued a precautionary boil water advisory, and officials determined within hours that the water was safe to use.

**Attribution.** The accounts differ.

- A federal advisory on programmable logic controllers, updated July 22, 2026, assessed that Iranian-affiliated actors were conducting attacks on them. It predates these incidents and does not attribute them.
- NPR reported in December that the federal government had not accused any group or nation of the water attacks. WIRED wrote in December that the US government had attributed them to Iranian state-sponsored hackers.
- The Washington Post reported in August, citing unnamed people, that US intelligence agencies were confident Iran's Revolutionary Guard Corps was behind the campaign but had made no formal attribution. One of them said there may be reluctance to contradict the president.
- President Trump said that he did not think there was an Iranian cyberattack, and blamed Minnesota.
- Dragos tracks the actor as a new group, STRUVITE, and says it has not corroborated any connection to an Iran-linked hacktivist persona. Its public post names no country.
- UK Security Minister Dan Jarvis said in December that Iranian state actors "highly likely" attacked industrial devices around the world in July. He did not mention US water utilities.

**CISA staffing.** Minnesota Gov. Tim Walz said the Department of Government Efficiency "took an axe to CISA and left the U.S. exposed to cyber attacks." House Democrats asked the Government Accountability Office to examine CISA's cuts, writing that the agency had lost nearly one-third of its workforce and citing threats to water treatment among other infrastructure. None of the sources read here establishes that the cuts caused or enabled a particular incident.
