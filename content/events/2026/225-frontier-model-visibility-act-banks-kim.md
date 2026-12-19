---
id: frontier-model-visibility-act-banks-kim
title: "Senators Banks and Kim Introduce Frontier Model Visibility Act, Giving Commerce Reporting, Examination and 30-Day Halt Powers Over Large Closed-Model Developers"
date: 2026-12-14
category: policy
significance: notable
confidence: high
sources:
  - url: https://www.kim.senate.gov/press_release/senators-kim-and-banks-introduce-bill-to-improve-visibility-into-frontier-models/
    title: "Senators Kim and Banks Introduce Bill to Improve Visibility into Frontier Models"
    type: official
    publisher: Office of Sen. Andy Kim
    date: 2026-12-14
    accessed: 2026-12-19
    archive_url: https://web.archive.org/web/20261215102653/https://www.kim.senate.gov/press_release/senators-kim-and-banks-introduce-bill-to-improve-visibility-into-frontier-models/
  - url: https://www.banks.senate.gov/news/press-releases/sen-banks-kim-introduce-bill-to-improve-visibility-into-frontier-models/
    title: "Sen. Banks, Kim Introduce Bill to Improve Visibility into Frontier Models"
    type: official
    publisher: Office of Sen. Jim Banks
    date: 2026-12-14
    accessed: 2026-12-19
    archive_url: https://web.archive.org/web/20261215105311/https://www.banks.senate.gov/news/press-releases/sen-banks-kim-introduce-bill-to-improve-visibility-into-frontier-models/
  - url: https://www.semafor.com/article/12/14/2026/bipartisan-proposal-could-block-ai-models
    title: "Exclusive: Bipartisan proposal could block AI models"
    type: secondary_reporting
    publisher: Semafor
    date: 2026-12-14
    accessed: 2026-12-19
actors:
  - id: jim-banks
    role: legislator
  - id: andy-kim
    role: legislator
  - id: us-congress
    role: subject
  - id: us-commerce
    role: related-body
regions: [US]
tags: [legislation, congress, frontier-models, incident-reporting, national-security, open-weight-models]
threads: [ai-governance-evolution, frontier-safety-policies]
related: [trace-act-open-model-registration-bill]
state: published
revision:
  created: 2026-12-19
  last_reviewed: 2026-12-19
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 14, 2026, Senators Jim Banks (R-Ind.) and Andy Kim (D-N.J.) announced the Frontier Model Visibility Act, a bill that would require the largest developers of closed frontier AI models to report national security information to the Department of Commerce at least quarterly and to notify it within 72 hours of acute risks.
The bill would let Commerce examine developers' records, systems and evaluations, and issue temporary cease-and-desist orders of up to 30 days when a specific act or practice creates an "imminent or substantial" national security risk.
It states that Commerce gains no authority to regulate open-weight models.

## What Happened

Semafor reported the proposal at 07:59 UTC on December 14, from details shared with the outlet before release, under the headline "Bipartisan proposal could block AI models."
Both senators' offices posted releases the same day; Kim's said the bill had been introduced, while Banks's said the two senators "will introduce" it.
The bill text linked from both releases is a Senate Legislative Counsel draft dated December 9, 2026, with Banks as lead sponsor, Kim as the original cosponsor, and the bill number and committee left blank.

The bill covers developers under US jurisdiction whose models Commerce determines to be "at or near the frontier of performance" or to present a covered national security risk, and that either had at least $500 million in annual gross revenue or spent at least $1 billion in the preceding year on developing, training or evaluating models, counting parent companies and affiliates.
Commerce could also designate a smaller developer whose models have comparable capabilities or risks, subject to review in the federal district court in Washington, D.C.
Covered developers would submit information on cybersecurity, insider threats, theft or attempted compromise of model weights, risk management and model evaluations, under rules Commerce would have 180 days to write.
The 72-hour notice requirement applies to material events involving a covered national security risk.
The bill's illustrative examples include theft of model weights, access to weights by a foreign person, a model that "circumvents, evades, or attempts to disable" a developer's safeguards or monitoring, and a model modifying training code, data or weights "with limited prior review, approval, or human oversight."

Commerce could conduct examinations of a covered developer, and where it determines in writing that a developer presents a substantial or imminent risk, it could place staff or outside experts with continuing access to records, personnel and facilities for renewable periods of up to 180 days.
A cease-and-desist order must include written findings, can be renewed in 30-day periods, and cannot stay in force beyond 120 days unless Commerce has sued for an injunction in that court.
Civil penalties would be capped at $5 million per violation, or, for knowing and willful violations, the greater of $5 million or 1% of the developer's model-development spending over the prior 12 months.
The bill also adds whistleblower protections for employees and contractors who report risks to Commerce, requires Commerce to alert the chairs and ranking members of 13 congressional committees within 48 hours of an acute risk notification, and requires annual reports to Congress for five years.

Banks said: "America cannot afford to let the most powerful models become a black box to the federal government."
Kim said: "AI is moving fast – we cannot protect against its risks if we can't see them."
Banks's release listed endorsements from the America First Policy Institute, American Compass, the Foundation for American Innovation, the Institute for Progress, Encode AI and others.

## Why It Matters

The bill pairs a Republican and a Democratic senator on a proposal for mandatory federal reporting by frontier developers, combined with a power to halt specific development or deployment activity for a limited period.
Earlier 2026 federal bills in the archive dealt with adjacent questions, such as registering users of adversary-linked models under the TRACE Act.
This proposal would apply directly to the national security risks of the largest closed-model developers, including unreleased and internally deployed models.
Semafor's Ashley Gold wrote that it was "notable that a Republican would want to require the most advanced AI labs to submit information to the government."

Several of the acute-risk examples, including models evading monitoring and models modifying their own training with little human oversight, cover risks that frontier developers' own safety policies have described.
The bill limits Commerce's authority to national security risks and excludes "generalized or diffuse economic, environmental, social, political" and labor-market effects.

As of December 19, no bill number, committee referral, additional cosponsors, administration position or response from the covered developers had appeared in the sources reviewed.
Whether the bill advances, and how Commerce would set the "at or near the frontier" threshold if it did, is not known.
