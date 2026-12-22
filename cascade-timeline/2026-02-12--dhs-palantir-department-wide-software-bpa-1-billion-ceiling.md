---
type: timeline_event
id: 2026-02-12--dhs-palantir-department-wide-software-bpa-1-billion-ceiling
previous_ids: ["2026-02-19--dhs-signs-billion-dollar-palantir-ice-surveillance-contract"]
date: 2026-02-12
title: 'DHS Signs Palantir Department-Wide Software BPA With a $1 Billion Ceiling; ICE and CBP Can Order Under It'
title_corrected: '2026-11-14: earlier title said "for Immigration Surveillance"; Wired and the award record describe department-wide commercial software'
importance: 9
status: reported
actors:
- DHS (Department of Homeland Security)
- Palantir
- Immigration and Customs Enforcement (ICE)
- U.S. Customs and Border Protection
sources:
- url: 'https://api.usaspending.gov/api/v2/awards/CONT_IDV_70RTAC26A00000001_7001/'
  title: 'USAspending award record, PIID 70RTAC26A00000001 (DHS single-award BPA, Palantir)'
  date: '2026-02-12'
  outlet: USAspending.gov
  tier: 1
- url: 'https://www.wired.com/story/department-homeland-security-ice-billion-dollar-agreement-palantir/'
  title: 'DHS Opens a Billion-Dollar Tab With Palantir'
  date: '2026-02-19'
  outlet: WIRED
  tier: 2
- url: 'https://siliconangle.com/2026/02/19/dhs-awards-palantir-1b-deploy-ai-data-analytics-platforms/'
  title: 'DHS Awards Palantir Up to $1B to Deploy AI and Data Analytics Platforms'
  date: '2026-02-19'
  outlet: SiliconANGLE
  tier: 3
- url: 'https://www.bloomberg.com/news/articles/2026-02-05/new-york-s-pension-funds-scrutinize-palantir-over-ice-contract'
  title: "New York Pension Funds Question Palantir on ICE, DHS Contracts"
  date: '2026-02-05'
  outlet: Bloomberg
  tier: 2
- title: SAM.gov notice and attached Limited-Sources Justification, DHS-wide Palantir BPA (LSJ FY25-00257)
  url: https://sam.gov/opp/5ec301a2417f4e68aed185d8fefe379e/view
  publisher: SAM.gov
  date: '2026-05-14'
  tier: 1
- title: Limited-Sources Justification, redacted (PDF attachment)
  url: https://sam.gov/api/prod/opps/v3/opportunities/resources/files/c4857f474c394dcc9346e2900f4a1b36/download
  publisher: DHS / SAM.gov
  date: '2026-05-14'
  tier: 1
- title: FAR 8.405-6, Limiting sources
  url: https://www.acquisition.gov/far/8.405-6
  publisher: Acquisition.gov
  date: '2026-12-22'
  tier: 1
- title: DFARS PGI 204.606, Reporting data (FPDS field rules)
  url: https://www.acquisition.gov/dfarspgi/pgi-204.606-reporting-data.
  publisher: Acquisition.gov
  date: '2026-12-22'
  tier: 1
corrections:
- date: '2026-11-14'
  was: "DHS signed a $1 billion blanket purchase agreement with Palantir for immigration surveillance across ICE and CBP without competitive bidding."
  now: "DHS signed a single-award blanket purchase agreement with Palantir, ceiling $1 billion, to provide commercial software licenses, maintenance and implementation services department wide; ICE and CBP are named by Wired as examples of agencies that can order under it. $0 was obligated on the BPA itself. FPDS/USAspending codes the extent of competition 'full and open' with one offer received; Wired's own phrasing is that agencies can 'essentially skip the competitive bidding process for new purchases', which refers to task orders under the BPA."
  why: "Wired and the USAspending award record both describe the scope as department-wide commercial software, not immigration surveillance; the $1 billion is a ceiling. Found by the TGIE N2 fact-check (items 1 and 5), re-read at source 2026-11-14."
  found_by: "TGIE N2 fact-check pass 1, re-verified by task palantir-wired-bpa-and-2018-letter-check"
- date: '2026-11-16'
  was: "Entry dated 2026-02-19 (the Wired and SiliconANGLE publication date) under the id 2026-02-19--dhs-signs-billion-dollar-palantir-ice-surveillance-contract."
  now: "Entry dated 2026-02-12, the signing date in the USAspending award record (date_signed and period-of-performance start both 2026-02-12); id and file renamed, old id kept in previous_ids."
  why: "The event is the signing, not the press coverage. The old slug also called the BPA a billion-dollar contract when the $1 billion is a ceiling."
  found_by: "investigation-map-april-2026 hub pass; task recheck-canon-dhs-palantir-bpa-date-and-slug-and-tremont-census-basis"
