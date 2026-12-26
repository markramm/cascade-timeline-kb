---
type: timeline_event
id: 2025-03-25--world-liberty-financial-usd1-stablecoin
date: 2025-03-25
title: Trump-Linked World Liberty Financial Announces Plans to Launch USD1 Stablecoin
description: World Liberty Financial announced plans for USD1, a dollar stablecoin with reserves held
  by BitGo, to be minted initially on Ethereum and Binance Smart Chain.
importance: 8
actors:
- World Liberty Financial
- Zach Witkoff
- BitGo
- Binance
- Changpeng Zhao
tags:
- crypto
- stablecoin
- financial-capture
- trump-network
capture_type: monetizing_position
status: confirmed
sources:
- title: World Liberty Financial Plans to Launch USD1, the Institutional-Ready Stablecoin (Business Wire
    release)
  url: https://www.silicon.co.uk/press-release/world-liberty-financial-plans-to-launch-usd1-the-institutional-ready-stablecoin
  outlet: Silicon UK / Business Wire
  date: '2025-03-25'
  tier: 1
- title: Trump family crypto venture tapped as part of $2B Emirati-backed investment deal
  url: https://abcnews.go.com/US/trump-family-crypto-venture-tapped-part-2b-emirati/story?id=121415842
  outlet: ABC News
  date: '2025-05-03'
  tier: 1
- title: Binance Aided Trump Crypto Firm Before Founder CZ Sought Pardon
  url: https://news.bloomberglaw.com/crypto/binance-aided-trump-crypto-firm-before-founder-cz-sought-pardon
  outlet: Bloomberg Law
  date: '2025-07-11'
  tier: 1
- title: 'Binance helped Trump-linked crypto firm before founder Changpeng Zhao sought pardon: report'
  url: https://dailyhodl.com/2025/07/11/binance-helped-trump-linked-crypto-firm-before-founder-changpeng-zhao-sought-pardon-report
  outlet: The Daily Hodl
  date: '2025-07-11'
  tier: 3
- title: Binance co-founder Changpeng Zhao calls Bloomberg's Trump stablecoin report 'FUD'
  url: https://www.dlnews.com/articles/people-culture/binance-changpeng-cz-zhao-bloomberg-trump-stablecoin-fud/
  outlet: DL News
  date: '2025-07-12'
  tier: 2
connections:
- MGX investment deal
patterns:
- kleptocratic-capture
capture_lanes:
- Financial Capture
coverage:
- url: https://theramm.substack.com/p/what-world-liberty-didnt-submit
  title: What World Liberty Didn't Submit
  date: '2026-06-06'
- url: https://theramm.transparencycascade.org/p/why-im-digging-into-data-colonialism
  title: Why I'm Digging Into Data Colonialism
  publication: theramm
corrections:
- date: '2026-12-23'
  was: Called Sun's complaint against World Liberty sworn.
  now: The complaint is unverified. The $45 million is also borne out by World Liberty's declaration and
    on-chain records.
  why: World Liberty CTO declaration under penalty of perjury (N.D. Cal. 3:26-cv-03360, Doc. 40-6) identifies
    Blue Anthem wallet transactions of Nov. 25, 2024 and Jan. 19, 2025; read on chain through a public
    Ethereum node on 2026-12-23 they paid 30,000,000 USDC and 15,000,000 USDT. Sun complaint (N.D. Cal.
    Doc. 1; state complaint para 39) states $45 million.
  found_by: reconcile-what-justin-sun-paid (tick1223i-a)
- date: '2026-12-09'
  was: Said the USD1 launch was backed by a $75 million investment from Justin Sun.
  now: Sun's purchases were of WLFI tokens, not USD1.
  why: His complaint in Sun v. World Liberty puts what he paid at $45 million; $75 million is the total
    he announced in January 2025 posts.
  found_by: earlier correction, moved from the entry body
- date: '2026-12-26'
  was: The title said USD1 was announced with Binance backing, and the description cited a partnership
    with Binance.
  now: The announcement named Binance only as the Binance Smart Chain blockchain. Bloomberg reported on
    July 11, 2025 that Binance wrote USD1's basic code, which World Liberty and Changpeng Zhao disputed.
  why: The March 25, 2025 release announces no Binance partnership or backing.
  found_by: investigation-conductor tick 1226d rebuild
event_date_claim: c1
claims:
- id: c1
  type: date
  value: March 25, 2025
  qualifier: March
  span: By businesswire, March 25, 2025, 12:00 pm
  url: https://www.silicon.co.uk/press-release/world-liberty-financial-plans-to-launch-usd1-the-institutional-ready-stablecoin
  read: fetched
  source_kind: primary
