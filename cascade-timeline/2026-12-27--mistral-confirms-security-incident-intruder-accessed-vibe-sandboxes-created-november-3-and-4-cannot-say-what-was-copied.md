---
type: timeline_event
id: 2026-12-27--mistral-confirms-security-incident-intruder-accessed-vibe-sandboxes-created-november-3-and-4-cannot-say-what-was-copied
date: '2026-12-27'
title: 'Mistral Confirms Security Incident: Unidentified Intruder Accessed Vibe Sandboxes Created November 3 and 4; Company Says It Cannot Confirm What Was Copied'
importance: 6
status: confirmed
verification: source-verified
event_date_claim: c1
date_kind: date Mistral confirmed the incident to AFP (customer email December 24; affected sandboxes created November 3 and 4)
source_published_date: '2026-12-28'
captured_by: capture-watch
cluster: ai-cyber-capability
lane: ai-governance
tags:
- mistral
- cybersecurity
- data-breach
- ai-security
- france
actors:
- Mistral AI
related_events: []
sources:
- title: '"Incident de sécurité" en novembre chez Mistral, qui a depuis renforcé sa plateforme (AFP, via La Libre)'
  url: https://www.lalibre.be/dernieres-depeches/2026/12/27/incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme-RZYPTXRLSBCMHHQGRK4VVK7GBQ/
  publisher: Agence France-Presse
  date: '2026-12-27'
  tier: 2
- title: Mistral AI discloses breach, asks users to rotate credentials
  url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  publisher: BleepingComputer
  date: '2026-12-28'
  tier: 2
- title: Mistral AI Discloses Security Breach Affecting Vibe Users
  url: https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/
  publisher: SecurityWeek
  date: '2026-12-28'
  tier: 2
- title: Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved
  url: https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
  publisher: The Hacker News
  date: '2026-12-28'
  tier: 2
- title: Mistral AI warns some Vibe users of an intrusion in early November
  url: https://www.actuia.com/en/news/mistral-ai-warns-some-vibe-users-of-an-intrusion-in-early-november/
  publisher: ActuIA
  date: '2026-12-27'
  tier: 2
- title: Google says hacker stole code of two Gemini AI models in data breach (Reuters, via The Spokesman-Review)
  url: https://www.spokesman.com/stories/2026/dec/29/google-says-hacker-stole-code-of-two-gemini-ai-mod/
  publisher: Reuters
  date: '2026-12-29'
  tier: 2
