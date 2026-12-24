---
type: timeline_event
id: 2026-01-16--dhs-purchases-fundrise-williamsport-md-warehouse
previous_ids: ["2026-01-27--dhs-purchases-fundrise-williamsport-md-warehouse"]
date: '2026-01-16'
title: "DHS Pays Fundrise $102.4M for 825,620 sqft Williamsport, MD Warehouse — Goldman Sachs Refinanced Seller via $352.7M Loan Portfolio; CBRE Brokered"
importance: 9
actors:
- Fundrise
- Goldman Sachs
- Goldman Sachs Asset Management
- CBRE Group
- Department of Homeland Security
- ICE
- Edward Forst
- State of Maryland
tags:
- fundrise
- goldman-sachs
- williamsport-md
- cbre
- 825620-sqft
- 1500-beds
- wexmac-titus
- goldman-352m-refinancing
- contested-facility
- forst-cbre-holding
sources:
- title: 'GAO-27-108665, Immigration Detention, Appendix V, Table 8 (November 2026)'
  url: https://www.gao.gov/assets/gao-27-108665.pdf
  outlet: U.S. Government Accountability Office
  date: '2026-11'
  tier: 1
- title: "ICE's $38B Warehouse Buying Spree Enriches Developers As Outcry Grows"
  url: https://www.bisnow.com/national/news/industrial/ice-warehouses-38-billion-trammell-crow-blue-owl-rockefeller-group-133346
  outlet: Bisnow
  date: '2026-02'
  tier: 1
- title: "Warren, Raskin Lead 45+ Lawmakers in Investigating Contractors"
  url: https://www.warren.senate.gov/newsroom/press-releases/warren-raskin-lead-45-lawmakers-in-investigating-contractors-real-estate-firms-involved-in-trumps-expansion-of-inhumane-warehouse-detention-centers
  outlet: Office of Senator Elizabeth Warren
  date: '2026-03-30'
  tier: 1
- title: "Dozens of lawmakers to investigate companies building Trump's detention centers"
  url: https://www.salon.com/2026/03/31/dozens-of-lawmakers-to-investigate-companies-building-trumps-detention-centers/
  outlet: Salon
  date: '2026-03-31'
  tier: 2
- title: "Banks Benefiting from ICE Warehouse Craze"
  url: https://substack.perfectunion.us/p/the-worlds-biggest-banks-may-be-benefiting
  outlet: More Perfect Union
  date: '2026'
  tier: 2
- title: "Sellers cash in on ICE's revamp of national detention center network"
  url: https://www.costar.com/article/1306766767/sellers-cash-in-on-ices-revamp-of-national-detention-center-network
  outlet: CoStar
  date: '2026'
  tier: 1
- title: "An obscure contracting method allowed ICE to secretly buy a warehouse in Maryland"
  url: https://www.wypr.org/wypr-news/2026-04-20/an-obscure-contracting-method-allowed-ice-to-secretly-buy-a-warehouse-in-maryland
  publisher: WYPR
  date: '2026-04-20'
  tier: 1
- title: "USAspending award record, ICE definitive contract 70CMSW26C00000002 (SK2)"
  url: https://api.usaspending.gov/api/v2/awards/CONT_AWD_70CMSW26C00000002_7012_-NONE-_-NONE-/
  publisher: USAspending.gov
  date: '2026-12-23'
  tier: 1
- title: "USAspending award record, KVG order 70CDCR26FR0000035"
  url: https://api.usaspending.gov/api/v2/awards/CONT_AWD_70CDCR26FR0000035_7012_N0002325D0048_9700/
  publisher: USAspending.gov
  date: '2026-12-23'
  tier: 1
