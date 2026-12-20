---
id: anthropic-openai-meta-russian-deceptive-recruitment-report
title: "Anthropic, OpenAI and Meta Jointly Expose a Moscow Software Firm Using AI to Recruit Foreign Men for Russia's War"
date: 2026-12-15
category: safety
significance: notable
confidence: high
sources:
  - url: https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia
    title: "Disrupting a deceptive recruitment operation"
    type: primary_document
    publisher: Anthropic
    date: 2026-12-15
    accessed: 2026-12-20
    archive_url: https://web.archive.org/web/20261215171848/https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia
  - url: https://www.reuters.com/technology/russian-firm-used-ai-lure-foreign-men-fight-ukraine-ai-companies-say-2026-12-15/
    title: "Russian firm used AI to lure foreign men to fight in Ukraine, AI companies say"
    type: secondary_reporting
    publisher: Reuters
    date: 2026-12-15
    accessed: 2026-12-20
  - url: https://www.nytimes.com/2026/12/15/us/politics/russia-ukraine-war-ai-recruitment-foreign-soldiers.html
    title: "How Russian Operators Use A.I. to Lure Foreigners Into War"
    type: secondary_reporting
    publisher: The New York Times
    date: 2026-12-15
    accessed: 2026-12-20
  - url: https://www.semafor.com/article/12/15/2026/anthropic-openai-and-meta-reveal-russian-recruiting-operation
    title: "Anthropic, OpenAI, and Meta reveal Russian recruiting operation"
    type: secondary_reporting
    publisher: Semafor
    date: 2026-12-15
    accessed: 2026-12-20
actors:
  - id: anthropic
    role: author
  - id: openai
    role: participant
  - id: meta
    role: participant
  - id: skala-technologies
    role: target
  - id: russian-government
    role: context
regions: [US, RU]
tags: [threat-intelligence, attribution, human-trafficking, russia-ukraine-war, platform-abuse, industry-collaboration]
threads: []
related: [anthropic-threat-report-seven-chinese-labs-distillation]
state: published
revision:
  created: 2026-12-20
  last_reviewed: 2026-12-20
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 15, 2026, Anthropic, OpenAI and Meta published coordinated reports on an operation that used their services to recruit foreign nationals for the Russian Armed Forces under false offers of noncombat work.
Anthropic's report, which includes a section contributed by Meta, attributes the operation to Skala Technologies LLC, a software company registered in Moscow, and says at least 12 Claude accounts were used to run its tracking software, recruiter scripts, travel planning and payroll.
Anthropic's records show about 190 people entering the recruitment pipeline in September 2026, at least 15 recorded as arriving in Russia and one recorded as having enlisted.
Skala Technologies told Reuters it does not engage in recruitment.

## What Happened

Anthropic said its automated systems flagged an account for violating its usage policy in September 2026; the account had been active for about three and a half months.
Its Threat Intelligence team then found that the account was one of at least 12 used by a team of at least 52 people working for a Moscow software company that, according to the report, served as a front for recruitment.
The operation targeted economically vulnerable job seekers in countries such as Zimbabwe, the Democratic Republic of Congo and Ecuador, offering work as drivers, plumbers and technicians with a one-time payment of around $15,000 and a monthly salary of around $2,500.
Anthropic wrote that, based on the records it reviewed, the operation never intended to pay the one-time payment in full and that recruits "were meant to be enlisted as frontline soldiers when they arrived in Russia."

According to the report, the operators used Claude as the operation's "back office": to build and maintain a system tracking each recruit from first contact to arrival in Russia, to draft the scripts recruiters used, to plan indirect travel routes that obscured the destination, and to produce payroll sheets and staff performance dashboards.
They also had Claude build a mobile app that tracked recruits' locations, gave the operators access to call logs and text messages, and had recruits sign over access to a Russian bank account to be opened in their name on arrival; recruits were told to install the operation's OneClickVisa app from outside the Google Play Store.
The report says the operation ran paid ads on Facebook and Instagram in at least nine countries, and Meta's section says the actors used Facebook, Instagram, Threads and WhatsApp while posing as job recruiters, visa and relocation agencies, and private employers.
Of the roughly 190 people who entered the pipeline in September 2026, at least 61 were processed for visas.

The report says the operation was in frequent contact with a Russian military commissariat and the FSB border service, mostly through paperwork for vetting and border entry, but found "no evidence that either government entity directs or finances the company."
Registration records cited in the report show the OneClickVisa domain was registered on January 18, 2026, about six months before Skala Technologies was incorporated on July 23, 2026.
All three companies banned or suspended the accounts involved.
Anthropic said it had built new detection methods from the investigation, introduced a dedicated policy, detection and review process for deceptive recruitment, and shared the findings with the investigative organization INPACT and with human rights organizations.

OpenAI published a separate report.
Reuters reported that the companies put the number of targeted countries at as many as 20, that OpenAI counted more than 60 platforms used by the operation and about 70 claimed recruits since 2025, and that OpenAI called it "the most technically complex cross-platform set-up by a deceptive operation we've seen to date."
Ben Nimmo of OpenAI's Intelligence and Investigations team told Reuters: "This operation was trying to scam people into risking their lives."
Skala Technologies said in an email to Reuters that it is a commercial software developer and does not "engage in recruitment activities, mercenary operations, or deceptive campaigns."
The New York Times and Semafor also reported on the disclosure the same day.

## Why It Matters

Anthropic's September attribution of distillation campaigns to Chinese labs and OpenAI's report on a Moonshot extraction campaign were each published by one company about misuse of its own models.
This disclosure was coordinated across three companies, with Meta writing part of Anthropic's report, because no single service saw the whole operation: Anthropic said that, viewed one prompt at a time, most of the activity on Claude "would have seemed routine for a small software company."
The case documents AI models used for the administrative work of recruiting foreign nationals for Russia's war, a practice that Amnesty International, as cited in the report, has said amounts to human trafficking.

Several things remain unverified.
Anthropic said it could not independently confirm whether two letters attributed to Russian military recruitment bodies were genuine, and the companies' recruit figures measure different things: OpenAI's about 70 claimed recruits since 2025, and Anthropic's pipeline records for September 2026.
Whether governments in the targeted countries, or the human rights organizations Anthropic briefed, act on the findings is not yet known.
