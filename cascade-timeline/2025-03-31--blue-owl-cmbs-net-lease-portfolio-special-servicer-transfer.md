---
type: timeline_event
id: 2025-03-31--blue-owl-cmbs-net-lease-portfolio-special-servicer-transfer
previous_ids:
- 2025-03--blue-owl-cmbs-net-lease-portfolio-special-servicer-transfer
date: '2025-03-31'
title: Blue Owl Net Lease Portfolio's $425M CMBS Loan Moves to Special Servicing After Tenant Bankruptcies
importance: 8
status: confirmed
tags:
- blue-owl
- cmbs
- oak-street
- net-lease
- special-servicer
- big-lots
- conns
- sec-edgar
actors:
- Blue Owl Capital
- SitusAMC
- Big Lots
- Conn's Inc.
- S&P Global
capture_lanes:
- Financial Capture
coverage:
- url: https://theramm.substack.com/p/the-blue-owl-system-the-1195-million
  title: 'The Blue Owl System: The $119.5 Million Rescue'
corrections:
- date: '2026-12-23'
  was: DHS purchased the Tremont warehouse under the WEXMAC-TITUS procurement vehicle, at exactly double
    the assessed value.
  now: DHS purchased it; no record we hold shows the purchase went through WEXMAC-TITUS. The price is
    roughly double the county's 2026 figure.
  why: No cited page we could read says this purchase went through WEXMAC-TITUS. Recorded deeds or press
    accounts of them show a private seller conveying the building to the United States. The WEXMAC orders
    on USAspending bought renovation, conversion or operating work. The purchase agreements are unread.
  found_by: research task fix-timeline-entries-that-say-dhs-bought-warehouses-through-wexmac
- date: '2026-10-19'
  was: The body carried no statement of whether the loan had missed payments, and presented the special-servicing
    transfer as a pre-default workout.
  now: SEC 10-D data for the three public trusts holding the loan show no payment default (at most late
    under 30 days in two periods). The loan returned to the master servicer on 2026-01-09 and the workout
    is coded Resolved.
  why: SEC EDGAR 10-D/EX-102 filings.
  found_by: earlier correction, moved from the entry body
- date: '2026-12-26'
  was: Dated March 1, 2025.
  now: The loan transferred on March 31, 2025.
  why: The trust's distribution report gives the transfer date as 3/31/25.
  found_by: investigation-conductor tick 1226d rebuild
- date: '2026-12-26'
  was: Said Blue Owl injected equity into the portfolio in October 2025 to reduce the loan's leverage.
  now: Removed.
  why: The only source is a paywalled report that has not been read; this is unbound, not shown to be
    false.
  found_by: investigation-conductor tick 1226d rebuild
- date: '2026-12-26'
  was: Said the DHS sale of the Tremont warehouse resolved the workout at a subsidized premium and that
    the timing was not coincidental, and that a Choctaw Nation purchase blocked an 8,500-bed ICE conversion.
  now: Removed.
  why: No cited source ties either sale to these conclusions.
  found_by: investigation-conductor tick 1226d rebuild
sources:
- title: BBCMS Mortgage Trust 2023-C19 Form 10-D, Exhibit 99.1 (distribution date 08/15/25)
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852425014978/bcr23c19_ex991-202508.htm
  outlet: SEC EDGAR
  date: '2025-08-15'
  tier: 1
- title: BBCMS Mortgage Trust 2023-C19 Form 10-D, Exhibit 99.1 (distribution date 01/16/26)
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852426000803/bcr23c19_ex991-202601.htm
  outlet: SEC EDGAR
  date: '2026-01-16'
  tier: 1
- title: $1B Blue Owl Portfolio Hit With Bankruptcy Double Whammy
  url: https://www.bisnow.com/national/news/capital-markets/1b-blue-owl-portfolio-hit-with-bankruptcy-double-whammy-129681
  outlet: Bisnow
  date: '2025-06-05'
  tier: 2
event_date_claim: c1
claims:
- id: c1
  type: date
  value: 3/31/25
  qualifier: transferred
  span: The Loan transferred to SS on 3/31/25 due to a potential default associated with properties with
    a total ALA representing over 40% of total $425MM ALA having been rejected in BK court.
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852425014978/bcr23c19_ex991-202508.htm
  read: fetched
  source_kind: primary
