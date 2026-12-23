---
type: timeline_event
id: 2026-03-05--sec-settlement-rainberry-10m-sun-personal-charges-dismissed-with-prejudice
date: '2026-03-05'
title: SEC Settles Tron Case With Rainberry for $10 Million, Claims Against Justin Sun Dismissed With Prejudice
importance: 8
status: reported
location: Southern District of New York
actors:
- Securities and Exchange Commission
- Justin Sun
- Rainberry Inc.
- Tron Foundation
- BitTorrent Foundation
- World Liberty Financial
capture_lanes:
- Regulatory Capture
- Financial Capture
- Digital and Tech Capture
- International Kleptocracy
tags:
- crypto
- enforcement-dropped
- regulatory-capture
- justin-sun
- tron
- bittorrent
- rainberry
- sec-settlement
- wlfi
- captured-x
sources:
- title: "SEC Files Proposed Settlement with Respect to Wash Trading Claims Against Rainberry, Inc.; Dismisses All Remaining Claims (LR-26496)"
  url: https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26496
  outlet: SEC.gov
  date: '2026-03-05'
  tier: 1
- title: "SEC v. Sun, S.D.N.Y. 1:23-cv-02433, ECF 95 (SEC letter, March 5, 2026)"
  url: https://storage.courtlistener.com/recap/gov.uscourts.nysd.596044/gov.uscourts.nysd.596044.95.0.pdf
  outlet: CourtListener (RECAP)
  date: '2026-03-05'
  tier: 1
- title: "SEC v. Sun, S.D.N.Y. 1:23-cv-02433, ECF 98 (final judgment, filed March 9, 2026)"
  url: https://storage.courtlistener.com/recap/gov.uscourts.nysd.596044/gov.uscourts.nysd.596044.98.0.pdf
  outlet: CourtListener (RECAP)
  date: '2026-03-09'
  tier: 1
- title: "SEC, Justin Sun reach settlement over Tron lawsuit"
  url: https://www.coindesk.com/policy/2026/03/05/sec-justin-sun-reach-settlement-over-tron-lawsuit
  outlet: CoinDesk
  date: '2026-03-05'
  tier: 2
- title: "SEC Moves to Settle Justin Sun Case With $10M Penalty for BitTorrent Owner"
  url: https://decrypt.co/360201/sec-settle-justin-sun-case-10m-penalty-bittorrent-owner
  outlet: Decrypt
  date: '2026-03-05'
  tier: 2
- title: "Trump hosts crypto contest winners at Mar-a-Lago as his coin languishes"
  url: https://www.cnbc.com/2026/04/25/trump-hosts-crypto-contest-winners-at-mar-a-lago-as-his-coin-languishes.html
  outlet: CNBC
  date: '2026-04-25'
  tier: 1
connections:
- id: 2025-01-19--justin-sun-75-million-investment
  relationship: "earlier entry on Sun's World Liberty Financial investment"
- id: 2025-02-27--sec-justin-sun-fraud-case-paused
  relationship: "earlier entry: SEC case paused"
- id: 2026-05-04--wlfi-token-new-all-time-lows-bloomberg-reports-undisclosed-private-sale
  relationship: "later entry on the World Liberty Financial token"
corrections:
- date: '2026-12-23'
  was: 'Body gave CoinDesk''s ''about $75 million'' of World Liberty tokens without qualification.'
  now: 'Added that $75 million is Sun''s announced total and that his company paid $45 million for tokens.'
  why: 'World Liberty CTO declaration under penalty of perjury (N.D. Cal. 3:26-cv-03360, Doc. 40-6) identifies Blue Anthem wallet transactions of Nov. 25, 2024 and Jan. 19, 2025; read on chain through a public Ethereum node on 2026-12-23 they paid 30,000,000 USDC and 15,000,000 USDT. Sun complaint (N.D. Cal. Doc. 1; state complaint para 39) states $45 million.'
  found_by: "reconcile-what-justin-sun-paid (tick1223i-a)"
