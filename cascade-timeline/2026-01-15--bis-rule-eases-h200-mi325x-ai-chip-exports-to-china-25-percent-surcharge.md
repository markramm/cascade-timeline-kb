---
type: timeline_event
id: 2026-01-15--bis-rule-eases-h200-mi325x-ai-chip-exports-to-china-25-percent-surcharge
date: '2026-01-15'
title: "BIS Final Rule Eases H200/MI325X AI-Chip Exports to China (Presumption of Denial → Case-by-Case); a Separate Proclamation Sets a 25% Import Duty on Covered Chips"
importance: 7
status: reported
tags:
  - ai-governance
  - export-control
  - government-revenue-capture
  - china
  - nvidia
  - selective-regulation
actors:
  - Bureau of Industry and Security (BIS)
  - Department of Commerce
  - Howard Lutnick
  - Nvidia
  - AMD
  - Alibaba / Tencent / ByteDance (approved purchasers)
sources:
  - title: "Revision to License Review Policy for Advanced Computing Commodities, 91 FR 1684 (2026-00789)"
    url: https://www.federalregister.gov/documents/full_text/text/2026/01/15/2026-00789.txt
    publisher: Federal Register
    tier: 1
  - title: "Proclamation 11002 of January 14, 2026, 91 FR 2443"
    url: https://www.federalregister.gov/documents/full_text/text/2026/01/20/2026-01052.txt
    publisher: Federal Register
    tier: 1
  - title: "Revision to License Review Policy for Advanced Computing Commodities (Federal Register 2026-00789)"
    url: https://www.federalregister.gov/documents/2026/01/15/2026-00789/revision-to-license-review-policy-for-advanced-computing-commodities
    publisher: Federal Register / BIS
    date: '2026-01-15'
    tier: 1
  - title: "Administration Policies on Advanced AI Chips Codified, with Reverberations Across AI Ecosystem"
    url: https://www.mayerbrown.com/en/insights/publications/2026/01/administration-policies-on-advanced-ai-chips-codified
    publisher: Mayer Brown
    date: '2026-01-20'
    tier: 1-equivalent
  - title: "Trump Administration Approves Nvidia H200 Exports to China with 'Trump Surcharge' and Strict Security Mandates"
    url: https://markets.financialcontent.com/stocks/article/marketminute-2026-1-19-trump-administration-approves-nvidia-h200-exports-to-china-with-trump-surcharge-and-strict-security-mandates
    publisher: Financial Content / Market Minute
    date: '2026-01-19'
    tier: 2
  - title: "Trump says China is blocking Nvidia H200 purchases despite US approval"
    url: https://www.tomshardware.com/tech-industry/trump-says-china-is-blocking-h200-purchases
    publisher: Tom's Hardware
    date: '2026-05-01'
    tier: 2
coverage:
  - url: https://theramm.transparencycascade.org/p/too-big-to-fail-who-decides-which
    title: "Too Big to Fail: Who Decides Which Chips Go to China"
corrections:
- date: '2026-12-03'
  kind: fact
  was: "The BIS rule carried a 25% US-government fee ('Trump surcharge') collected on H200 exports; Commerce cleared ~10 Chinese firms for up to 75,000 units each; the rule required independent US security testing."
  now: "The rule (91 FR 1684) sets no fee; the 25 percent is a Section 232 import duty under Proclamation 11002 (91 FR 2443). The firm and unit counts rest on press reports with no primary source found. The rule's third-party testing confirms technical capabilities."
  why: "Read at the Federal Register: rule 2026-00789 full text and Proclamation 11002 (2026-01052)."
  found_by: "trace-the-legal-basis-and-rule-history-of-u-s-ai-chip-export-controls-to-china (tick1203h), conductor re-read of the rule text"
- date: '2026-12-03'
  kind: fact
  was: "the only license fact in primary records is Nvidia's disclosure of one February 2026 license for small amounts"
  now: "House Foreign Affairs Chairman Mast's Nov 19, 2026 release: 3.4 million requested, more than 879,000 approved by BIS; none shipped as of May 11, 2026 per eWeek"
  why: "Committee release read at source (foreignaffairs.house.gov) after the earlier correction the same day"
  found_by: "bind-the-just-security-nvidia-timeline-items-canon-lacks-to-their-own-sources (tick1203h)"
---

Effective January 15, 2026, the Commerce Department's Bureau of Industry and Security published a final rule (Federal Register 2026-00789) shifting the export-license review posture for NVIDIA H200- and AMD MI325X-equivalent AI chips to China and Macau from "presumption of denial" to **case-by-case review** — chips below 21,000 total processing performance / 6,500 GB/s DRAM bandwidth qualify (next-gen Blackwell stays denied). Conditions in the rule: a 50% cap on China/Macau shipments, know-your-customer procedures, and independent third-party testing to confirm the chips' technical capabilities. The rule itself sets no fee. The 25 percent is a separate Section 232 import duty: Proclamation 11002, signed January 14 and published January 20, 2026 (91 FR 2443), says "imports of Covered Products will be subject to a 25 percent ad valorem duty rate," for goods entered on or after January 15, with use-based exemptions; the proclamation text names no country, company or chip, and the White House fact sheet ties it to the H200 and MI325X. Press reports that Commerce cleared about 10 Chinese firms for up to 75,000 units each, that Chinese orders exceeded 2 million chips, and that no deliveries had occurred by May 2026 are not confirmed by any primary document read. House Foreign Affairs Committee Chairman Brian Mast's November 19, 2026 release reports requested sales of 3.4 million AI chips to China and "the approval of more than 879,000 by BIS" ([[2026-11-19--house-foreign-affairs-chairman-mast-releases-bis-ai-chip-license-data-3-4-million-requested-879000-approved]]); eWeek, reading the committee's records, reports none had shipped as of May 11, 2026.

This is a second face of the AI-governance selective-regulation pattern, and it sharpens the deregulation-asymmetry finding by contrast. The same Commerce Department that on June 12, 2026 wielded export-control authority to shut down a US firm's models worldwide ([[2026-06-12--commerce-export-control-order-forces-anthropic-to-suspend-fable-5-mythos-5-worldwide]]) had, five months earlier, *loosened* the license review for the same class of chips bound for China, while a same-week proclamation put a 25% import duty on covered chips. Export-control authority is applied selectively: loosened for chip sales, tightened against a US AI firm. The duty also instances the forced-government-equity / revenue-capture pattern already documented for Lutnick ([[2025-09-10--lutnick-forces-corporate-govt-equity]]). Sits in the AI-governance arc with [[2026-06-02--eo-promoting-advanced-ai-innovation-security-voluntary-framework-shortened-prerelease-window]] and [[2025-12-11--eo-14365-ai-preemption-doj-litigation-task-force-against-state-ai-laws]]. Surfaced 2026-06-14 by the re-sweep after the AI-governance lane was added.