claims:
- id: c1
  type: date
  value: Sunday
  span: Mistral started notifying affected customers on December 24 and confirmed the incident to AFP on Sunday.
  url: https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c2
  type: quote
  value: unauthorized access by an unidentified third party to a limited number of Vibe sandboxes created on 3 and 4 November 2026
  span: '"Our investigation has just confirmed unauthorized access by an unidentified third party to a limited number of Vibe sandboxes created on 3 and 4 November 2026.'
  url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c3
  type: quote
  value: We cannot confirm precisely which data was present in each sandbox or what was actually copied
  span: '"We cannot confirm precisely which data was present in each sandbox or what was actually copied.'
  url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c4
  type: date
  value: December 24
  qualifier: revoke or rotate any secrets or credentials
  span: Mistral began emailing affected customers on December 24, urging them to revoke or rotate any secrets or credentials that may have been stored in their temporary Vibe environments.
  url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c5
  type: attribution
  value: your source code (GitHub repositories), files uploaded to Vibe, the content and history of your Vibe sessions
  span: Depending on your usage, tasks and configurations, this may include your source code (GitHub repositories), files uploaded to Vibe, the content and history of your Vibe sessions, including the information they contain.
  url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c6
  type: quote
  value: a very minor part of our infrastructure
  span: '"Mistral responded to a security incident affecting Vibe sandboxes used by Vibe Code and Vibe Work - a very minor part of our infrastructure.'
  url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c7
  type: attribution
  value: 'The unauthorized third-party access was contained within hours: stolen credentials were revoked and all affected sandbox environments decommissioned'
  span: 'The unauthorized third-party access was contained within hours: stolen credentials were revoked and all affected sandbox environments decommissioned," the spokesperson said.'
  url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c8
  type: attribution
  value: An independent investigation was conducted with the relevant authorities
  span: An independent investigation was conducted with the relevant authorities, and we have taken the necessary measures to secure and strengthen our platform."
  url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c9
  type: attribution
  value: did not identify the systems they belonged to
  span: It described the credentials as "system credentials," in comments carried in an AFP report, translated from French, and did not identify the systems they belonged to.
  url: https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c10
  type: attribution
  value: The customer's email does not mention stolen credentials
  span: The customer's email does not mention stolen credentials, stating only that the company revoked access that was unauthorized.
  url: https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c11
  type: attribution
  value: The company has not published an advisory
  span: The company has not published an advisory. Nothing about the incident appeared on its security advisories page or in its trust center updates as of Monday.
  url: https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c12
  type: attribution
  value: has not said when it discovered the intrusion, how the intruder got in, how many customers are affected
  span: The company has not said when it discovered the intrusion, how the intruder got in, how many customers are affected, or whether any customer secret or GitHub token was among what the intruder could reach.
  url: https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c13
  type: attribution
  value: Mistral has not issued a public statement on the matter
  span: Mistral has not issued a public statement on the matter.
  url: https://www.actuia.com/en/news/mistral-ai-warns-some-vibe-users-of-an-intrusion-in-early-november/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c14
  type: attribution
  value: No link has been established between the Mistral case and that series
  span: No link has been established between the Mistral case and that series.
  url: https://www.actuia.com/en/news/mistral-ai-warns-some-vibe-users-of-an-intrusion-in-early-november/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c15
  type: attribution
  value: affected its testing environments
  span: He noted that Google’s disclosure came two days after French AI company Mistral said it suffered a “security incident” that affected its testing environments.
  url: https://www.spokesman.com/stories/2026/dec/29/google-says-hacker-stole-code-of-two-gemini-ai-mod/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c16
  type: attribution
  value: did not disclose when the incident happened or provide details of what was compromised
  span: Mistral did not disclose when the incident happened or provide details of what was compromised.
  url: https://www.spokesman.com/stories/2026/dec/29/google-says-hacker-stole-code-of-two-gemini-ai-mod/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c17
  type: attribution
  value: Reuters could not determine whether the incidents at Mistral and Google were related
  span: Reuters could not determine whether the incidents at Mistral and Google were related.
  url: https://www.spokesman.com/stories/2026/dec/29/google-says-hacker-stole-code-of-two-gemini-ai-mod/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c18
  type: date
  value: May
  qualifier: compromised a codebase management system
  span: In May, the AI firm also confirmed that threat actors compromised a codebase management system
  url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c19
  type: date
  value: 4 November 2026
  span: unauthorized access by an unidentified third party to a limited number of Vibe sandboxes created on 3 and 4 November 2026.
  url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c20
  type: date
  value: November 3 and 4
  span: Only sandboxes created on November 3 and 4 and active during the attack could be reached, and nothing shared with Vibe after November 4 is affected.
  url: https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c21
  type: date
  value: novembre
  span: La société française d'intelligence artificielle (IA) Mistral a indiqué dimanche qu'elle avait été victime en novembre d'un "incident de sécurité"
  url: https://www.lalibre.be/dernieres-depeches/2026/12/27/incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme-RZYPTXRLSBCMHHQGRK4VVK7GBQ/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c22
  type: date
  value: 3 et 4 novembre
  span: Un "nombre limité" de "sandboxes" créées les 3 et 4 novembre a été touché et "seules les sandboxes actives pendant l'attaque ont pu être atteintes", est-il souligné.
  url: https://www.lalibre.be/dernieres-depeches/2026/12/27/incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme-RZYPTXRLSBCMHHQGRK4VVK7GBQ/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c23
  type: attribution
  value: a run of incidents at platforms for AI developers
  span: The intrusion came during a run of incidents at platforms for AI developers, which the cybersecurity company Wiz has named “Black October”.
  url: https://www.actuia.com/en/news/mistral-ai-warns-some-vibe-users-of-an-intrusion-in-early-november/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
coverage: []
---

French AI company Mistral told AFP on Sunday, the date of this entry, that it had a "security incident" in November. In an email to affected customers that began going out on December 24, the company said its investigation had confirmed "unauthorized access by an unidentified third party to a limited number of Vibe sandboxes created on 3 and 4 November 2026." Vibe is Mistral's assistant, and the sandboxes are temporary cloud workspaces where it runs tasks for users. Mistral told customers: "We cannot confirm precisely which data was present in each sandbox or what was actually copied." It said this may include source code from GitHub repositories, uploaded files, and the content and history of Vibe sessions, and urged them to revoke or rotate any secrets stored there.

**What Mistral says.** A spokesperson told BleepingComputer that the sandboxes are "a very minor part of our infrastructure," that the access was contained within hours, that stolen credentials were revoked and all affected sandboxes decommissioned, and that an independent investigation was conducted with the relevant authorities. These are the company's statements. The Hacker News reported that Mistral did not identify the systems the stolen credentials belonged to, and that the customer email does not mention stolen credentials.

**No public statement by Mistral was found.** The Hacker News reported that the company has not published an advisory, and ActuIA that it has not issued a public statement. This entry relies on the email and the spokesperson's remarks as quoted by news outlets.

**Accounts of the date and place differ.** Reuters reported that the incident affected Mistral's testing environments and that Mistral did not disclose when it happened. The quoted email does give dates: only sandboxes created on November 3 and 4 and active during the attack could be reached. Those sandboxes were used for customers' tasks.

**Not established here:** when Mistral discovered the intrusion, how the intruder got in, and how many customers are affected. ActuIA reported that no link has been established with a run of incidents at other platforms for AI developers. Reuters could not determine whether the Mistral and Google incidents were related. Mistral also confirmed a separate compromise of a codebase management system in May.