- date: '2026-12-09'
  was: "Title and body: Justin Sun's 'personal charges' were 'dismissed with prejudice' on March 5, as part of the proposed settlement."
  now: "On March 5 the SEC's letter (ECF 95) attached 'with prejudice' only to the remaining claims against Rainberry and said the judgment would also dismiss all claims against Sun, Tron Foundation and BitTorrent Foundation. The final judgment filed March 9 (ECF 98) dismisses the claims against Sun and the two foundations with prejudice. Title now says 'Claims Against Justin Sun Dismissed With Prejudice' and the body gives the two documents separately."
  why: "ECF 95 (fetched 2026-12-09): 'The remaining claims against Rainberry would be dismissed with prejudice. The Final Judgment would also dismiss all claims against Justin Sun...'. ECF 98 (read through CourtListener, 2026-12-09, page text cannot be re-fetched by span_check): 'all of its claims against Sun, Tron Foundation, and BitTorrent Foundation are DISMISSED WITH PREJUDICE'. The word 'personal' appears in neither."
  found_by: "payer-map-named-trump-meme-coin-buyers-re-read-at-source (worker tick1209k-b); corrected by worker tick1209k-a"
- date: '2026-12-09'
  was: "Body: 'settling for a fraction of potential liability'; 'a textbook investment-for-influence sequence'; Sun's WLFI investment 'beginning January 2025'; SEC paused enforcement 'weeks after Sun was named a WLFI adviser'; Sun sued WLFI over a '$45 million investment'; over 600,000 fabricated trades; celebrity promoters; tags quid-pro-quo and dismissed-with-prejudice."
  now: "Removed. The body now states the SEC's terms and two attributed facts from CoinDesk and CNBC about Sun and World Liberty Financial."
  why: "None of these appears in the SEC release, ECF 95, CoinDesk, Decrypt or CNBC as read on 2026-12-09. CNBC says Sun sued World Liberty 'alleging that it froze his holdings', not over a $45 million investment."
  found_by: "worker tick1209k-a"
event_date_claim: c1
verification: captured
claims:
- id: c1
  type: date
  value: March 5, 2026
  qualifier: Litigation Release No. 26496
  span: Litigation Release No. 26496 / March 5, 2026
  url: https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26496
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
- id: c2
  type: attribution
  value: No. 1:23-cv-02433
  qualifier: S.D.N.Y.
  span: Securities and Exchange Commission v. Justin Sun, et al., No. 1:23-cv-02433 (S.D.N.Y. filed Mar. 22, 2023)
  url: https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26496
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
- id: c3
  type: figure
  value: $10 million
  qualifier: civil penalty
  span: order Rainberry to pay a civil penalty in the amount of $10 million.
  url: https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26496
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
- id: c4
  type: attribution
  value: Section 17(a)(3)
  qualifier: wash trading
  span: If approved by the court, the proposed final judgment would settle the Commission’s claim against Rainberry related to wash trading in violation of Section 17(a)(3) of the Securities Act of 1933, and dismiss, with prejudice, the Commission’s remaining claims against Rainberry and all claims against the other Tron Defendants.
  url: https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26496
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
- id: c5
  type: attribution
  value: without admitting or denying
  qualifier: as to Rainberry
  span: Without admitting or denying the Commission’s allegations as to Rainberry with respect to the settled claim, the Tron Defendants consented to the entry of a final judgment, subject to court approval, that would permanently enjoin Rainberry from violating Section 17(a)(3) of the Securities Act and order Rainberry to pay a civil penalty in the amount of $10 million.
  url: https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26496
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
- id: c6
  type: attribution
  value: dismissed with prejudice
  qualifier: remaining claims against Rainberry
  span: The remaining claims against Rainberry would be dismissed with prejudice. The Final Judgment would also dismiss all claims against Justin Sun, Tron Foundation, and BitTorrent Foundation.
  url: https://storage.courtlistener.com/recap/gov.uscourts.nysd.596044/gov.uscourts.nysd.596044.95.0.pdf
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
- id: c7
  type: attribution
  value: DISMISSED WITH PREJUDICE
  qualifier: claims against Sun, Tron Foundation, and BitTorrent Foundation
  span: and all of its claims against Sun, Tron Foundation, and BitTorrent Foundation are DISMISSED WITH PREJUDICE, without costs or fees.
  url: https://storage.courtlistener.com/recap/gov.uscourts.nysd.596044/gov.uscourts.nysd.596044.98.0.pdf
  read: fetched
  source_kind: primary
  outcome: unreachable
  checked: '2026-12-23'