- date: '2026-12-22'
  was: "Tagged single-bid-competed-award. The 2026-11-14 correction removed 'without competitive bidding' on the strength of the record's 'full and open' code and one offer received."
  now: "The agreement was not competed. DHS issued it under a limited-sources justification to Palantir alone; the award record codes it 'ONLY ONE SOURCE - OTHER'. The 'full and open' code matches Palantir's parent GSA schedule contract. Tag changed to sole-source."
  why: "DHS's Limited-Sources Justification LSJ FY25-00257, posted on SAM.gov 2026-05-14 under award number 70RTAC26A00000001, and the fair_opportunity_limited field of the award record, which the earlier check did not read. Read by eye from the scanned pages: page 3 says DHS/OPO ''intends to procure a DHS-wide sole source''; page 10 says ''a sole source to Palantir using its GSA Schedule is the best approach''."
  found_by: "parallel-tick1222m reconciliation, 2026-12-22"
event_date_claim: c1
verification: source-verified
claims:
- id: c1
  type: date
  value: '2026-02-12'
  qualifier: date_signed
  span: '"description":"THE PURPOSE OF THIS SINGLE AWARD BLANKET PURCHASE AGREEMENT (BPA) IS TO PROVIDE PALANTIR COMMERCIAL SOFTWARE LICENSES, MAINTENANCE, AND IMPLEMENTATION SERVICES DEPARTMENT WIDE.","total_obligation":0.0,"subaward_count":0,"total_subaward_amount":null,"date_signed":"2026-02-12"'
  url: https://api.usaspending.gov/api/v2/awards/CONT_IDV_70RTAC26A00000001_7001/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-11-14'
- id: c2
  type: figure
  value: $1 billion
  qualifier: up to
  span: allowing DHS agencies like Customs and Border Protection (CBP) and Immigration and Customs Enforcement (ICE) to essentially skip the competitive bidding process for new purchases of up to $1 billion in products and services from the company
  url: https://www.wired.com/story/department-homeland-security-ice-billion-dollar-agreement-palantir/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-14'
- id: c3
  type: posture
  value: department wide
  qualifier: department wide
  span: According to contracting documents published last week, the blanket purchase agreement (BPA) awarded “is to provide Palantir commercial software licenses, maintenance, and implementation services department wide.”
  url: https://www.wired.com/story/department-homeland-security-ice-billion-dollar-agreement-palantir/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-14'
- id: c4
  type: date
  value: FEBRUARY 19 2026
  qualifier: UPDATED
  span: SHARE UPDATED 17:45 EST / FEBRUARY 19 2026 AI DHS awards Palantir up to $1B to deploy AI and data analytics platforms by Duncan Riley
  url: https://siliconangle.com/2026/02/19/dhs-awards-palantir-1b-deploy-ai-data-analytics-platforms/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-11-14'
- type: date
  value: '2026-05-14'
  qualifier: postedDate
  span: '"postedDate":"2026-05-14T19:30:27.804Z"'
  url: https://sam.gov/api/prod/opps/v2/opportunities/5ec301a2417f4e68aed185d8fefe379e
  read: fetched
  source_kind: primary
  id: u1
  outcome: verified
  checked: '2026-12-22'
- type: quote
  value: Limited Sources Justification DHS Wide Palantir Blanket Purchase Agreement
  qualifier: title
  span: '"title":"Limited Sources Justification DHS Wide Palantir Blanket Purchase Agreement"'
  url: https://sam.gov/api/prod/opps/v2/opportunities/5ec301a2417f4e68aed185d8fefe379e
  read: fetched
  source_kind: primary
  id: u2
  outcome: verified
  checked: '2026-12-22'
- type: quote
  value: 70RTAC26A00000001
  qualifier: number
  span: '"number":"70RTAC26A00000001"'
  url: https://sam.gov/api/prod/opps/v2/opportunities/5ec301a2417f4e68aed185d8fefe379e
  read: fetched
  source_kind: primary
  id: u3
  outcome: verified
  checked: '2026-12-22'
- type: figure
  value: '42'
  qualifier: vendors
  span: ICE’s research included an evaluation of 42 vendors to determine their ability to meet both its current system functionality requirements
  url: https://sam.gov/api/prod/opps/v3/opportunities/resources/files/c4857f474c394dcc9346e2900f4a1b36/download
  read: fetched
  source_kind: primary
  id: u4
  outcome: verified
  checked: '2026-12-22'
- type: date
  value: July 2025
  qualifier: concluded
  span: This market research concluded in July 2025 and the results are documented in the Market Research Report.
  url: https://sam.gov/api/prod/opps/v3/opportunities/resources/files/c4857f474c394dcc9346e2900f4a1b36/download
  read: fetched
  source_kind: primary
  id: u5
  outcome: verified
  checked: '2026-12-22'
- type: quote
  value: ONLY ONE SOURCE - OTHER
  qualifier: fair_opportunity_limited_description
  span: '"fair_opportunity_limited":"ONE","fair_opportunity_limited_description":"ONLY ONE SOURCE - OTHER"'
  url: https://api.usaspending.gov/api/v2/awards/CONT_IDV_70RTAC26A00000001_7001/
  read: fetched
  source_kind: primary
  id: u6
  outcome: verified
  checked: '2026-12-22'
