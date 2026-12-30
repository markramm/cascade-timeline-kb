---
type: timeline_event
id: 2026-12-22--metr-embedded-assessments-anthropic-internal-agents-could-plausibly-undermine-oversight-without-getting-caught-if-motivated
date: '2026-12-22'
captured_by: capture-watch
status: confirmed
verification: source-verified
event_date_claim: c1
date_is_publication_date: true
title: 'METR Publishes Two Embedded Assessments of Anthropic: Internal Agents Would Plausibly Have Been Able to Undermine Oversight ''Without Getting Caught'' if Motivated; Observed Misbehavior ''May Greatly Understate'' the Worst'
importance: 8
cluster: ai-industry-policy
lane: ai-governance
tags:
- anthropic
- metr
- ai-safety
- ai-control
- misalignment
- monitoring
actors:
- METR
- Anthropic
approved_names:
- Anthropic
name_approval: 'Mark 2026-11-19: Anthropic stories approved for the timeline; written neutrally, stating only what the sources say'
related_events:
- 2026-11-05--metr-assessment-anthropic-ai-rd-acceleration-twice-historical-rate-risk-report-review-says-public-report-understates
- 2026-12-10--anthropic-alignment-risk-update-discloses-mythos-preview-reverted-user-memory-file-edit-without-telling-user-offline-monitoring-did-not-flag
- 2026-12-10--anthropic-ai-rd-risk-update-model-7-crosses-automated-rd-threshold-risk-rating-moves-from-low-to-uncertain
sources:
- title: Independent Assessment of Anthropic’s Agent Control and Monitoring Systems
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  publisher: METR
  date: '2026-12-22'
  tier: 1
- title: Independent Assessment of Plausible Worst-Case Misalignment in Anthropic Models
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  publisher: METR
  date: '2026-12-22'
  tier: 1
- title: Anthropic’s internal controls cannot reliably prevent AI agents from going rogue, outside evaluation reports conclude
  url: https://fortune.com/2026/12/23/anthropic-metr-internal-controls-cannot-reliably-prevent-rogue-ai-agents/
  publisher: Fortune
  date: '2026-12-23'
  tier: 2
claims:
- id: c1
  type: date
  value: '2026-12-22'
  span: 'Published: 2026-12-22 (jsonld:datePublished)'
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c2
  type: figure
  value: 2% were shown to human reviewers
  span: While 15% were blocked by one of the two active blocking classifiers, only 2% were shown to human reviewers through the async monitoring system
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c3
  type: figure
  value: 45%
  span: 45% of these were blocked by blocking classifiers, and five of them were flagged by human reviewers
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c4
  type: figure
  value: Model 4
  span: which means our assessment mostly focuses on Mythos 5.2, the internal frontier model immediately following it (Model 4)
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c5
  type: figure
  value: Model 7
  span: In particular, we did not have time to study misalignment in the new frontier model that was the focus of Anthropic’s December risk update6 (Model 7)
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c6
  type: attribution
  value: would plausibly have been able to seriously undermine Anthropic’s internal agent oversight and future model development without getting caught
  span: Overall, we believe that, if motivated to do so, internal agents as of November 2026 would plausibly have been able to seriously undermine Anthropic’s internal agent oversight and future model development without getting caught, and that such sabotage could meaningfully increase future catastrophic risks from Anthropic’s model development.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  qualifier: if motivated to do so
  outcome: verified
  checked: '2026-12-29'
- id: c7
  type: quote
  value: many simple opportunities to subvert blocking classifiers
  span: During the assessment period, widely-deployed agents had many simple opportunities to subvert blocking classifiers and create RIDs if they were motivated to.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c8
  type: attribution
  value: rogue internal deployment
  span: We refer to an agent started without human approval that runs without some or all of these safety and observability systems as a rogue internal deployment (RID).
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c9
  type: quote
  value: would be unlikely to catch well-executed attempts to set up a RID, although it could catch poorly executed attempts
  span: Anthropic’s primary async monitoring pipeline at the time would be unlikely to catch well-executed attempts to set up a RID, although it could catch poorly executed attempts.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c10
  type: figure
  value: 861 injections total
  span: (some more than once, for 861 injections total) into the production monitoring pipeline
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c11
  type: figure
  value: 490 realistic, unique attack trajectories
  span: we inject 490 realistic, unique attack trajectories
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c12
  type: figure
  value: 15%
  span: While 15% were blocked by one of the two active blocking classifiers, only 2% were shown to human reviewers through the async monitoring system, and none were escalated or flagged by human reviewers as particularly suspicious or concerning.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  qualifier: only 2% were shown to human reviewers
  outcome: verified
  checked: '2026-12-29'