- id: c2
  type: quote
  value: inspired by President Donald J. Trump
  qualifier: inspired
  span: the developer of a pioneering DeFi protocol and governance platform inspired by President Donald
    J. Trump, today announced its plans to launch USD1, a stablecoin redeemable 1:1 for the US dollar
  url: https://www.silicon.co.uk/press-release/world-liberty-financial-plans-to-launch-usd1-the-institutional-ready-stablecoin
  read: fetched
  source_kind: primary
- id: c3
  type: quote
  value: Binance Smart Chain
  qualifier: initial blockchains
  span: Initially, USD1 tokens will be minted on the Ethereum (ETH) and Binance Smart Chain (BSC) blockchains,
    with plans to expand to other protocols in the future.
  url: https://www.silicon.co.uk/press-release/world-liberty-financial-plans-to-launch-usd1-the-institutional-ready-stablecoin
  read: fetched
  source_kind: primary
- id: c4
  type: quote
  value: custodied by BitGo
  qualifier: reserves
  span: USD1 reserves will be custodied by BitGo
  url: https://www.silicon.co.uk/press-release/world-liberty-financial-plans-to-launch-usd1-the-institutional-ready-stablecoin
  read: fetched
  source_kind: primary
- id: c5
  type: quote
  value: $2 billion investment in Binance
  qualifier: announced
  span: We are excited to announce today that USD1 has been selected as the official stablecoin to close
    MGX's $2 billion investment in Binance
  url: https://abcnews.go.com/US/trump-family-crypto-venture-tapped-part-2b-emirati/story?id=121415842
  read: fetched
  source_kind: secondary
- id: c6
  type: quote
  value: wrote the basic code
  qualifier: three
  span: Binance wrote the basic code to power USD1, a stablecoin launched by the Trumps’ World Liberty
    Financial Inc., according to three people familiar with the matter.
  url: https://news.bloomberglaw.com/crypto/binance-aided-trump-crypto-firm-before-founder-cz-sought-pardon
  read: fetched
  source_kind: secondary
- id: c7
  type: quote
  value: factually deficient and designed to further a political agenda
  qualifier: factually
  span: According to a World Liberty Financial spokesperson, Bloomberg’s reporting is “factually deficient
    and designed to further a political agenda.”
  url: https://dailyhodl.com/2025/07/11/binance-helped-trump-linked-crypto-firm-before-founder-changpeng-zhao-sought-pardon-report
  read: fetched
  source_kind: secondary
- id: c10
  type: figure
  value: three
  qualifier: three
  span: Binance wrote the basic code to power USD1, a stablecoin launched by the Trumps’ World Liberty
    Financial Inc., according to three people familiar with the matter.
  url: https://news.bloomberglaw.com/crypto/binance-aided-trump-crypto-firm-before-founder-cz-sought-pardon
  read: fetched
  source_kind: secondary
- id: c11
  type: figure
  value: '1'
  qualifier: redeemable
  span: today announced its plans to launch USD1, a stablecoin redeemable 1:1 for the US dollar
  url: https://www.silicon.co.uk/press-release/world-liberty-financial-plans-to-launch-usd1-the-institutional-ready-stablecoin
  read: fetched
  source_kind: primary
- id: c9
  type: date
  value: July 11, 2025
  qualifier: July
  span: July 11, 2025, 11:34 PM UTC
  url: https://news.bloomberglaw.com/crypto/binance-aided-trump-crypto-firm-before-founder-cz-sought-pardon
  read: fetched
  source_kind: secondary
- id: c8
  type: quote
  value: so many factual errors
  qualifier: factual
  span: containing so many factual errors I don’t even know where to begin
  url: https://www.dlnews.com/articles/people-culture/binance-changpeng-cz-zhao-bloomberg-trump-stablecoin-fud/
  read: fetched
  source_kind: secondary
---
On March 25, 2025, World Liberty Financial announced plans to launch USD1, a stablecoin redeemable one-for-one for U.S. dollars. The release described the company as a platform "inspired by President Donald J. Trump." It said BitGo would hold the reserves.

The release said USD1 would initially be minted on the Ethereum and Binance Smart Chain blockchains. The release names no partnership with the Binance exchange.

Binance's part became public later. In May 2025, World Liberty co-founder Zach Witkoff announced that USD1 would be used to close MGX's $2 billion investment in Binance.

On July 11, 2025, Bloomberg reported that Binance wrote the basic code for USD1, citing three unnamed people. A World Liberty spokesperson called the report "factually deficient and designed to further a political agenda." Binance co-founder Changpeng Zhao said it contained many factual errors.