- type: quote
  value: FULL AND OPEN COMPETITION
  qualifier: extent_competed_description
  span: '"extent_competed_description":"FULL AND OPEN COMPETITION"'
  url: https://api.usaspending.gov/api/v2/awards/CONT_IDV_70RTAC26A00000001_7001/
  read: fetched
  source_kind: primary
  id: u7
  outcome: verified
  checked: '2026-12-22'
- type: quote
  value: 47QTCA24D004L
  qualifier: piid
  span: '"piid":"47QTCA24D004L"'
  url: https://api.usaspending.gov/api/v2/awards/CONT_IDV_70RTAC26A00000001_7001/
  read: fetched
  source_kind: primary
  id: u8
  outcome: verified
  checked: '2026-12-22'
- type: quote
  value: only one source is capable
  qualifier: only one source
  span: Only one source is capable of providing the supplies or services required at the level of quality required because the supplies or services are unique or highly specialized
  url: https://www.acquisition.gov/far/8.405-6
  read: fetched
  source_kind: primary
  id: u9
  outcome: verified
  checked: '2026-12-22'
- type: quote
  value: exempt from the requirements in part 6
  qualifier: exempt
  span: Orders placed or BPAs established under Federal Supply Schedules are exempt from the requirements in part 6.
  url: https://www.acquisition.gov/far/8.405-6
  read: fetched
  source_kind: primary
  id: u10
  outcome: verified
  checked: '2026-12-22'
- type: posture
  value: automatically populate
  qualifier: automatically
  span: FPDS will automatically populate this entry for orders placed against multiple award contracts (to include Federal Supply Schedules) and FAR part 8 BPAs
  url: https://www.acquisition.gov/dfarspgi/pgi-204.606-reporting-data.
  read: fetched
  source_kind: primary
  id: u11
  outcome: verified
  checked: '2026-12-22'
tags:
- surveillance
- palantir
- ice
- sole-source
- immigration-enforcement
- corporate-profiteering
capture_lanes:
- Surveillance Infrastructure
- Immigration System Capture
- Corporate Capture
coverage:
  - path: daily-capture-reports/headline/2026-02-19--palantir-dhs-1billion-bpa-ice-cbp-2026.md
    note: "Further re-capture of the same $1B BPA award (SiliconANGLE); dropped as duplicate 2026-10-01."
  - url: https://theramm.substack.com/p/the-mercenaries-gardaworld-kvg-and
    title: "The Mercenaries: GardaWorld, KVG, and the $1.35 Billion Nobody Was Watching"
  - path: daily-capture-reports/headline/2026-02-19--dhs-palantir-1b-ai-analytics-blanket-purchase-agreement-2026.md
    note: "BPA detail — 5-year term, Gotham/Foundry named, task orders pre-approved to $1B ceiling without separate competition; $81M ICE 2025 + $97M ICE 2026 pre-BPA, $1.8B DHS/ICE total since Jan 2025. Consumed 2026-09-20 as duplicate."
  - path: daily-capture-reports/headline/2026-02-01--dhs-palantir-1b-no-bid-ai-surveillance-contract.md
    note: "SECOND re-capture of the $1B DHS-Palantir BPA (after the 02-19 story dropped 2026-09-20), this one dated 2026-02-01 -- the ledger has now captured one award at three different dates. Dropped as duplicate 2026-09-21. Names ImmigrationOS and ELITE as included platforms. CAUTION: one of its four cited sources is capturecascade.org itself, so its zero-Privacy-Impact-Assessments claim is this corpus citing itself, not independent corroboration -- see canon 2026-05-13 for that finding's own sourcing."
updates:
- date: '2026-05-14'
  date_kind: posting date
  heading: 'DHS posts its limited-sources justification: the award record codes the agreement as only one source'
  claims:
  - u1
  - u2
  - u3
  - u4
  - u5
  - u6
  - u7
  - u8
  - u9
  - u10
  - u11
  event_date_claim: u1
  verification: source-verified
  captured_by: capture-watch
  cluster: palantir-dhs
---

DHS signed a single-award blanket purchase agreement with Palantir. Wired reported that the agreement is for commercial software licenses, maintenance and implementation services department wide, and that agencies like CBP and ICE can skip the competitive bidding process for new purchases of up to $1 billion.

## Update (2026-05-14, posting date): DHS posts its limited-sources justification: the award record codes the agreement as only one source

DHS did not compete this agreement. SAM.gov posted DHS's notice, titled "Limited Sources Justification DHS Wide Palantir Blanket Purchase Agreement," under award number 70RTAC26A00000001. The award record codes the agreement "ONLY ONE SOURCE - OTHER."

The same record also reads "FULL AND OPEN COMPETITION." The agreement sits under Palantir's GSA schedule contract, 47QTCA24D004L. Federal rules say orders placed or BPAs established under Federal Supply Schedules are "exempt from the requirements in part 6," the rules on full and open competition. They also let an agency limit sources when "only one source is capable" of providing what is required. Procurement-database rules say the database fills in the record's fair-opportunity procedure label on its own for schedule orders and agreements like this.

The justification says DHS relied on market research by ICE. That research evaluated 42 vendors and concluded in July 2025.

Most pages of the justification are scanned images, so read them in the PDF itself.
