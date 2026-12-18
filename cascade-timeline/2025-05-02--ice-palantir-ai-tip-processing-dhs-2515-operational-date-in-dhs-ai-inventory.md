---
type: timeline_event
id: 2025-05-02--ice-palantir-ai-tip-processing-dhs-2515-operational-date-in-dhs-ai-inventory
date: '2025-05-02'
title: "ICE Puts Palantir-Supplied AI Tip-Processing Tool Into Operation (DHS-2515)"
importance: 6
status: reported
date_is_publication_date: false
verification: source-verified
event_date_claim: c6
tags:
  - ai-governance
  - domestic-surveillance
  - immigration-enforcement
  - palantir
actors:
  - U.S. Immigration and Customs Enforcement
  - Homeland Security Investigations
  - Palantir Technologies
  - Department of Homeland Security
sources:
  - title: "SI Use Case Inventory: ICE (DHS-2515, SI-Enhanced ICE Tip Processing)"
    url: https://www.dhs.gov/si/use-case-inventory/ice
    publisher: U.S. Department of Homeland Security
    date: '2026-12-18'
    tier: 1
  - title: "2025 DHS AI Use Case Inventory (workbook, Jan. 28, 2026 release)"
    url: https://www.dhs.gov/sites/default/files/2026-02/26_0128_mgmt_2025-DHS-AI-Use-Case-Inventory.xlsx
    publisher: U.S. Department of Homeland Security
    date: '2026-01-28'
    tier: 1
  - title: "ICE Is Using Palantir's AI Tools to Sort Through Tips"
    url: https://www.wired.com/story/ice-is-using-palantirs-ai-tools-to-sort-through-tips/
    publisher: WIRED
    date: '2026-01-28'
    tier: 2
claims:
- id: c8
  type: date
  value: Jan 28, 2026
  qualifier: Security
  span: 'Security

    Jan 28, 2026 4:40 PM'
  url: https://www.wired.com/story/ice-is-using-palantirs-ai-tools-to-sort-through-tips/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-18'
- id: c1
  type: attribution
  value: DHS-2515
  qualifier: SI-Enhanced
  span: SI-Enhanced ICE Tip Processing (DHS-2515)
  url: https://www.dhs.gov/si/use-case-inventory/ice
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-18'
- id: c2
  type: attribution
  value: To reduce the burden of manual tip reviews
  qualifier: reduce
  span: To reduce the burden of manual tip reviews, HSI is introducing a SI-enabled solution to help analysts triage incoming tips.
  url: https://www.dhs.gov/si/use-case-inventory/ice
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-18'
- id: c3
  type: attribution
  value: large language model
  qualifier: enrich
  span: 'This solution uses a large language model (LLM) to enrich web tips with two additional data elements: (1) a high-level summary of the tip (BLUF), and (2) a recommended case category.'
  url: https://www.dhs.gov/si/use-case-inventory/ice
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-18'
- id: c4
  type: attribution
  value: HSI personnel review all SI-enhanced web tip submissions
  qualifier: review
  span: HSI personnel review all SI-enhanced web tip submissions to confirm the recommended case category and determine the next appropriate action.
  url: https://www.dhs.gov/si/use-case-inventory/ice
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-18'
- id: c5
  type: attribution
  value: Palantir
  qualifier: Palantir system
  span: ICE has been using an AI-powered Palantir system to summarize tips sent to its tip line since last spring, according to a newly released Homeland Security document.
  url: https://www.wired.com/story/ice-is-using-palantirs-ai-tools-to-sort-through-tips/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-18'
- id: c6
  type: date
  value: May 2, 2025
  qualifier: operational date listed in the inventory
  span: The date when the AI-enhanced tip processing “became operational” is listed in the inventory as May 2, 2025.
  url: https://www.wired.com/story/ice-is-using-palantirs-ai-tools-to-sort-through-tips/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-18'
- id: c7
  type: attribution
  value: does not mention using AI
  qualifier: 2024
  span: The 2024 version of the inventory does not mention using AI to process tip line submissions.
  url: https://www.wired.com/story/ice-is-using-palantirs-ai-tools-to-sort-through-tips/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-18'
---

DHS's 2025 AI Use Case Inventory records an ICE tool called AI-Enhanced ICE Tip Processing under use-case ID DHS-2515. DHS's web version of the inventory calls the same entry SI-Enhanced ICE Tip Processing.

The inventory workbook lists the vendor as Palantir and the system as Case Management & Analytics (CMA). It lists the operational date as May 2, 2025. The inventory is DHS's own statement, so the date is not independently confirmed.

DHS states the purpose as reducing the burden of manual tip reviews. The solution uses a large language model to add a short summary (a "BLUF") and a recommended case category to each web tip. Homeland Security Investigations personnel review every enhanced tip before it goes further, according to DHS. DHS lists the use case as deployed and not high-impact.

WIRED reported the entry on Jan 28, 2026. It said the 2024 inventory did not mention using AI to process tip line submissions.

The inventory does not say how many tips the tool has processed. It does not say which tip channels beyond "web tips" it covers, or what models sit behind the Palantir system.