status: reported
capture_lanes:
- Detention Industrial Complex
- Investment Bank Lender Recovery
- Retail-Investor Real Estate Platform
corrections:
- date: '2026-12-23'
  was: '''~33% markup over the property''s prior valuation'' with no valuation named.'
  now: 'The 33% is labelled as measured against a June 2025 private appraisal of $76.8M; GAO''s measure against assessed value (13%) and the 2022 price are added.'
  why: 'Project Salt Box reported the June 2025 appraisal; GAO-27-108665 Table 8 gives the assessed value and 2022 price.'
  found_by: research task do-our-warehouse-prices-and-markups-match-gao-s-november-2026-table
- date: '2026-10-26'
  was: "830,000-square-foot warehouse (title, body, Transaction Details, tag)"
  now: "825,620 square feet, per the Maryland SDAT record quoted in the state's complaint"
  why: "Maryland v. Noem (now captioned State of Maryland v. Mullin), D. Md. 1:26-cv-00733, ECF 1 (complaint filed 2026-02-23), para. 57, quoting the Maryland Department of Assessments and Taxation record: \"MEGA WAREHOUSE\" with \"an above grade area of 825,620 square feet\"; para. 62 quotes a Washington County permit (Aug. 2021) for an \"825,620 sq. ft. one story shell building\"; para. 63 notes the prior owners' brochure says \"825,000 square foot\" (a marketing round figure). RECAP: https://www.courtlistener.com/recap/gov.uscourts.mdd.600507/gov.uscourts.mdd.600507.1.0.pdf. The complaint's quotation of SDAT was read; the SDAT page itself was not separately fetched."
  found_by: "correction-williamsport-warehouse-square-footage task 2026-10-26"
- date: '2026-12-23'
  was: "Procurement vehicle: WEXMAC-TITUS; other sellers described as WEXMAC-TITUS sellers."
  now: "Title passed by deed. WYPR's account that WEXMAC 'allowed DHS to buy' the warehouse is attributed to WYPR, with what the award records show."
  why: "WYPR, April 20, 2026; USAspending awards 70CMSW26C00000002 (no parent vehicle, not competed, FAR 6.302-1) and 70CDCR26FR0000035 (N0002325D0048, 4 offers)."
  found_by: "research task fix-timeline-entries-that-say-dhs-bought-warehouses-through-wexmac"
verification: captured
claims:
- id: gao1
  type: figure
  value: 13%
  qualifier: ''
  span: Williamsport, Maryland 90,349,800 104,853,740 (2022) 102,400,000 13%
  url: https://www.gao.gov/assets/gao-27-108665.pdf
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
---

> **Correction, 2026-08-27**: This entry's filename/id originally carried the January 27 date (the date the transaction was first *publicly reported*); on 2026-10-17 the filename and id were corrected to 2026-01-16 and the old id kept in `previous_ids`, so published links still resolve. The actual **purchase/deed date is January 16, 2026** — the deed was recorded January 22 and reported January 27. Canon's `date:` field above has been corrected to 2026-01-16 to match. Source: signed memorandum opinion, *State of Maryland v. Mullin*, 1:26-cv-00733-BAH (D. Md.), ECF 43 at 2 ("On January 16, 2026, DHS and ICE purchased the Williamsport Warehouse... for $102.4 million"), corroborated by the deed's January 15, 2026 notarization and the REC's January 15 signature timestamp (after 4:00 p.m.). Planned capacity is also corrected below: ICE's own Record of Environmental Consideration states the facility is "designed to accommodate up to **542** detainees" — not the 1,500 previously stated here, which is the *ceiling* figure from a separate, later-stage internal comment ("could ultimately house 1,500 detainees") rather than the REC's operative design capacity.

In mid-to-late January 2026, **Fundrise** — the retail-facing real-estate crowdfunding platform based in Washington, DC — sold an 825,620-square-foot warehouse (Maryland's tax-assessment record, as quoted in the state's complaint; earlier coverage rounded it to 830,000) in Williamsport, Maryland to the U.S. Department of Homeland Security for **$102.4 million**, with the deed dated January 16, 2026 (recorded January 22; first publicly reported January 27 — the date this entry's filename retains for URL stability). The price was about 33% above a private appraisal of $76.8 million from June 2025, as Project Salt Box reported it. The transaction was **brokered by CBRE Group** (the global commercial real-estate brokerage). The selling entity's asset was **previously refinanced by Goldman Sachs** as part of a documented **$352.7 million Goldman loan portfolio** covering 12 Fundrise properties (see [[goldman-352m-loan-portfolio]] in detention-industrial KB). ICE's own Record of Environmental Consideration states the Williamsport facility is designed to accommodate **up to 542 detainees**; a separate internal DHS comment says the facility "could ultimately house" up to 1,500 if capacity is later expanded (a ceiling, not the REC's operative design figure).

A judge has since **extended a restraining order against ICE detention operations at the Williamsport facility**; Maryland state officials have publicly challenged the site's conversion; and a separate April 15, 2026 NEPA-based judicial halt on construction is documented at [[2026-04-15--judge-halts-williamsport-ice-construction-nepa]].

## Transaction Details

- **Property**: 825,620 sqft warehouse (above-grade area per Maryland SDAT, quoted in Maryland v. Noem, ECF 1 para. 57; the 830,000 figure in early coverage is a rounding) in Williamsport, MD (Washington County)
- **Seller**: Fundrise entity
- **Broker**: CBRE Group
- **Lender to seller**: Goldman Sachs (via $352.7M 12-property loan portfolio)
- **Purchase price**: $102.4 million
- **Above the June 2025 private appraisal ($76.8M, as reported)**: ~33%
- **Above assessed value (GAO, tax year 2024)**: 13%
- **Planned capacity**: 542 detainees per ICE's Record of Environmental Consideration (design figure); up to 1,500 cited elsewhere as an unfinalized expansion ceiling
- **Acquisition instrument**: deed dated January 16, 2026. WYPR reported that WEXMAC "allowed DHS to buy" the warehouse and that DHS hired the brokerage SK2 through it. The award record does not show that for SK2's acquisition-services contract: ICE signed it itself (70CMSW26C00000002), with no parent vehicle, and did not compete it. KVG's renovation order was a WEXMAC order and drew four offers. No record we hold shows the purchase went through WEXMAC-TITUS; the purchase agreement is unread.
- **Status**: Contested — judicial restraining order in place; NEPA construction halt

## The Three-Layer Goldman Exposure

Williamsport is the transaction that **combines three distinct Goldman-related conflicts** in a single deal:

1. **Goldman Sachs as refinancing lender.** The $352.7M Goldman Sachs loan portfolio that refinanced 12 Fundrise properties (including Williamsport) converted what had been a troubling liability on Fundrise's books — the retail-investor platform had struggled with commercial real-estate losses throughout 2022–2024 — into a positioned-for-sale asset. The Goldman refinancing was the mechanism that made Williamsport sellable at federal premium.

2. **Edward Forst (GSA Administrator) Goldman alumni exposure.** Forst is a Goldman Sachs alumnus (partner 1998, CAO 2004, co-head Goldman Sachs Asset Management 2007) with $1.8M–$6.1M+ in retained Goldman exposure (see [[forst-edward]]). Williamsport closed under his tenure as GSA Administrator, while his former employer was the seller's refinancing lender.

3. **Edward Forst CBRE stock holding.** Forst holds **$15K–$50K in CBRE Group stock**. CBRE brokered the Williamsport sale. The GSA Administrator holds equity in the brokerage firm that brokered an ICE warehouse sale. He also holds **$100K–$250K in CoStar Group stock** — the data provider whose reporting documents the 11–13% average ICE warehouse overpayments across the warehouse program.

## The Fundrise Retail-Investor Dimension

Fundrise is distinct from the other warehouse sellers in one important respect: **it is a retail-facing real-estate crowdfunding platform**, meaning ordinary individual investors (not sophisticated institutional LPs) provided the capital that purchased the Williamsport property. The $102.4M sale to DHS therefore represents a **retail-investor profit** generated by:

1. Retail investors contributing capital to Fundrise real-estate funds
2. Fundrise acquiring Williamsport (and 11 similar warehouses)
3. Goldman Sachs refinancing the portfolio in 2024 (converting unrealized losses into investment-grade debt)
4. Federal purchase by DHS at premium
5. Realized profit distributed to Fundrise's retail investor base

The Williamsport sale is consequently the closest thing in the warehouse program to a **taxpayer-to-retail-investor wealth transfer** — rather than a taxpayer-to-institutional-PE or taxpayer-to-foreign-parent transfer. The beneficiaries are dispersed across Fundrise's platform users rather than concentrated in a few identified principals.

This creates a political dynamic distinct from the other transactions: an ordinary investor who owns Fundrise shares has a direct economic interest in the Williamsport sale closing at premium, which diffuses the moral objection.

## Maryland State Resistance

Maryland has been the most aggressive state government in resisting the Williamsport conversion:

- Maryland state officials publicly opposed the ICE facility conversion
- A judge **extended a restraining order** against ICE detention operations at Williamsport
- Maryland Attorney General Anthony Brown has participated in the state-AG coalition challenging related aspects of the detention program
- The April 15, 2026 NEPA-based construction halt ([[2026-04-15--judge-halts-williamsport-ice-construction-nepa]]) was won in federal court

Williamsport, along with Merrimack NH ([[2026-02-24--trammell-crow-merrimack-ice-deal-scuttled-ayotte]]), is one of the two warehouse transactions where state-level intervention has materially disrupted the conversion timeline.

## The Warren-Raskin Letter

The March 29, 2026 Warren-Raskin 52-lawmaker investigation letter ([[2026-03-29--warren-raskin-letter-52-lawmakers-detention-contractors]]) specifically cites the **$102.4M Williamsport, MD warehouse** as a documented example of federal overpayment in the program. **Newmark Group** (a CBRE competitor in commercial real estate brokerage) was one of the six letter recipients; CBRE (which brokered Williamsport) was not named as a recipient, despite its direct brokerage role. Newmark's inclusion rather than CBRE may reflect the specific scope of the investigators' focus on Newmark's separate involvement in other warehouse transactions.

## Significance

The Williamsport transaction is the single most structurally visible example of **the investment-bank-lender-recovery pattern** in the detention pipeline. Goldman Sachs did not directly sell a warehouse in Williamsport (as it did in Roxbury, NJ via DG Roxbury Property Owner LP — see [[2026-02--dhs-purchases-goldman-dalfen-roxbury-nj-warehouse]]). Instead, Goldman was the creditor whose refinancing made the sale possible, positioned its retail-investor borrower to realize premium, and thereby recovered lending exposure through a federal buyer of last resort.

For an investment bank, this is a structurally attractive pattern: the federal buyer provides certainty of repayment at premium pricing, insulating the lender from tenant-credit risk, construction risk, or operational risk. Goldman's $352.7M Fundrise loan portfolio is an early case study of what the full warehouse program could become if replicated across the detention-industrial lender universe.

## Research Gaps

- [x] ~~Specific deed date~~ — **Resolved 2026-08-27**: deed dated January 16, 2026 (recorded Jan 22, reported Jan 27), per signed opinion in *State of Maryland v. Mullin*, ECF 43.
- [ ] Full list of the 12 Fundrise properties Goldman refinanced for $352.7M
- [ ] Which other Fundrise properties from the $352.7M portfolio have been or are being marketed to DHS
- [ ] Fundrise's retail-investor composition — what proportion of its user base is institutional vs. individual?
- [ ] The CBRE brokerage fee and whether CBRE has disclosed the specific broker of record
- [ ] Maryland's specific legal basis for the restraining order and its durability
- [ ] The ultimate operating-contract award for the Williamsport facility (if the conversion is ultimately permitted to proceed)

## Related Entries

- [[forst-edward]] — Goldman + CBRE + CoStar exposure
- [[goldman-352m-loan-portfolio]] (detention-industrial KB analysis)
- [[goldman-sachs-detention]] (detention-industrial KB)
- [[williamsport-md-warehouse]] (detention-industrial KB facility)
- [[2026-04-15--judge-halts-williamsport-ice-construction-nepa]]
- [[2026-02--dhs-purchases-goldman-dalfen-roxbury-nj-warehouse]] — companion Goldman direct-seller case
- [[2026-03-29--warren-raskin-letter-52-lawmakers-detention-contractors]]
- [[warehouse-fungibility-and-the-detention-hedge]]

## GAO comparison (added 2026-12-23)

According to GAO-27-108665, Table 8, the assessed value for tax year 2024 was $90,349,800. ICE's reported price of $102,400,000 was 13% above that assessed value. GAO lists $104,853,740 (2022) as the previous buyer's purchase price, so ICE paid less than that. GAO says tax assessment data is not always a reliable indicator of fair market value.
