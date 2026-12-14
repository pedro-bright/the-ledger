---
id: uk-aisi-technical-best-practices-frontier-ai
title: "UK AI Security Institute Publishes First Draft Best Practices for Frontier AI Developers' Internal Work"
date: 2026-12-10
category: safety
significance: notable
confidence: high
sources:
  - url: https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices
    title: "Towards safer frontier AI development: our first technical best practices"
    type: primary_document
    publisher: UK AI Security Institute
    date: 2026-12-10
    accessed: 2026-12-14
    archive_url: https://web.archive.org/web/20261211153232/https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices
  - url: https://www.gov.uk/government/news/uk-drives-global-conversation-on-ai-safety-as-aisi-sets-out-best-practice
    title: "UK drives global conversation on AI safety as AISI sets out best practice"
    type: official
    publisher: GOV.UK
    date: 2026-12-10
    accessed: 2026-12-14
    archive_url: https://web.archive.org/web/20261211050114/https://www.gov.uk/government/news/uk-drives-global-conversation-on-ai-safety-as-aisi-sets-out-best-practice
  - url: https://www.reuters.com/world/britain-publishes-draft-ai-safety-standards-before-g20-talks-2026-12-10/
    title: "Britain publishes draft AI safety standards before G20 talks"
    type: secondary_reporting
    publisher: Reuters
    date: 2026-12-10
    accessed: 2026-12-14
actors:
  - id: uk-aisi
    role: author
  - id: uk-government
    role: associated-government
  - id: anthropic
    role: participant
  - id: google-deepmind
    role: participant
  - id: meta
    role: participant
  - id: openai
    role: participant
  - id: metr
    role: participant
regions: [UK]
tags: [ai-safety-standards, internal-deployment, ai-monitoring, ai-rd-automation, risk-documentation, voluntary-commitments]
threads: [frontier-safety-policies]
related: [openai-perplexity-common-limits-proposal, anthropic-pretraining-loss-curve-pacing-reply, openai-first-embedded-assessments-four-assessors, uk-aisi-unsanctioned-agent-cyber-testing, uk-dwp-cyberattack-ai-enabled]
state: published
revision:
  created: 2026-12-14
  last_reviewed: 2026-12-14
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 10, 2026, the UK AI Security Institute (AISI) published version 1.0 of three voluntary "technical best practices" for companies developing frontier AI.
They cover monitoring of AI systems used inside the developer, transparency about how far AI is automating AI research, and risk documentation before high-stakes activities such as large training runs.
AISI released them as documents for discussion, and the government said they are not binding and create no new legal obligations.
Anthropic, Google DeepMind, Meta, OpenAI, METR and Guidelight AI Standards gave input on earlier drafts, which AISI said does not imply endorsement.

## What Happened

AISI, a research organization within the Cabinet Office, published the drafts days before the G20 summit in Miami.
It said they were a first step toward the Prime Minister's commitment at the UN General Assembly to work on principles and standards for the most capable AI systems, and that they were designed to support existing commitments such as the White House Accord on Super Intelligence.
Reuters reported that the publication was designed to strengthen Prime Minister Andy Burnham's hand at the G20 meeting.
AI Minister Kanishka Narayan said: "The UK does not have a monopoly on wisdom in this area, but as home to deep AI expertise and as an honest broker, we do want to offer our services to humbly help drive this conversation forward."

The monitoring document, the longest of the three at 54 pages, asks developers to support one central claim with evidence: that "unsanctioned AI activity would be detected and the organisation would intervene before severe harm occurs, with very high probability, even if AI systems were to take steps to avoid detection."
It breaks that claim into nine supporting claims, including that AI systems are very unlikely to disable or circumvent monitoring and that outside parties verify the evidence.
It covers training, evaluation and internal deployment, and leaves external deployment to future work.
AISI wrote that effective monitoring of frontier systems "remains an open problem" and that following every practice in the document "may well not be sufficient."

The AI research automation document asks developers to report to their home governments on how fast capabilities are improving, how much automation contributes to that speed, and how far human researchers remain involved.
The reporting to governments would be reviewed and updated at least every two weeks, and public updates would appear at least monthly.
Public reports would include a headline capability assessment for frontier models, including those deployed only internally, and their final pre-training loss.
Other requested measures include how computing capacity is split between capabilities and safety research, and the percentage of research findings behind a training run that human researchers understand and have independently verified.
The document does not say what degree of automation or speed of progress is acceptable.

The risk documentation document says high-stakes internal activities should go ahead only after their remaining risk has been assessed, independently reviewed and accepted by a named senior employee with authority to refuse.
For higher risk tiers, which each developer would define, it adds advisory external review, disclosure to the board before the activity starts, and publication of redacted risk documentation.
Activities would be paused if new information materially undermined the assessment, and home governments would be told of such a pause within 48 hours.
The document leaves the level of acceptable risk to the developer.

AISI said following the practices "would not on its own be enough to manage the risks from frontier AI development and would not certify a developer as safe."
It invited comments over the coming months.

## Why It Matters

The drafts address the period before a model is released, when it is being trained, tested and used inside the company that built it.
AISI's reasoning is that many developers have frameworks committing them to assess risk before public deployment, while decisions to start a large training run or a new internal deployment "are not consistently documented or independently reviewed."
The drafts give developers, governments and outside evaluators a published government text against which that internal conduct can be compared.

The request for regular public reporting of pre-training loss also enters a live argument among the labs.
OpenAI proposed in November 2026 that frontier developers adopt common limits based partly on this kind of measurement, and Anthropic published its own loss curve in reply on December 4.
AISI's draft asks for the figure alongside capability scores and compute data, and allows developers to substitute other measures if they explain why.

The practices have no enforcement mechanism, and none of the sources reviewed for this entry records a developer committing to follow them.
Much of the reporting they describe would go to a developer's "home governments," which for Anthropic, Meta and OpenAI means the United States, so their effect depends partly on whether Washington wants to receive it.
Whether the G20 takes up the drafts, and how far they change after consultation, was not known when this entry was written.
