---
type: timeline_event
id: 2026-12-18--wyden-letter-102-gov-addresses-fail-to-block-spoofed-email-cisa-pentagon
date: '2026-12-18'
date_kind: letter date
title: Wyden Tells CISA and the Pentagon That 102 .gov Addresses Still Fail to Block Spoofed Email
importance: 6
status: confirmed
captured_by: capture-watch
cluster: cyber-defense-capacity
event_date_claim: c1
tags:
- cybersecurity
- cisa
- federal-it
- email-security
actors:
- Ron Wyden
- Cybersecurity and Infrastructure Security Agency
- Department of Defense
- National Design Studio
capture_lanes:
- Regulatory Capture
sources:
- title: Wyden Urges Government Agencies to Enforce Common-Sense Email Security, Block Scammers from Impersonating Government Emails
  url: https://www.wyden.senate.gov/news/press-releases/wyden-urges-government-agencies-to-enforce-common-sense-email-security-block-scammers-from-impersonating-government-emails/
  publisher: Office of Sen. Ron Wyden
  date: '2026-12-18'
  tier: 1
- title: Over 100 .gov domains lack full anti-spoofing protections, Wyden says
  url: https://www.nextgov.com/cybersecurity/2026/12/over-100-gov-domains-lack-full-anti-spoofing-protections-wyden-says/417902/
  publisher: Nextgov/FCW
  date: '2026-12-18'
  tier: 2
verification: source-verified
claims:
- type: date
  value: December 18, 2026
  span: December 18, 2026 Wyden Urges Government Agencies to Enforce Common-Sense Email Security
  url: https://www.wyden.senate.gov/news/press-releases/wyden-urges-government-agencies-to-enforce-common-sense-email-security-block-scammers-from-impersonating-government-emails/
  read: fetched
  source_kind: primary
  id: c1
  outcome: verified
  checked: '2026-12-22'
- type: figure
  value: at least 102
  span: Publicly accessible records indicate that at least 102 civilian and defense addresses still fail to block fake emails outright, either because they lack anti-impersonation protections altogether or because their defenses are incomplete.
  url: https://www.wyden.senate.gov/news/press-releases/wyden-urges-government-agencies-to-enforce-common-sense-email-security-block-scammers-from-impersonating-government-emails/
  read: fetched
  source_kind: primary
  id: c2
  outcome: verified
  checked: '2026-12-22'
- type: figure
  value: at least 90
  span: at least 90 federal civilian .gov addresses are omitted from routine email security reports sent to CISA, impeding the agency’s ability to spot government-wide impersonation campaigns.
  url: https://www.wyden.senate.gov/news/press-releases/wyden-urges-government-agencies-to-enforce-common-sense-email-security-block-scammers-from-impersonating-government-emails/
  read: fetched
  source_kind: primary
  id: c3
  outcome: verified
  checked: '2026-12-22'
- type: figure
  value: 28 specific federal civilian and defense agencies
  span: At least 102 .gov addresses managed by 28 specific federal civilian and defense agencies have not fully adopted anti-spoofing protocols
  url: https://www.nextgov.com/cybersecurity/2026/12/over-100-gov-domains-lack-full-anti-spoofing-protections-wyden-says/417902/
  read: fetched
  source_kind: secondary
  id: c4
  outcome: verified
  checked: '2026-12-22'
- type: attribution
  value: neither the State Department’s passport.gov nor the Commodity Futures Trading Commission’s whistleblower.gov has turned on DMARC at all
  span: “For example, neither the State Department’s passport.gov nor the Commodity Futures Trading Commission’s whistleblower.gov has turned on DMARC at all, leaving travelers and whistleblowers exposed to scammers impersonating those offices,” he wrote.
  url: https://www.nextgov.com/cybersecurity/2026/12/over-100-gov-domains-lack-full-anti-spoofing-protections-wyden-says/417902/
  read: fetched
  source_kind: secondary
  id: c5
  outcome: verified
  checked: '2026-12-22'
- type: date
  value: October 2017
  span: In October 2017, at Wyden’s urging, CISA began requiring federal civilian agencies to configure DMARC to block fake emails.
  url: https://www.wyden.senate.gov/news/press-releases/wyden-urges-government-agencies-to-enforce-common-sense-email-security-block-scammers-from-impersonating-government-emails/
  read: fetched
  source_kind: primary
  id: c6
  outcome: verified
  checked: '2026-12-22'
- type: attribution
  value: the domain for the National Design Studio
  span: These include the domain for the National Design Studio, which the Trump administration established in August 2025 to modernize federal websites, and trumprx.gov
  url: https://www.nextgov.com/cybersecurity/2026/12/over-100-gov-domains-lack-full-anti-spoofing-protections-wyden-says/417902/
  read: fetched
  source_kind: secondary
  id: c7
  outcome: verified
  checked: '2026-12-22'
---

Sen. Ron Wyden wrote to CISA and the Defense Department on December 18, 2026 that at least 102 civilian and defense .gov addresses still fail to block fake email outright. His office's release says at least 90 federal civilian .gov addresses are also omitted from the routine email security reports that let CISA spot impersonation campaigns. Nextgov/FCW reported that 28 agencies manage the addresses.

The protection at issue, a standard called DMARC, has been required of federal civilian agencies since October 2017. Wyden's letter says neither the State Department's passport.gov nor the Commodity Futures Trading Commission's whistleblower.gov has turned it on at all. Nextgov/FCW reported that the vulnerable addresses include trumprx.gov and the domain for the National Design Studio, the White House office behind America.gov.

Related events: [[2025-12-04--trump-eliminates-cisa-retention-incentives-workforce-exodus]], [[2026-09-29--eo-14432-streamlining-access-to-government-services-through-america-gov-gsa-nds-omb-login-gov]]
