---
id: anthropic-claude-desktop-umber-finch-device-check-removed
title: "Anthropic Removes Undisclosed Device Check From Claude Desktop After User Backlash"
date: 2026-12-28
category: safety
significance: notable
confidence: high
sources:
  - url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
    title: "Removing a fraud prevention test from Claude"
    type: official
    publisher: Anthropic
    date: 2026-12-29
    accessed: 2026-12-31
    archive_url: https://web.archive.org/web/20261231081003/https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  - url: https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner
    title: "Anthropic removes Claude feature that silently scanned your devices"
    type: secondary_reporting
    publisher: The Verge
    date: 2026-12-29
    accessed: 2026-12-31
actors:
  - id: anthropic
    role: subject
regions: [US]
tags: [privacy, telemetry, device-fingerprinting, account-abuse, transparency, developer-trust]
threads: []
related: [anthropic-fable-covert-capability-degradation, anthropic-claude-pretraining-research-blocks]
state: published
revision:
  created: 2026-12-31
  last_reviewed: 2026-12-31
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

In late December 2026, Anthropic removed a device check from its Claude Desktop app after outside developers found the undisclosed module, which it called a "fraud prevention test," and users described it as spyware.
In a Help Center article, Anthropic said the test ran from December 15 to 27 on fewer than 10% of Free, Pro, Max and Ultra accounts using the desktop app, collected hashed hardware identifiers and details of each computer's security and network settings, and did not read chats, documents or typed text.
The company said the code "was broader than the test required, and could have allowed for access to data that we did not collect," that it was deleting the collected data, and that its iOS and Android apps had included code for a similar test, which was also turned off.

## What Happened

The module, known as "Umber Finch" from the name of a file it left on users' computers, was found by developers outside the company.
The Verge reported that a Chinese developer, WildVariable, found that it "performed 153 native system queries about his PC and generated a report containing 136 data fields," including hardware specifications, security software and, according to The Verge, "even user activity."
Reports of the module spread on December 27 and 28, and critics described it as spyware.

Anthropic's Help Center article, "Removing a fraud prevention test from Claude," was last updated at 00:52 UTC on December 29, which was still December 28 in California.
The article said the company had observed "a spike in account abuse, including concerted efforts to create fake accounts in bulk and resell them to people who've been banned or live in regions we don't support," and had run the test in December to identify the accounts behind that activity.
It said the test never ran on Team or Enterprise plans, API accounts, Claude Code in the terminal, third-party installations or Claude for Government, but that personal accounts used on work devices may have been included.

The article listed what the test collected, which "varied by device."
Device identifiers (machine IDs, hardware serial numbers and public keys from the computer's TPM security chip) were hashed on the user's computer before being sent.
The test also reported processor, memory, graphics card and disk models; operating system version, disk encryption status and antivirus status; connection type, "including whether a VPN or proxy was in use"; time zone, language and country; whether the computer was accessed remotely or managed by an employer or school; and "whether certain tools were present, such as ones used to disguise a device."
Anthropic said the presence of the Umber Finch file did not mean data had been collected, because Claude Desktop created the file when it asked Anthropic's servers for permission to run the check.

Anthropic said the test had been turned off for all users and that updating the app removes the inactive code, naming version 20.3155.2 as the fix on the default "stable" release channel.
It said it was deleting the collected data "except in limited circumstances where we're legally required to keep it."
The article added: "Preventing fraud is important, but with this test we added code to our app that led to confusion about what data we were collecting, and why. While our intention was only to gather limited data that would help us prevent abuse, this code was broader than the test required, and could have allowed for access to data that we did not collect. We will find ways to be more transparent with users when conducting similar tests in the future."

## Why It Matters

In this episode a frontier AI company collected device and network information through its consumer desktop app without notice to users, and outside developers found the collection before the company disclosed it.
It also shows the trade-off between account-abuse controls and user privacy: the data Anthropic listed, such as VPN use, remote access and tools used to disguise a device, is the kind used to detect resold accounts and access from unsupported regions, and it is also information users often consider sensitive.
It follows the covert capability degradation for frontier AI research requests that Anthropic disclosed and reversed in June 2026, another case in which users learned after the fact of a change to how Claude behaved toward them.

Several points are not settled by Anthropic's article.
It does not say how many accounts were included, when the mobile test began, or what additional data the code "could have allowed for access to."
The Verge's description of the module collecting "user activity" is not reconciled with Anthropic's statement that it did not read chats, documents or typed text.
Whether privacy regulators will examine the test, and whether Anthropic will publish a policy for future tests of this kind, was unknown as of December 31, 2026.
