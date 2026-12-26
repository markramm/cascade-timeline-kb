---
type: timeline_event
id: 2016-01-01--dhs-hart-homeland-advanced-recognition-technology-program-initiated-replacing-ident
date: '2016-01-01'
title: DHS Began the HART Program in 2016 to Replace Its IDENT Biometric System; GAO Reported Delays and Privacy Gaps in 2023
importance: 8
status: reported
tags:
- biometric-surveillance
- dhs-obim
- hart
- ident
- surveillance-infrastructure
- facial-recognition
- database-consolidation
- privacy-impact-assessment
- gao-audit
- investigation-surveillance-inc
actors:
- Department of Homeland Security
- DHS Office of Biometric Identity Management
- Northrop Grumman Corporation
- Peraton (Veritas Capital)
- Government Accountability Office
sources:
- title: 'Biometric Identity System: DHS Needs to Address Significant Shortcomings in Program Management and Privacy (GAO-23-105959)'
  url: https://www.gao.gov/products/gao-23-105959
  publisher: Government Accountability Office
  date: '2023-09-12'
  tier: 1
- title: Homeland Security centralizes control over the government's largest biometrics database
  url: https://fedscoop.com/homeland-security-centralizes-control-over-the-governments-largest-biometrics-database/
  publisher: FedScoop
  date: '2025-08-14'
  tier: 2
- title: Northrop Grumman Wins $95M DHS Contract for HART Biometric System Development
  url: https://intelligencecommunitynews.com/northrop-grumman-wins-95m-dhs-contract/
  publisher: Intelligence Community News
  date: '2018-02-27'
  tier: 3
- title: Inside the HART of the DHS Office of Biometric Identity Management
  url: https://www.biometricupdate.com/201809/inside-the-hart-of-the-dhs-office-of-biometric-identity-management
  publisher: Biometric Update
  date: '2018-09-04'
  tier: 2
- title: IDENT/HART entry — From Data Criminalization to Prison Abolition
  url: https://abolishdatacrim.org/en/bestiary/identhart
  publisher: Abolish Data Criminalization
  date: '2022-05-01'
  tier: 2
capture_lanes:
- Surveillance Infrastructure
- Digital and Tech Capture
- Detention Industrial Complex
coverage: []
corrections:
- date: '2026-12-26'
  was: Said DHS's February 2026 matching engine was built on HART, with 1.2 billion images, and read a lineage into the databases.
  now: Cut. The February 2026 document was a request for information; no source shows a system built on HART.
  found_by: tick 1226o conductor
- date: '2026-10-08'
  was: ICE operates a parallel 200-million-identity facial recognition database separate from OBIM's HART, per FedScoop (2025).
  now: FedScoop (August 2025) reported that a 200-million-identity database used by ICE, highlighted by 404 Media, "likely relies on OBIM systems, one source told FedScoop."
  why: https://fedscoop.com/homeland-security-centralizes-control-over-the-governments-largest-biometrics-database/ para 23 — 'A large database of 200 million identities used by ICE and recently highlighted by 404 Media likely relies on OBIM systems, one source told FedScoop.'
  found_by: timeline fact-check slice 1 2026-10-08
- date: '2026-10-08'
  was: fingerprints, facial recognition, iris scans, voice prints, DNA, and signatures
  now: fingerprints, palm prints, iris scans and photographs, with planned additions including face and voice data, DNA and other modalities
  why: 'https://abolishdatacrim.org/en/bestiary/identhart ; DHS HART Increment 1 PIA (DHS/OBIM/PIA-004) — HART links fingerprints, palm prints, iris scans and photographs; EFF: at least seven planned identifiers incl. face and voice, DNA, ''other modalities''; signatures appear only as a biographic data element'
  found_by: timeline fact-check slice 1 2026-10-08
- date: '2026-10-08'
  was: IDENT, the legacy Automated Biometric Identification System operational since 1994.
  now: IDENT, the legacy Automated Biometric Identification System designed in 1994 and implemented in 1995.
  why: https://www.biometricupdate.com/201809/inside-the-hart-of-the-dhs-office-of-biometric-identity-management (Chris Burt, Sept 4, 2018) — IDENT 'designed in 1994 and implemented in 1995'; '350,000 transactions on an average weekday'
  found_by: timeline fact-check slice 1 2026-10-08
- date: '2026-10-08'
  was: Data is drawn from FBI's Next Generation Identification (NGI) system, travel documents, employment files, and DMV records
  now: Per abolishdatacrim.org, HART will draw directly from traveler records, employment documents and immigration-benefit applications, and from the FBI's Next Generation Identification (NGI) system, which stores biometrics including photographs taken from state DMVs
  why: https://abolishdatacrim.org/en/bestiary/identhart fn.10 — 'HART will draw directly from records created from travelers to and from the US, employment documents, and from applications for other immigration benefit applications, as well as the FBI NGI system, which stores biometrics, including photographs, taken from state Department of Motor Vehicles'
  found_by: timeline fact-check slice 1 2026-10-08
