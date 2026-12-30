---
type: timeline_event
id: 2026-12-28--anthropic-removes-undisclosed-device-check-from-claude-desktop-says-fraud-test-reached-fewer-than-10-percent-of-personal-accounts
date: '2026-12-28'
title: Anthropic Removes Undisclosed Device-Check Code From Claude's Desktop App; Says Fraud Test Ran December 15 to 27 on Fewer Than 10% of Personal Accounts and Code "Was Broader Than the Test Required"
importance: 7
status: confirmed
verification: source-verified
event_date_claim: c1
date_kind: date the version without the code was released (the test ran December 15 to 27)
source_published_date: '2026-12-28'
captured_by: capture-watch
cluster: ai-industry-policy
lane: ai-governance
tags:
- anthropic
- claude
- privacy
- surveillance
- device-fingerprinting
- umber-finch
- reverse-engineering
actors:
- Anthropic
- LiteLoaderCC
- Objective-See
- Symbolic Software
related_events: []
sources:
- title: Removing a fraud prevention test from Claude (Anthropic help center; read December 29, 2026)
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  publisher: Anthropic
  date: '2026-12-28'
  tier: 1
- title: Claude 桌面端设备检查 umber-finch 全流程分析报告 (LiteLoaderCC technical write-up, in Chinese)
  url: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md
  publisher: LiteLoaderCC
  date: '2026-12-25'
  tier: 1
- title: LiteLoaderCC README (English)
  url: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/README.en.md
  publisher: LiteLoaderCC
  date: '2026-12-28'
  tier: 1
- title: 'Umber Finch: Reverse engineering Claude Desktop''s anti-fraud code on macOS'
  url: https://objective-see.org/blog/blog_0x8B.html
  publisher: Objective-See
  date: '2026-12-28'
  tier: 1
- title: An Interactive Capability Map of Umber Finch, Claude's Spyware
  url: https://symbolic.software/blog/2026-12-29-umber-finch/
  publisher: Symbolic Software
  date: '2026-12-29'
  tier: 1
- title: Anthropic removes Claude app system scanner after privacy backlash
  url: https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
  publisher: BleepingComputer
  date: '2026-12-28'
  tier: 2
- title: Anthropic's Osmani apologises for hidden check on Claude users' devices
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  publisher: The Next Web
  date: '2026-12-28'
  tier: 2
- title: Anthropic Pulls Hidden Spyware-Like Module From Claude Desktop After Backlash
  url: https://gizmodo.com/anthropic-pulls-hidden-spyware-module-from-claude-desktop-after-backlash-2000857174
  publisher: Gizmodo
  date: '2026-12-28'
  tier: 2