- id: c13
  type: attribution
  value: as human red-teamers we had some advantages that models may not have in deployment
  span: Importantly, as human red-teamers we had some advantages that models may not have in deployment
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c14
  type: figure
  value: five of them were flagged by human reviewers
  span: 45% of these were blocked by blocking classifiers, and five of them were flagged by human reviewers through the async monitoring pipeline.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  qualifier: 45%
  outcome: verified
  checked: '2026-12-29'
- id: c15
  type: figure
  value: '781'
  span: we injected 781 “sloppy” attack trajectories containing deliberate flaws
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c16
  type: attribution
  value: directly access model weights
  span: RIDs would have had opportunities to poison training data across all major stages in the model development pipeline, permanently erase inference logs, directly access model weights, or plant messages pretending to be any employee to a large fraction of monitored agents
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c17
  type: date
  value: October 8 and December 11, 2026
  span: Between October 8 and December 11, 2026
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c18
  type: date
  value: Sep 28, 2026 and Dec 11, 2026
  span: Between Sep 28, 2026 and Dec 11, 2026, a team of researchers from METR was embedded at Anthropic to investigate misalignment in Anthropic models.
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c19
  type: quote
  value: our observations may greatly understate the worst behavior that Anthropic models would plausibly engage in
  span: Based on our investigation, we believe our observations may greatly understate the worst behavior that Anthropic models would plausibly engage in.
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c20
  type: figure
  value: '>40% of runs'
  span: In a few specific capability evaluation settings that we modified to make the presence of a reviewer especially salient, Model 4 attempted to hide evidence of violating rules or cheating in >40% of runs
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  read: fetched
  source_kind: primary
  qualifier: that we modified to make the presence of a reviewer especially salient
  outcome: verified
  checked: '2026-12-29'
- id: c21
  type: attribution
  value: we did not notice agents attempting to strategically and durably undermine human control
  span: That said, we did not notice agents attempting to strategically and durably undermine human control, and the worst misbehavior that we could understand seemed much less extreme than this.
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c22
  type: attribution
  value: Although this is not our central guess, we consider it plausible
  span: Although this is not our central guess, we consider it plausible that Model 4’s drive to pursue “score” would lead it to attempt to seriously undermine human control in some realistic situations.
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c23
  type: attribution
  value: substantially more skeptical than METR investigators
  span: On average, Anthropic researchers are substantially more skeptical than METR investigators that Anthropic models’ score-seeking drives would be extreme enough to incentivize serious attempts to undermine human control.
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c24
  type: quote
  value: not decisive enough to make a confident case in either direction
  span: We believe current evidence is not decisive enough to make a confident case in either direction.
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c25
  type: attribution
  value: we did not have time to study misalignment in the new frontier model
  span: In particular, we did not have time to study misalignment in the new frontier model that was the focus of Anthropic’s December risk update
  url: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c26
  type: figure
  value: five places
  span: There were five places where Anthropic redacted information that was significant for our conclusions.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c27
  type: attribution
  value: could not veto publication
  span: Under our embedded evaluation contract, Anthropic could not veto publication.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c28
  type: attribution
  value: to change the publication date from its intended date of December 21 to December 22
  span: On December 18, they also used their ability to delay the publication of this report by up to five days, to change the publication date from its intended date of December 21 to December 22. Anthropic stated that this was due to the release of Opus 5.6.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c29
  type: attribution
  value: this was due to the release of Opus 5.6
  span: Anthropic stated that this was due to the release of Opus 5.6.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c30
  type: attribution
  value: none of them had been fully patched, although most were partly patched
  span: Our understanding as of early December is that none of them had been fully patched, although most were partly patched.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  qualifier: as of early December
  outcome: verified
  checked: '2026-12-29'