- date: '2026-12-26'
  was: Data is stored on Amazon Web Services GovCloud; Northrop Grumman was replaced by Peraton after Peraton acquired its federal IT services business.
  now: HART was launched on AWS GovCloud; as of 2022 Peraton, which acquired Northrop Grumman's IT services business in 2020, was developing it. The word "replaced" is cut.
  why: https://abolishdatacrim.org/en/bestiary/identhart ; https://www.biometricupdate.com/201809/inside-the-hart-of-the-dhs-office-of-biometric-identity-management
  found_by: research worker g, tick 1226p
- date: '2026-12-26'
  was: The GAO audit was described in the present tense, including missing privacy assessment information.
  now: GAO reported in 2026 that DHS had since updated the privacy impact assessment (June 2026) and that a 2024 cost estimate was reliable; other recommendations remained open.
  why: https://www.gao.gov/products/gao-23-105959
  found_by: research worker g, tick 1226p
- date: '2026-12-26'
  was: GAO-21-386 put the total cost estimate at $4.3 billion, and the second rebaseline and EFF's seven identifiers were stated.
  now: 'Cut: the figures could not be checked against a page read for this entry.'
  why: https://www.gao.gov/products/gao-21-386
  found_by: research worker g, tick 1226p
claims:
- id: c1
  type: date
  value: '2016'
  qualifier: ''
  span: In 2016, DHS initiated a multi-billion dollar program known as HART, which is intended to replace the legacy system.
  url: https://www.gao.gov/products/gao-23-105959
  read: fetched
  source_kind: primary
- id: c2
  type: figure
  value: 290 million
  qualifier: ''
  span: The system stores over 290 million identities.
  url: https://www.gao.gov/products/gao-23-105959
  read: fetched
  source_kind: primary
- id: c3
  type: figure
  value: 33 months
  qualifier: additional
  span: by an additional 33 months beyond the 2019 plan
  url: https://www.gao.gov/products/gao-23-105959
  read: fetched
  source_kind: primary
- id: c4
  type: figure
  value: $354 million
  qualifier: estimated costs
  span: the program's 2022 rebaseline increased its estimated costs by $354 million
  url: https://www.gao.gov/products/gao-23-105959
  read: fetched
  source_kind: primary
- id: c5
  type: figure
  value: five of 12
  qualifier: ''
  span: DHS fully implemented five of 12 selected Office of Management and Budget privacy requirements.
  url: https://www.gao.gov/products/gao-23-105959
  read: fetched
  source_kind: primary
- id: c6
  type: quote
  value: DHS concurred with the recommendations.
  qualifier: ''
  span: GAO is making nine recommendations to DHS to follow best practices when preparing HART cost and schedule estimates and implement selected privacy requirements for the system. DHS concurred with the recommendations.
  url: https://www.gao.gov/products/gao-23-105959
  read: fetched
  source_kind: primary
- id: c7
  type: date
  value: '1995'
  qualifier: ''
  span: was designed in 1994 and implemented in 1995
  url: https://www.biometricupdate.com/201809/inside-the-hart-of-the-dhs-office-of-biometric-identity-management
  read: fetched
  source_kind: secondary
- id: c8
  type: figure
  value: 230 million
  qualifier: ''
  span: with 230 million unique identity records
  url: https://www.biometricupdate.com/201809/inside-the-hart-of-the-dhs-office-of-biometric-identity-management
  read: fetched
  source_kind: secondary
- id: c9
  type: figure
  value: $95 million
  qualifier: ''
  span: Northrop Grumman Corporation has been awarded a $95 million contract
  url: https://intelligencecommunitynews.com/northrop-grumman-wins-95m-dhs-contract/
  read: fetched
  source_kind: secondary
- id: c10
  type: figure
  value: 42-month
  qualifier: ''
  span: Northrop Grumman will serve as systems developer and integrator for this 42-month effort.
  url: https://intelligencecommunitynews.com/northrop-grumman-wins-95m-dhs-contract/
  read: fetched
  source_kind: secondary
- id: c11
  type: quote
  value: Peraton
  qualifier: ''
  span: HART is now being developed by Peraton, a subsidiary of private equity firm, Veritas Capital
  url: https://abolishdatacrim.org/en/bestiary/identhart
  read: fetched
  source_kind: secondary
- id: c12
  type: quote
  value: will be able to link fingerprints, palm prints, iris scans, and photographs
  qualifier: ''
  span: HART will be able to link fingerprints, palm prints, iris scans, and photographs
  url: https://abolishdatacrim.org/en/bestiary/identhart
  read: fetched
  source_kind: secondary