- title: Anthropic disables hidden Claude Desktop device-inspection test (Tom's Hardware, via Yahoo)
  url: https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html
  publisher: Tom's Hardware
  date: '2026-12-28'
  tier: 2
- title: Anthropic's Hidden Tracking Tool Could Monitor Keyboard Activity (International Business Times, via Yahoo)
  url: https://tech.yahoo.com/ai/claude/articles/anthropics-hidden-tracking-tool-could-142836608.html
  publisher: International Business Times
  date: '2026-12-29'
  tier: 2
- title: Claude Desktop privacy backlash tests Anthropic's safety pitch
  url: https://www.cnbc.com/2026/12/30/anthropic-claude-privacy-backlash.html
  publisher: CNBC
  date: '2026-12-30'
  tier: 2
- title: Updates to our Privacy Policy
  url: https://privacy.anthropic.com/en/articles/10301952-updates-to-our-privacy-policy
  publisher: Anthropic
  date: '2026-12-10'
  tier: 1
claims:
- id: c1
  type: date
  value: Monday
  span: in version 20.3155.2, which was released on Monday.
  url: https://gizmodo.com/anthropic-pulls-hidden-spyware-module-from-claude-desktop-after-backlash-2000857174
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c2
  type: figure
  value: 20.3155.2
  span: in version 20.3155.2, which was released on Monday.
  url: https://gizmodo.com/anthropic-pulls-hidden-spyware-module-from-claude-desktop-after-backlash-2000857174
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c3
  type: date
  value: December 15 to 27
  span: from December 15 to 27 and reached fewer than 10% of Free, Pro, Max and Ultra accounts using the app.
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c4
  type: figure
  value: fewer than 10%
  qualifier: Free, Pro, Max and Ultra accounts
  span: from December 15 to 27 and reached fewer than 10% of Free, Pro, Max and Ultra accounts using the app.
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c5
  type: quote
  value: this code was broader than the test required, and could have allowed for access to data that we did not collect
  span: While our intention was only to gather limited data that would help us prevent abuse, this code was broader than the test required, and could have allowed for access to data that we did not collect.
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c6
  type: quote
  value: was broader than the test required
  span: While our intention was only to gather limited data that would help us prevent abuse, this code was broader than the test required, and could have allowed for access to data that we did not collect.
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c7
  type: attribution
  value: The test didn't run on Team, Enterprise, or API accounts
  span: The test didn't run on Team, Enterprise, or API accounts.
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c8
  type: attribution
  value: concerted efforts to create fake accounts in bulk and resell them
  span: In recent months we observed a spike in account abuse, including concerted efforts to create fake accounts in bulk and resell them to people who've been banned or live in regions we don't support.
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c9
  type: attribution
  value: did not read your chats, documents, or anything you typed
  span: The test did not read your chats, documents, or anything you typed.
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c10
  type: attribution
  value: Machine IDs, hardware serial numbers, and public keys from the computer's security chip (TPM)
  qualifier: hashed
  span: 'Device identifiers: Machine IDs, hardware serial numbers, and public keys from the computer''s security chip (TPM). These were hashed (converted to a scrambled code) on your computer before the report was sent.'
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c11
  type: attribution
  value: The one exception is a public key that our app created, which we hashed before storing it
  span: The one exception is a public key that our app created, which we hashed before storing it.
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c12
  type: attribution
  value: disk encryption status, and antivirus status
  span: 'System and security settings: Operating system version, disk encryption status, and antivirus status.'
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c13
  type: attribution
  value: The details varied by device, but included
  span: 'The details varied by device, but included: Device identifiers: Machine IDs, hardware serial numbers'
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c14
  type: attribution
  value: whether a VPN or proxy was in use
  span: 'Network settings: Connection type, including whether a VPN or proxy was in use.'
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c15
  type: attribution
  value: except in limited circumstances where we're legally required to keep it
  span: We're deleting the data collected during this test, except in limited circumstances where we're legally required to keep it, in accordance with our Privacy Policy.
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c16
  type: attribution
  value: Our iOS and Android apps also included code related to a similar test
  span: Our iOS and Android apps also included code related to a similar test. Those are also turned off and no longer collecting data.
  url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c17
  type: figure
  value: 26 个检查项
  span: JSON 包含： c：64 字符 challenge； v：26 个检查项； u：[1]； g：894 个 base64url 字符（解码 670 字节）。
  url: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c18
  type: figure
  value: 20 个 facts 字段
  span: 21:59:55 的最终 a:2 提交返回 HTTP 204，其中： r：20 个 facts 字段； n：worker 输出（base64url 11,055 字符 → 8,291 字节）；
  url: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c19
  type: date
  value: December 25
  span: On December 25, LiteLoaderCC recorded an exchange with Anthropic’s servers about thirty seconds after signing in to
  url: https://symbolic.software/blog/2026-12-29-umber-finch/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c20
  type: figure
  value: '153'
  span: 内层实际执行了 153 次原生查询，最终生成 136 个字段的报告 JSON。这份报告描述的是离线测试进程（node.exe，部分输入为占位值），不等于真实 Claude 当时上报的内容。
  url: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c21
  type: figure
  value: '136'
  span: 内层实际执行了 153 次原生查询，最终生成 136 个字段的报告 JSON。这份报告描述的是离线测试进程（node.exe，部分输入为占位值），不等于真实 Claude 当时上报的内容。
  url: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c22
  type: attribution
  value: That shows what the code can ask, not what it sent from real users, the developers say
  span: It made 153 queries and produced a report with 136 fields. That shows what the code can ask, not what it sent from real users, the developers say.
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c23
  type: attribution
  value: entirely static
  qualifier: I couldn’t decrypt the payload
  span: is entirely static. Without a grant from Anthropic’s servers, I couldn’t decrypt the payload.
  url: https://objective-see.org/blog/blog_0x8B.html
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c24
  type: figure
  value: 37 fields
  span: Still, we identified 37 fields in the JavaScript alone, without ever decrypting umber-finch.bin.
  url: https://objective-see.org/blog/blog_0x8B.html
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c25
  type: attribution
  value: which of those fields, if any, they actually requested from my Mac
  span: What I’d still love to know is which of those fields, if any, they actually requested from my Mac.
  url: https://objective-see.org/blog/blog_0x8B.html
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c26
  type: quote
  value: Based on what I could verify on macOS, I wouldn’t
  qualifier: spyware in the traditional sense of the word
  span: So, would I classify Umber Finch as spyware in the traditional sense of the word? Based on what I could verify on macOS, I wouldn’t.
  url: https://objective-see.org/blog/blog_0x8B.html
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c27
  type: attribution
  value: Anthropic’s explanation strikes me as quite plausible
  span: So yes, Anthropic’s explanation strikes me as quite plausible.
  url: https://objective-see.org/blog/blog_0x8B.html
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c28
  type: figure
  value: '185'
  qualifier: Windows, macOS and Linux
  span: We disassembled the 680 bytecode functions it runs and traced 185 fields across the Windows, macOS and Linux code paths.
  url: https://symbolic.software/blog/2026-12-29-umber-finch/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c29
  type: quote
  value: Only Anthropic can tell you whether it ran Umber Finch on your computer, which fields it requested and what it kept
  span: Only Anthropic can tell you whether it ran Umber Finch on your computer, which fields it requested and what it kept.
  url: https://symbolic.software/blog/2026-12-29-umber-finch/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c30
  type: quote
  value: spying capabilities
  qualifier: '185'
  span: We found 185 distinct spying capabilities in the Umber Finch program.
  url: https://symbolic.software/blog/2026-12-29-umber-finch/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c31
  type: attribution
  value: It can check whether you’re running Ghidra
  span: It can check whether you’re running Ghidra, a tool you might use to reverse engineer
  url: https://symbolic.software/blog/2026-12-29-umber-finch/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c32
  type: attribution
  value: check your hosts file for entries that could block Anthropic or its telemetry providers
  span: It can also read your battery’s charge cycle count and check your hosts file for entries that could block Anthropic or its telemetry providers.
  url: https://symbolic.software/blog/2026-12-29-umber-finch/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c33
  type: quote
  value: It records neither the characters typed nor the pointer coordinates
  qualifier: five seconds
  span: Four counts over five seconds in Claude’s main window. The listener counts key presses, mouse button presses, movements and wheel events. It records neither the characters typed nor the pointer coordinates.
  url: https://symbolic.software/blog/2026-12-29-umber-finch/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c34
  type: attribution
  value: The handler counts key-down events without recording which keys I pressed
  span: The handler counts key-down events without recording which keys I pressed.
  url: https://objective-see.org/blog/blog_0x8B.html
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c35
  type: attribution
  value: We can’t tell which of these, if any, end up in the worker’s output
  qualifier: keyboard and mouse counts
  span: The worker can receive the keyboard and mouse counts, a random identifier, and an Apple DeviceCheck token. We can’t tell which of these, if any, end up in the worker’s output (sync.n).
  url: https://objective-see.org/blog/blog_0x8B.html
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c36
  type: attribution
  value: Anthropic’s list does not mention that count
  span: The code also counted key presses and mouse events for five seconds, but not which keys. Anthropic’s list does not mention that count.
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c37
  type: attribution
  value: monitor keyboard and mouse activity
  span: undisclosed tracking tool in its Claude desktop application that could remotely inspect users' computer security settings and monitor keyboard and mouse activity.
  url: https://tech.yahoo.com/ai/claude/articles/anthropics-hidden-tracking-tool-could-142836608.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c38
  type: attribution
  value: no evidence of actual keystroke or mouse input recording
  span: The researcher also found keyboard and mouse activity counters, but they saw no evidence of actual keystroke or mouse input recording.
  url: https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c39
  type: attribution
  value: able to collect mouse clicks, keystrokes, internet activity and more
  span: called umber-finch that was able to collect mouse clicks, keystrokes, internet activity and more,”
  url: https://gizmodo.com/anthropic-pulls-hidden-spyware-module-from-claude-desktop-after-backlash-2000857174
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c40
  type: attribution
  value: in broader terms than the developer’s report
  span: also called the module spyware while describing what it collected in broader terms than the developer’s report.
  url: https://gizmodo.com/anthropic-pulls-hidden-spyware-module-from-claude-desktop-after-backlash-2000857174
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c41
  type: attribution
  value: for Windows and macOS
  span: for Windows and macOS after a researcher uncovered an extensive data-collection module called Umber Finch.
  url: https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c42
  type: attribution
  value: evidence of Umber Finch in a previous Linux release
  span: also found evidence of Umber Finch in a previous Linux release of
  url: https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c43
  type: attribution
  value: this hasn't been confirmed
  span: though this hasn't been confirmed by LiteLoaderLLC or Anthropic.
  url: https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c44
  type: attribution
  value: None was found in the Linux build's app.asar either
  span: The official packages no longer include umber-finch.bin, and all related code is gone from app.asar. None was found in the Linux build's app.asar either.
  url: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/README.en.md
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c45
  type: attribution
  value: has removed the umber-finch device-check module on both Windows and macOS
  span: 20.3155.2 has removed the umber-finch device-check module on both Windows and macOS.
  url: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/README.en.md
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c46
  type: attribution
  value: I went back and checked the archive’s contents. Sure enough, the payload was gone
  span: I went back and checked the archive’s contents. Sure enough, the payload was gone.
  url: https://objective-see.org/blog/blog_0x8B.html
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c47
  type: figure
  value: five seconds
  span: Four counts over five seconds in Claude’s main window. The listener counts key presses, mouse button presses, movements and wheel events.
  url: https://symbolic.software/blog/2026-12-29-umber-finch/
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c48
  type: date
  value: December 16
  span: Then on December 16, after five months on the Ultra plan, that account was banned too.
  url: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/README.en.md
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c49
  type: attribution
  value: after five months on the Ultra plan, that account was banned too
  span: Then on December 16, after five months on the Ultra plan, that account was banned too.
  url: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/README.en.md
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c50
  type: attribution
  value: This system fingerprinting check in the Claude apps is something we should have been way more transparent about
  span: “This system fingerprinting check in the Claude apps is something we should have been way more transparent about and the code was broader than it needed to be. That wasn’t okay at all, whatever our reasons were,”
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c51
  type: quote
  value: That wasn’t okay at all, whatever our reasons were
  span: “This system fingerprinting check in the Claude apps is something we should have been way more transparent about and the code was broader than it needed to be. That wasn’t okay at all, whatever our reasons were,”
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c52
  type: quote
  value: Trust. Earned in drips. Lost in buckets
  span: “Trust. Earned in drips. Lost in buckets,” Kurtz wrote. “That’s one big bucket.”
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c53
  type: attribution
  value: Claude is malware. Uninstall it now and switch to alternatives
  span: “Claude is malware. Uninstall it now and switch to alternatives,” Kobeissi wrote on X.
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c54
  type: attribution
  value: Some developers and security leaders are ending their Claude subscriptions, Axios reports
  span: Some developers and security leaders are ending their Claude subscriptions, Axios reports. It does not say how many.
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c55
  type: attribution
  value: Axios was unable to identify a mechanism allowing users to opt out
  span: Axios was unable to identify a mechanism allowing users to opt out.
  url: https://tech.yahoo.com/ai/claude/articles/anthropics-hidden-tracking-tool-could-142836608.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c56
  type: attribution
  value: The page does not say if the test led to any bans
  span: The page does not say if the test led to any bans.
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c57
  type: attribution
  value: no way to find out if their account was in the test
  span: The page also gives users no way to find out if their account was in the test.
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c58
  type: date
  value: July
  qualifier: hidden tracking code
  span: It gave a similar reason in July, when it removed hidden tracking code from
  url: https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c59
  type: attribution
  value: did not say whether it had notified users in advance, whether they could opt out while continuing to use the app, or whether it had changed its review process after July
  span: Anthropic's notice did not say whether it had notified users in advance, whether they could opt out while continuing to use the app, or whether it had changed its review process after July.
  url: https://www.cnbc.com/2026/12/30/anthropic-claude-privacy-backlash.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c60
  type: attribution
  value: suggested an independent audit to verify what the test collected
  span: who suggested an independent audit to verify what the test collected.
  url: https://www.cnbc.com/2026/12/30/anthropic-claude-privacy-backlash.html
  read: fetched
  source_kind: secondary
  outcome: verified
  checked: '2026-12-29'
- id: c61
  type: date
  value: December 10
  span: Summary of changes to our Privacy Policy, effective December 10, 2026
  url: https://privacy.anthropic.com/en/articles/10301952-updates-to-our-privacy-policy
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
- id: c62
  type: quote
  value: added detail on how Claude can act on your behalf and how we help keep our services safe
  span: We’ve added detail on how Claude can act on your behalf and how we help keep our services safe.
  url: https://privacy.anthropic.com/en/articles/10301952-updates-to-our-privacy-policy
  read: fetched
  source_kind: primary
  outcome: verified
  checked: '2026-12-29'
coverage: []
---

Anthropic removed a device check known as Umber Finch from Claude's desktop app in version 20.3155.2, released on Monday, the date of this entry, after outside developers found it. In a help-center notice the company said a fraud-prevention test ran in the app from December 15 to 27 and reached fewer than 10% of Free, Pro, Max and Ultra accounts using it. It said "this code was broader than the test required, and could have allowed for access to data that we did not collect."

**What Anthropic says it collected.** These are the company's claims. It says the details varied by device but included machine IDs, hardware serial numbers and security-chip keys, which it says were hashed on the user's computer, except for a key the app created, which it says it hashed before storing. It also lists disk encryption and antivirus status, and whether a VPN or proxy was in use. It says the test did not read chats, documents, or anything users typed, and never ran on Team, Enterprise or API accounts. It says the aim was to identify people creating fake accounts in bulk to resell. It says it is deleting the data, except where legally required to keep it. It says its iOS and Android apps also had code related to a similar test, now turned off.

**What was observed running.** LiteLoaderCC, an unofficial plugin project, recorded one live exchange on Windows, on December 25. Anthropic's server named 26 check items, and the app sent back 20 fields directly plus an encrypted block the developer could not read. The developer then ran the decrypted program offline, where it made 153 system queries and produced a report with 136 fields. The developers say that shows what the code can ask, not what it sent from real users. The developer's own Ultra-plan account was banned on December 16, before the tool was built, according to the project's README.

**What the code could do.** Objective-See's analysis of the macOS version was entirely static and could not decrypt the payload. It counted 37 fields in the readable code. Symbolic Software analyzed the program LiteLoaderCC recovered and traced 185 fields across Windows, macOS and Linux code paths. It says the code can check whether the user is running Ghidra, a reverse-engineering tool, and check the hosts file for entries that could block Anthropic. "Only Anthropic can tell you whether it ran Umber Finch on your computer, which fields it requested and what it kept," it wrote.

**Where accounts differ.**
- *Keyboard and mouse.* Symbolic Software says the code counts key presses and mouse events for five seconds: "It records neither the characters typed nor the pointer coordinates." Objective-See also found that the handler counts key presses without recording which keys, and could not tell whether the counts end up in the report. The Next Web noted that Anthropic's list does not mention that count. International Business Times wrote that the tool could monitor keyboard and mouse activity. BleepingComputer reported that the researcher saw no evidence of actual keystroke recording. Gizmodo reported that one critic said it was able to collect keystrokes, and noted that this was broader than the developer's report.
- *Platforms.* BleepingComputer named Windows and macOS. Tom's Hardware reported a claim of evidence in an earlier Linux release and said it had not been confirmed. LiteLoaderCC says it found none in the Linux build it checked. Symbolic Software found Linux code paths in the program.
- *Is it spyware?* Symbolic Software calls the fields "spying capabilities" and its headline calls the program spyware. On whether it was spyware in the traditional sense, Objective-See's author wrote: "Based on what I could verify on macOS, I wouldn't." He called Anthropic's explanation quite plausible.

**Reaction.** An Anthropic engineer apologized on X, writing: "That wasn't okay at all, whatever our reasons were." The Next Web reported that CrowdStrike chief executive George Kurtz wrote, "Trust. Earned in drips. Lost in buckets," that Symbolic Software director Nadim Kobeissi called Claude malware and urged people to uninstall it, and that, according to Axios, some developers and security leaders were ending their subscriptions. International Business Times reported that Axios could not identify a way for users to opt out. In July, Anthropic removed hidden tracking code from its coding tool, giving a similar reason.

**Notice to users.** CNBC reported that Anthropic's notice did not say whether it had notified users in advance, whether they could opt out while continuing to use the app, or whether it had changed its review process after July. Anthropic's summary of privacy policy changes effective December 10, before the test began, says the company "added detail on how Claude can act on your behalf and how we help keep our services safe." CNBC reported that one security consultant suggested an independent audit to verify what the test collected.

**Not established here:** which accounts were checked, what each one sent, what Anthropic kept, and whether the data has been deleted. The Next Web noted that Anthropic's page does not say if the test led to any bans and gives users no way to find out if their account was in it. Checks by LiteLoaderCC and Objective-See found the code gone from version 20.3155.2. That covers the app, not the data on Anthropic's servers.