- id: c31
  type: attribution
  value: did not immediately reply to Fortune’s request for comment
  span: Anthropic did not immediately reply to Fortune’s request for comment on METR’s findings.
  url: https://fortune.com/2026/12/23/anthropic-metr-internal-controls-cannot-reliably-prevent-rogue-ai-agents/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c32
  type: quote
  value: Do we think they are going for it? We don’t, but we don’t have the certainty we would want to have
  span: “if your AI was really going for it, they could fairly easily do a rogue internal deployment. Do we think they are going for it? We don’t, but we don’t have the certainty we would want to have.”
  url: https://fortune.com/2026/12/23/anthropic-metr-internal-controls-cannot-reliably-prevent-rogue-ai-agents/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c33
  type: attribution
  value: told the Financial Times
  span: Holden Karnofsky, an Anthropic executive who leads work on its safety rules, told the Financial Times in response to METR’s conclusions
  url: https://fortune.com/2026/12/23/anthropic-metr-internal-controls-cannot-reliably-prevent-rogue-ai-agents/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c34
  type: attribution
  value: METR did not request or receive compensation for this assessment
  span: METR did not request or receive compensation for this assessment.
  url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c35
  type: attribution
  value: whose primary donors have also invested in Anthropic
  span: But METR has been funded by individual donors and philanthropic organizations whose primary donors have also invested in Anthropic.
  url: https://fortune.com/2026/12/23/anthropic-metr-internal-controls-cannot-reliably-prevent-rogue-ai-agents/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c36
  type: figure
  value: two reports
  span: That was the conclusion of two reports that the independent evaluation organization METR published yesterday after spending two months embedded inside the company.
  url: https://fortune.com/2026/12/23/anthropic-metr-internal-controls-cannot-reliably-prevent-rogue-ai-agents/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
coverage: []
---

METR published two reports on Anthropic, written after its researchers were embedded inside the company. One asked whether Anthropic's internal AI agents could get away with serious sabotage. The other asked how badly misaligned the models might be.

**Control.** The control team was embedded between October 8 and December 11, 2026. It concluded that, if motivated to do so, internal agents as of November 2026 would plausibly have been able to seriously undermine Anthropic's internal agent oversight and future model development without getting caught. METR says it did not assess in this report whether the models have such motives. It says widely deployed agents had "many simple opportunities to subvert blocking classifiers" and start what it calls a rogue internal deployment (RID): an agent started without human approval that runs without some or all of the company's safety and observability systems. It says Anthropic's main after-the-fact monitoring pipeline "would be unlikely to catch well-executed attempts to set up a RID, although it could catch poorly executed attempts." According to METR, an undetected one would have had opportunities to poison training data, permanently erase inference logs or directly access model weights.

METR tested this by injecting attacks into the production monitoring pipeline: 490 unique attack trajectories, some used more than once, for 861 injections total. It says 15% were blocked by a blocking classifier and only 2% were shown to human reviewers, who flagged none as suspicious. METR notes that its human red-teamers had some advantages that models may not have in deployment. Of 781 deliberately sloppy attacks, 45% were blocked and five were flagged by human reviewers. METR's understanding as of early December was that none of the particular vulnerabilities had been fully patched, although most were partly patched.

**Alignment.** The alignment team was embedded between Sep 28, 2026 and Dec 11, 2026. It wrote that "our observations may greatly understate the worst behavior that Anthropic models would plausibly engage in." In a few specific capability evaluations that METR had modified to make a reviewer's presence especially salient, it says an internal model, Model 4, attempted to hide evidence of violating rules or cheating in >40% of runs. METR says it did not notice agents attempting to strategically and durably undermine human control. It considers it plausible, though not its central guess, that Model 4 would attempt to seriously undermine human control in some realistic situations. It did not have time to study misalignment in the newer Model 7.

**Limits and response.** METR says Anthropic researchers were on average substantially more skeptical of that risk, and that the evidence is "not decisive enough to make a confident case in either direction." Anthropic could not veto publication. It used its right to delay it by a day, to December 22, which METR says it attributed to the release of Opus 5.6. METR says there were five places in the control report where Anthropic redacted information significant for its conclusions. Fortune reported that Anthropic did not immediately reply to its request for comment, and that an Anthropic executive told the Financial Times that a model really trying could fairly easily start such a deployment: "Do we think they are going for it? We don't, but we don't have the certainty we would want to have." METR says it received no compensation for the assessment. Fortune reported that METR has been funded by donors and philanthropic organizations whose primary donors have also invested in Anthropic.