- id: c13
  type: quote
  value: expected to store voice prints and DNA information
  qualifier: ''
  span: Future iterations of HART are expected to store voice prints and DNA information.
  url: https://abolishdatacrim.org/en/bestiary/identhart
  read: fetched
  source_kind: secondary
- id: c14
  type: quote
  value: they are arguing that we will violate the law
  qualifier: ''
  span: Essentially, they are arguing that we will violate the law.
  url: https://www.biometricupdate.com/201809/inside-the-hart-of-the-dhs-office-of-biometric-identity-management
  read: fetched
  source_kind: secondary
- id: c15
  type: figure
  value: 300 million
  qualifier: more than
  span: houses more than 300 million profiles
  url: https://fedscoop.com/homeland-security-centralizes-control-over-the-governments-largest-biometrics-database/
  read: fetched
  source_kind: secondary
- id: c16
  type: quote
  value: 200 million identities
  qualifier: one source
  span: A large database of 200 million identities used by ICE and recently highlighted by 404 Media likely relies on OBIM systems, one source told FedScoop.
  url: https://fedscoop.com/homeland-security-centralizes-control-over-the-governments-largest-biometrics-database/
  read: fetched
  source_kind: secondary
- id: c17
  type: quote
  value: is making significant progress in advancing
  qualifier: ''
  span: is making significant progress in advancing
  url: https://fedscoop.com/homeland-security-centralizes-control-over-the-governments-largest-biometrics-database/
  read: fetched
  source_kind: secondary
- id: c19
  type: quote
  value: warns that HART will include data collected from innocent people
  qualifier: ''
  span: The Electronic Frontier Foundation (EFF) warns that HART will include data collected from innocent people and questionable sources
  url: https://www.biometricupdate.com/201809/inside-the-hart-of-the-dhs-office-of-biometric-identity-management
  read: fetched
  source_kind: secondary
- id: c20
  type: quote
  value: chief information officer in control of the Office of Biometric Identity Management
  qualifier: ''
  span: The Department of Homeland Security is streamlining control over the federal government’s largest database of biometric data, placing its chief information officer in control of the Office of Biometric Identity Management
  url: https://fedscoop.com/homeland-security-centralizes-control-over-the-governments-largest-biometrics-database/
  read: fetched
  source_kind: secondary
- id: c21
  type: quote
  value: updated the HART schedule in 2025
  qualifier: ''
  span: In response to this recommendation, OBIM updated the HART schedule in 2025.
  url: https://www.gao.gov/products/gao-23-105959
  read: fetched
  source_kind: primary
- id: c18
  type: date
  value: June 2026
  qualifier: ''
  span: in June 2026, we verified that the Department of Homeland Security (DHS) updated the HART PIA
  url: https://www.gao.gov/products/gao-23-105959
  read: fetched
  source_kind: primary
date_precision: year
event_date_claim: c1
---

The Department of Homeland Security began the Homeland Advanced Recognition Technology (HART) program in 2016, according to the Government Accountability Office. HART is meant to replace IDENT, the department's older biometric identity system. IDENT was implemented in 1995. In September 2018, Biometric Update reported that it held 230 million unique identity records.

In February 2018, Northrop Grumman announced a $95 million DHS contract to develop HART. The company described a 42-month effort. A 2022 account by Abolish Data Criminalization, an advocacy project, said Peraton, a subsidiary of Veritas Capital, was by then developing HART after acquiring Northrop Grumman's IT services business.

That account said HART will be able to link fingerprints, palm prints, iris scans and photographs. It said later versions are expected to store voice prints and DNA information. The Electronic Frontier Foundation has warned that HART would take in data on innocent people. An official of the DHS biometrics office answered in 2018 that "they are arguing that we will violate the law."

In September 2023, GAO reported that the legacy system stored over 290 million identities. A new schedule had pushed delivery of HART's initial capabilities back by an additional 33 months beyond the 2019 plan. The 2022 rebaseline raised estimated costs by $354 million. GAO found that DHS had fully implemented five of 12 selected federal privacy requirements. DHS concurred with GAO's recommendations.

In August 2025, FedScoop reported that the DHS chief information officer had taken control of the biometrics office. It described a resource holding more than 300 million profiles. One source told FedScoop that a database of 200 million identities used by ICE likely relies on the office's systems. A White House spokesperson said the department was making significant progress on HART.

GAO's status notes say it verified in June 2026 that DHS updated the HART privacy impact assessment. Others were still marked open.

## Related Entries

- [[2025-08-14--obim-centralized-under-dhs-cio-mccord-biometric-database-300-million-profiles]]
- [[2026-02-20--dhs-unified-biometric-matching-engine-facial-recognition]]