- id: c8
  type: quote
  value: I am very pleased to confirm that the SEC has moved to dismiss all claims against me, Tron Foundation, and BitTorrent Foundation
  qualifier: Sun wrote
  span: '"I am very pleased to confirm that the SEC has moved to dismiss all claims against me, Tron Foundation, and BitTorrent Foundation," Sun wrote Thursday.'
  url: https://decrypt.co/360201/sec-settle-justin-sun-case-10m-penalty-bittorrent-owner
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-23'
- id: c9
  type: figure
  value: about $75 million
  qualifier: World Liberty Financial tokens bought
  span: Sun bought about $75 million worth of World Liberty Financial tokens
  url: https://www.coindesk.com/policy/2026/03/05/sec-justin-sun-reach-settlement-over-tron-lawsuit
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-23'
- id: c10
  type: attribution
  value: paused last year
  qualifier: SEC's case against Sun
  span: The SEC’s case against Sun was paused last year, alongside numerous other cases the agency brought against crypto firms.
  url: https://www.coindesk.com/policy/2026/03/05/sec-justin-sun-reach-settlement-over-tron-lawsuit
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-23'
- id: c11
  type: attribution
  value: sued the company
  qualifier: alleging that it froze his holdings
  span: Sun, one of the largest publicly known investors in World Liberty, sued the company on Tuesday, alleging that it froze his holdings.
  url: https://www.cnbc.com/2026/04/25/trump-hosts-crypto-contest-winners-at-mar-a-lago-as-his-coin-languishes.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-23'
- id: c12
  type: figure
  value: $45 million
  qualifier: investments totaling
  span: three billion from Blue Anthem’s investments totaling $45 million
  url: https://storage.courtlistener.com/recap/gov.uscourts.cand.468319/gov.uscourts.cand.468319.1.0.pdf
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
---

On March 5, 2026, the SEC filed a proposed final judgment to settle its civil case against Justin Sun, Tron Foundation, BitTorrent Foundation and Rainberry, Inc. The case is SEC v. Sun, No. 1:23-cv-02433, in the Southern District of New York. If the court approved it, the SEC said, the judgment would order Rainberry to pay a $10 million civil penalty and permanently enjoin it from violating Section 17(a)(3) of the Securities Act.

The SEC's litigation release says the judgment would dismiss, with prejudice, the remaining claims against Rainberry and all claims against the other Tron defendants. The SEC's letter to the court words it differently. It says the remaining claims against Rainberry would be dismissed with prejudice, and that the judgment would also dismiss all claims against Sun, Tron Foundation and BitTorrent Foundation.

A final judgment followed. It states that all of the SEC's claims against Sun, Tron Foundation and BitTorrent Foundation are dismissed with prejudice.

According to the SEC, the defendants consented to the judgment without admitting or denying the allegations as to Rainberry. Sun wrote on X, as Decrypt quoted him: "I am very pleased to confirm that the SEC has moved to dismiss all claims against me, Tron Foundation, and BitTorrent Foundation."

CoinDesk reported that Sun bought about $75 million worth of World Liberty Financial tokens, and that the SEC's case against him was paused last year. His own complaint puts Blue Anthem's investments at $45 million. CNBC later reported that Sun sued World Liberty Financial, alleging that it froze his holdings.

Related entries: [[2025-01-19--justin-sun-75-million-investment]] · [[2025-02-27--sec-justin-sun-fraud-case-paused]] · [[2026-04-21--sun-sues-wlfi-frozen-assets-sworn-litigation-disclosure]] · [[2026-05-04--wlfi-token-new-all-time-lows-bloomberg-reports-undisclosed-private-sale]]
