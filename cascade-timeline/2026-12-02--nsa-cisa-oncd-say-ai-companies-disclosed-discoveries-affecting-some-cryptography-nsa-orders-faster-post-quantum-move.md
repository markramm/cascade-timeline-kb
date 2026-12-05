---
type: timeline_event
id: 2026-12-02--nsa-cisa-oncd-say-ai-companies-disclosed-discoveries-affecting-some-cryptography-nsa-orders-faster-post-quantum-move
date: '2026-12-02'
source_published_date: '2026-12-02'
title: NSA, CISA and the National Cyber Director say AI companies disclosed discoveries affecting some cryptography in use; NSA tells national security systems to speed the post-quantum move
importance: 7
status: confirmed
event_date_claim: c1
captured_by: capture-watch
cluster: encryption-lawful-access
needs_non_claude_check: true
anthropic_non_claude_check: required
actors:
- National Security Agency
- Cybersecurity and Infrastructure Security Agency
- Office of the National Cyber Director
- Anthropic
- OpenAI
tags:
- encryption
- post-quantum-cryptography
- ai-cyber-capability
- nsa
- cisa
- anthropic
capture_lanes:
- AI Governance
claims:
- id: c1
  type: date
  value: Wednesday
  span: U.S. cybersecurity officials warned Wednesday that artificial intelligence companies had disclosed “recent discoveries that impact the security of some cryptographic systems currently in use,” a threat they described as coming “alongside the existing concerns about quantum computing.”
  url: https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance
  read: fetched
  source_kind: secondary
  event_date: true
  outcome: verified
  checked: '2026-12-05'
- id: c2
  type: quote
  value: Recently, American SI companies have disclosed discoveries that impact the security of some cryptography currently in use.
  speaker: ONCD, NSA and CISA
  span: Recently, American SI companies have disclosed discoveries that impact the security of some cryptography currently in use.
  url: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-05'
- id: c3
  type: quote
  value: recent SI advances do not present an immediate and widespread threat to that cryptography
  speaker: ONCD, NSA and CISA
  span: Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography.
  url: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-05'
- id: c4
  type: posture
  value: Executive Order 14412
  span: In June, President Trump signed Executive Order 14412 (“Securing the Nation Against Advanced Cryptographic Attacks”) to accelerate the nation’s transition to a post-quantum cryptography readiness posture.
  url: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-05'
- id: c5
  type: quote
  value: immediately accelerate
  speaker: NSA
  via: The Record
  span: At the same time, the NSA separately urged owners, operators and vendors of the government’s most sensitive classified and military networks to “immediately accelerate” their move to quantum-resistant encryption.
  url: https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-05'
- id: c6
  type: attribution
  value: Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle
  span: Shortly after the announcement on Wednesday, a group of the largest AI companies — Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle — said in a joint statement that they “strongly support” the government’s call for organizations to move to NIST’s post-quantum standards “as soon as possible.”
  url: https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-05'
- id: c7
  type: posture
  value: did not say which of them had made the disclosures
  span: The companies did not say which of them had made the disclosures the agencies referred to, nor what those discoveries were.
  url: https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-05'
- id: c8
  type: posture
  value: does not say those algorithms have been broken or weakened
  span: The guidance does not say those algorithms have been broken or weakened, and none are approved for U.S. national security systems.
  url: https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-05'
- id: c9
  type: posture
  value: It was not clear whether the agencies’ Wednesday warning referred to Anthropic’s research.
  span: It was not clear whether the agencies’ Wednesday warning referred to Anthropic’s research.
  url: https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-05'
- id: c10
  type: quote
  value: do not have practical, real-world consequences for today’s security systems
  speaker: Anthropic
  via: The Record
  span: Anthropic noted its results “do not have practical, real-world consequences for today’s security systems” but rather “lower our long-term confidence in structured lattices.”
  url: https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-05'
sources:
- title: Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities (ONCD, NSA, CISA)
  url: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
  tier: 1
- title: 'Feds: AI firms disclosed ''recent discoveries'' on cryptography; NSA wants quicker switch to quantum resistance (The Record)'
  url: https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance
  tier: 1
verification: source-verified
---

The Office of the National Cyber Director, the NSA and CISA said in a joint statement that "American SI companies have disclosed discoveries that impact the security of some cryptography currently in use," using the administration's term for AI. Their assessment, made with those companies, was that "recent SI advances do not present an immediate and widespread threat to that cryptography." The statement pointed to Executive Order 14412, signed in June, which set the post-quantum transition. The NSA separately told owners, operators and vendors of national security systems to "immediately accelerate" their move to quantum-resistant encryption. Its guidance does not say any algorithm has been broken or weakened, The Record reports.

The same day, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle said in a joint statement that they back a move to NIST's post-quantum standards. None said which company made the disclosures or what they were. Days earlier Anthropic had published theoretical research on attacking lattice cryptography, which it said does "not have practical, real-world consequences for today's security systems"; The Record reports it was not clear whether the agencies meant that research.

Disclosure: Claude, which drafted this entry, is made by Anthropic, one of the companies in it. Anthropic's role is stated only as the agencies, The Record and the company's own words give it; whether its research is among the disclosures is not known.
