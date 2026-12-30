---
type: timeline_event
id: 2026-12-18--anthropic-says-next-opus-model-will-block-llm-pretraining-research-its-own-research-models-not-limited
date: '2026-12-18'
captured_by: capture-watch
status: confirmed
verification: source-verified
event_date_claim: c1
date_is_publication_date: true
title: Anthropic Says Its Next Opus Model Will Block LLM Pretraining Research for All Users by Default; Its Own Research Models Are Not Limited
importance: 7
cluster: ai-industry-policy
lane: ai-governance
tags:
- anthropic
- claude
- compute-multipliers
- ai-research
- market-power
actors:
- Anthropic
- Sam McCandlish
- Elon Musk
- Clément Delangue
approved_names:
- Anthropic
- Claude Opus
name_approval: 'Mark 2026-11-19: Anthropic stories approved for the timeline; written neutrally, stating only what the sources say'
related_events:
- 2026-12-10--anthropic-ai-rd-risk-update-model-7-crosses-automated-rd-threshold-risk-rating-moves-from-low-to-uncertain
sources:
- title: Expanding our safeguards on AI research
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  publisher: Anthropic
  date: '2026-12-18'
  tier: 1
- title: Anthropic to block Claude from being used to pretrain new AI models
  url: https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html
  publisher: CNBC
  date: '2026-12-20'
  tier: 2
claims:
- id: c1
  type: date
  value: Dec 18, 2026
  span: Expanding our safeguards on AI research Published Dec 18, 2026 Category Safeguards
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c2
  type: posture
  value: Starting with our next Opus model, we will block research on pretraining
  span: Starting with our next Opus model, we will block research on pretraining, the first stage of building large language models (LLMs).
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c3
  type: attribution
  value: LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes
  span: Starting with our next Opus model, we’ll block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes.
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c4
  type: attribution
  value: The blocks will apply to all users by default
  span: The blocks will apply to all users by default, partly because we often can’t tell who’s behind a request, and partly because compute multipliers spread quickly.
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c5
  type: attribution
  value: Any blocks will be visible to the user
  span: Any blocks will be visible to the user, and when they’re applied, users can continue blocked work on an earlier Claude model.
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  qualifier: on an earlier Claude model
  outcome: verified
  checked: '2026-12-29'
- id: c6
  type: attribution
  value: limiting how much each new model improves
  span: We’re also limiting how much each new model improves at developing pretraining methods, AI architectures, and kernels.
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c7
  type: attribution
  value: Our internal research models do not have these limits
  span: Our internal research models do not have these limits, for reasons I explain below.
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c8
  type: attribution
  value: When a released model helps someone else find one, we can’t do any of that
  span: When our models help us find a compute multiplier, we can guard it, test the models we build with it, and slow down if we need to. When a released model helps someone else find one, we can’t do any of that.
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  qualifier: When our models help us find a compute multiplier
  outcome: verified
  checked: '2026-12-29'
- id: c9
  type: attribution
  value: three main risks
  span: 'There would be three main risks if compute multipliers were readily discoverable:'
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c10
  type: attribution
  value: Dangerous models could spread
  span: Dangerous models could spread. We try to stop people from using Claude to build bioweapons or commit cyberattacks
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c11
  type: attribution
  value: Progress could outpace human control
  span: Progress could outpace human control. Each compute multiplier leads to more capable models
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c12
  type: attribution
  value: China could catch up
  span: China could catch up. The most powerful AI should be built in democracies
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c13
  type: quote
  value: triggering the safeguard invisibly was the wrong choice
  span: We quickly updated it to visibly fall back to an earlier model, but triggering the safeguard invisibly was the wrong choice.
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c14
  type: attribution
  value: in June, we launched a safeguard that weakened Claude’s responses without telling users
  span: in June, we launched a safeguard that weakened Claude’s responses without telling users when it affected their requests.
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c15
  type: quote
  value: people might reasonably object that we’re keeping a capability for ourselves
  span: But our research models don’t have the limits described above, so people might reasonably object that we’re keeping a capability for ourselves.
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c17
  type: quote
  value: the blast radius of these ‘safeguards’ has been way too large
  span: '"In the past, the blast radius of these ''safeguards'' has been way too large, creating issues even for AI or other work that is not directly competitive with Anthropic," SpaceX CEO Elon Musk wrote on X in reply to Anthropic''s post.'
  url: https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c18
  type: quote
  value: accelerating concentration of extreme power and capabilities into fewer hands
  span: '"Sorry to be blunt Sam but I believe it''s a very bad decision that makes the world much more unsafe by accelerating concentration of extreme power and capabilities into fewer hands," Delangue posted on X.'
  url: https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c19
  type: attribution
  value: Hugging Face CEO Clement Delangue
  span: Hugging Face CEO Clement Delangue replied to McCandlish, saying that the move would hurt legitimate AI research.
  url: https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c20
  type: attribution
  value: Nvidia is in the process of acquiring Hugging Face
  span: AI chip giant Nvidia is in the process of acquiring Hugging Face.
  url: https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c21
  type: attribution
  value: compute multipliers
  span: These improvements are called compute multipliers (CMs).
  url: https://www.anthropic.com/news/expanding-safeguards-ai-research
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
coverage: []
---

Anthropic announced on Dec 18, 2026 that, starting with its next Opus model, Claude will block research on pretraining, the first stage of building large language models. The post, by Anthropic co-founder Sam McCandlish, says the block covers work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes, and applies to all users by default. It says blocks will be visible and that users can continue blocked work on an earlier Claude model. Anthropic says it is also limiting, through training, how much each new released model improves at developing pretraining methods, AI architectures and kernels.

Anthropic's own internal research models do not have these limits. The post acknowledges that "people might reasonably object that we're keeping a capability for ourselves." It argues that the company can guard a discovery made by its own models, test what it builds and slow down, and cannot do that when a released model helps someone else.

The stated reasons concern what Anthropic calls compute multipliers, algorithmic improvements that let the same work be done with fewer chips. The post names three main risks if they became easy to find: dangerous models could spread, progress could outpace human control, and China could catch up. It also says that in June the company launched a safeguard that weakened Claude's responses without telling users, and that "triggering the safeguard invisibly was the wrong choice."

CNBC reported criticism from AI industry executives. SpaceX CEO Elon Musk wrote that "the blast radius of these 'safeguards' has been way too large." Hugging Face CEO Clement Delangue called it a very bad decision that makes the world more unsafe by "accelerating concentration of extreme power and capabilities into fewer hands." CNBC notes that Nvidia is in the process of acquiring Hugging Face.