- id: c9
  type: figure
  value: $425M
  qualifier: Blue
  span: Blue Owl took out a $425M, interest-only loan at a 6.1% fixed rate in 2023, when the portfolio
    was appraised for more than $1B.
  url: https://www.bisnow.com/national/news/capital-markets/1b-blue-owl-portfolio-hit-with-bankruptcy-double-whammy-129681
  read: fetched
  source_kind: secondary
- id: c10
  type: figure
  value: '42'
  qualifier: Properties
  span: The 42 Properties, which were 100% leased to six tenants, pursuant to triple net
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852425014978/bcr23c19_ex991-202508.htm
  read: fetched
  source_kind: primary
- id: c11
  type: figure
  value: 100%
  qualifier: leased
  span: The 42 Properties, which were 100% leased to six tenants, pursuant to triple net
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852425014978/bcr23c19_ex991-202508.htm
  read: fetched
  source_kind: primary
- id: c12
  type: figure
  value: six
  qualifier: tenants
  span: The 42 Properties, which were 100% leased to six tenants, pursuant to triple net
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852425014978/bcr23c19_ex991-202508.htm
  read: fetched
  source_kind: primary
- id: c13
  type: figure
  value: 40%
  qualifier: level
  span: while the Borrower works to get below the 40% level.
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852425014978/bcr23c19_ex991-202508.htm
  read: fetched
  source_kind: primary
- id: c2
  type: figure
  value: 45%
  qualifier: Loan
  span: Those lease rej ections represented 45% of the Loan
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852425014978/bcr23c19_ex991-202508.htm
  read: fetched
  source_kind: primary
- id: c3
  type: figure
  value: '9'
  qualifier: properties
  span: rejection of leases on 9 of the pools 42 properties by 3/31/25
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852425014978/bcr23c19_ex991-202508.htm
  read: fetched
  source_kind: primary
- id: c4
  type: quote
  value: requires the Loan remains current
  qualifier: forbearance
  span: The Borrower entered into a 6-mos. forbearance, which requires the Loan remains current, while
    the Borrower works to get below the 40% level.
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852425014978/bcr23c19_ex991-202508.htm
  read: fetched
  source_kind: primary
- id: c5
  type: quote
  value: SitusAMC
  qualifier: special servicer
  span: The loan was transferred to the special servicer, SitusAMC, in March due to imminent default.
  url: https://www.bisnow.com/national/news/capital-markets/1b-blue-owl-portfolio-hit-with-bankruptcy-double-whammy-129681
  read: fetched
  source_kind: secondary
- id: c6
  type: figure
  value: 36%
  qualifier: little more than
  span: after occupancy fell from 100% to a little more than 36%
  url: https://www.bisnow.com/national/news/capital-markets/1b-blue-owl-portfolio-hit-with-bankruptcy-double-whammy-129681
  read: fetched
  source_kind: secondary
- id: c7
  type: quote
  value: current on its debt service payments
  qualifier: March
  span: While Blue Owl was current on its debt service payments as of March
  url: https://www.bisnow.com/national/news/capital-markets/1b-blue-owl-portfolio-hit-with-bankruptcy-double-whammy-129681
  read: fetched
  source_kind: secondary
- id: c8
  type: quote
  value: Modification has closed
  qualifier: closed
  span: Modification has closed and loan will be returned to the Master in next 30 to 45 days.
  url: https://www.sec.gov/Archives/edgar/data/1966434/000188852426000803/bcr23c19_ex991-202601.htm
  read: fetched
  source_kind: primary
---
On 3/31/25, a $425M commercial mortgage-backed securities loan on a Blue Owl portfolio of 42 net-leased properties moved to special servicing. A trust report gave the reason as a "potential default": bankrupt tenants had rejected leases on properties carrying more than 40% of the loan's allocated amount.

The report said leases on nine properties, representing 45% of the allocated amount, had been rejected by 3/31/25. Bisnow named SitusAMC as special servicer and Big Lots and Conn's as the bankrupt tenants. It reported that S&P put occupancy at a little more than 36%, down from 100%. Blue Owl was current on debt payments as of March, according to Bisnow.

The borrower entered a six-month forbearance that required the loan to stay current. The trust's January 2026 report said a modification had closed and the loan would return to the master servicer.
