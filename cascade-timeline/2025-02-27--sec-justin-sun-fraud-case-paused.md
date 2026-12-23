---
type: timeline_event
actors:
- Donald Trump
- Trump Administration
- Justin Sun
- Securities and Exchange Commission
capture_lanes:
- Regulatory Capture
- Financial Capture
- 'Digital and Tech Capture'
capture_type: regulatory_capture
connections: []
date: 2025-02-27
description: 'The SEC and the defendants, including Justin Sun, jointly asked on Feb. 26, 2025 to stay the civil fraud case. The judge granted the stay on Feb. 27.'
id: 2025-02-27--sec-justin-sun-fraud-case-paused
corrections:
- date: '2026-12-23'
  was: 'Body: Sun ''invested at least $75 million in Trump-linked crypto assets'' and ''appears to have secured a temporary reprieve''. A second entry, 2025-02-28--justin-sun-sec-investigation-paused, recorded the same stay as an SEC pause of an ''investigation'' after a $75 million investment, with a Trump family take of ''up to $56 million''.'
  now: 'The two entries are merged here. The stay was in a filed case, not an investigation. His company''s documented World Liberty purchases are $45 million; $75 million is his announcement. The $56 million estimate, derived from $75 million, is removed. The merged entry''s ABC, Fortune and NBC links are not carried over.'
  why: 'World Liberty CTO declaration under penalty of perjury (N.D. Cal. 3:26-cv-03360, Doc. 40-6) identifies Blue Anthem wallet transactions of Nov. 25, 2024 and Jan. 19, 2025; read on chain through a public Ethereum node on 2026-12-23 they paid 30,000,000 USDC and 15,000,000 USDT. Sun complaint (N.D. Cal. Doc. 1; state complaint para 39) states $45 million.'
  found_by: "reconcile-what-justin-sun-paid (tick1223i-a)"
- date: '2026-12-11'
  was: The SEC moved to drop the case.
  now: 'The SEC and the defendants filed a joint letter motion to stay (S.D.N.Y. 1:23-cv-02433 ECF 82, Feb. 26, 2025), granted Feb. 27, 2025 (ECF 83). The case was stayed, not dropped; it ended in a consent judgment on Mar. 9, 2026 (ECF 98).'
  found_by: investigation-conductor tick1211n (worker d), docket read via CourtListener
importance: 8
location: 'Washington, D.C.'
notes: Comprehensive tracking of regulatory interactions in cryptocurrency space
patterns:
- kleptocratic-capture
- regulatory-retreat
previous_ids:
- 2025-02-28--justin-sun-sec-investigation-paused
coverage:
- url: https://theramm.substack.com/p/for-the-benefit-of-knaves-at-the
  title: For the Benefit of Knaves at the Cost of Fools
sources:
- date: '2025-02-27'
  outlet: CourtListener (RECAP)
  title: SEC v. Sun, ECF 83, joint stay letter endorsed as granted
  url: https://storage.courtlistener.com/recap/gov.uscourts.nysd.596044/gov.uscourts.nysd.596044.83.0.pdf
  tier: 1
- date: '2025-02-27'
  outlet: Reuters
  title: 'US SEC, Tron founder Justin Sun explore resolution for civil fraud case'
  url: 'https://www.reuters.com/legal/us-sec-tron-founder-justin-sun-explore-resolution-civil-fraud-case-2025-02-26/'
  tier: 1
- date: '2025-02-28'
  outlet: CNN Business
  title: A crypto mogul who invested millions into Trump coins is getting a reprieve on civil fraud charges
  url: 'https://www.cnn.com/2025/02/28/business/crypto-mogul-trump-coins-civil-fraud-charges/index.html'
  tier: 1
- date: '2025-02-26'
  outlet: CNBC
  title: 'SEC, Tron founder Justin Sun explore resolution of civil fraud case'
  url: 'https://www.cnbc.com/2025/02/26/sec-tron-founder-justin-sun-explore-resolution-of-civil-fraud-case.html'
  tier: 2
status: confirmed
tags:
- crypto
- corruption
- regulatory-capture
- government-contracts
- sec
- trump-administration
title: 'Judge stays SEC fraud case against Justin Sun at the joint request of the SEC and the defendants'
event_date_claim: c2
verification: source-verified
claims:
- id: c1
  type: quote
  value: allow the Parties to explore a potential resolution
  qualifier: to explore
  span: move to stay this case to allow the Parties to explore a potential resolution.
  url: https://storage.courtlistener.com/recap/gov.uscourts.nysd.596044/gov.uscourts.nysd.596044.82.0.pdf
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
- id: c2
  type: date
  value: 02/27/25
  qualifier: Filed
  span: Case 1:23-cv-02433-ER Document 83 Filed 02/27/25 Page 2 of 2
  url: https://storage.courtlistener.com/recap/gov.uscourts.nysd.596044/gov.uscourts.nysd.596044.83.0.pdf
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
- id: c3
  type: date
  value: February 26, 2025
  qualifier: ''
  span: February 26, 2025 BY ECF The Honorable Edgardo Ramos
  url: https://storage.courtlistener.com/recap/gov.uscourts.nysd.596044/gov.uscourts.nysd.596044.82.0.pdf
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
- id: c4
  type: figure
  value: $45 million
  qualifier: investments totaling
  span: three billion from Blue Anthem’s investments totaling $45 million
  url: https://storage.courtlistener.com/recap/gov.uscourts.cand.468319/gov.uscourts.cand.468319.1.0.pdf
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-23'
- id: c5
  type: figure
  value: $75 million
  qualifier: total investment
  span: brings his total investment in the platform to $75 million
  url: https://cryptopotato.com/justin-sun-raises-stake-in-world-liberty-financial-to-75m/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-23'
---

On February 26, 2025, the SEC and the defendants, including Justin Sun, filed a joint letter asking Judge Edgardo Ramos to stay the SEC's civil fraud case. The letter asked for a stay to "allow the Parties to explore a potential resolution." Ramos granted it the next day. The case was stayed, not dismissed.

Sun had bought World Liberty tokens in the months before. His complaint against World Liberty puts Blue Anthem's investments at $45 million in total. CryptoPotato had reported a total investment in the platform of $75 million. See [[2025-01-19--justin-sun-75-million-investment]].

The case later ended in a consent judgment: [[2026-03-05--sec-settlement-rainberry-10m-sun-personal-charges-dismissed-with-prejudice]].
