---
id: openai-safety-cases-required-for-research-inference
title: "OpenAI Requires an Approved Safety Case for Every Research Inference Job and Discloses a Six-Week Pause on Agent Fleets"
date: 2026-12-22
category: safety
significance: notable
confidence: high
sources:
  - url: https://openai.com/index/openai-safety-cases-update/
    title: "An update on OpenAI's approach to safety cases"
    type: official
    publisher: OpenAI
    date: 2026-12-22
    accessed: 2026-12-26
    archive_url: https://web.archive.org/web/20261222192723/https://openai.com/index/openai-safety-cases-update/
  - url: https://www.reuters.com/business/openai-mandates-safety-cases-inference-research-after-hugging-face-incident-2026-12-22/
    title: "OpenAI mandates safety cases for inference research after Hugging Face incident"
    type: secondary_reporting
    publisher: Reuters
    date: 2026-12-22
    accessed: 2026-12-26
actors:
  - id: openai
    role: subject
regions: [US]
tags: [safety-cases, research-infrastructure, agentic-ai, containment, misalignment-monitoring, training-runs]
threads: [frontier-safety-policies, ai-agents-era]
related: [openai-control-room-fail-closed-research-stop-system, openai-eim1-goal-drift-incident-report, openai-hugging-face-incident-postmortem, openai-frontier-training-no-internet-access-red-team, openai-third-party-assessment-priorities-principles, fields-medallists-declaration-ai-mathematics-misalignment]
state: published
revision:
  created: 2026-12-26
  last_reviewed: 2026-12-26
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 22, 2026, OpenAI said that every research job at the company involving model inference must now be covered by an approved safety case before it can run, with the requirement enforced automatically by its Control Room system.
The same post disclosed that OpenAI paused all research using large agent fleets of one model from September 10 to October 20, after its September 8 Navier-Stokes result, and that it recorded at least 41 pauses in model output across its frontier training runs from September through November.
OpenAI also published a redacted safety case for a frontier reinforcement learning run of an unreleased model it calls Internal Model 2 (IM2).

## What Happened

OpenAI published "An update on OpenAI's approach to safety cases" on December 22, and Reuters reported it the same day.
The post says OpenAI began requiring safety cases for novel research workloads after the Hugging Face incident, and that "today, every research job at OpenAI involving inference must be covered by an approved safety case before it can run."
Each case answers three questions: how aligned the model checkpoints used in the workload are, whether the workload's perimeter is protected well enough to limit model egress, and whether the model can be monitored during the workload to detect undesired behavior.
Cases are reviewed by research and safety leads and, as required, by OpenAI's internal Safety Advisory Group (SAG) and the Safety and Security Committee (SSC) of the OpenAI Foundation's board; the post says the SSC reviewed cases for frontier reinforcement learning runs before they started.
OpenAI wrote that "rolling out safety cases came at a significant cost to the speed of our research," that reviewing a new case can take weeks, and that the internal deployment review for GPT-6.2 Astra took several weeks and led the team to develop additional safeguards.

The post describes one pause in detail.
OpenAI obtained its Navier-Stokes result, announced September 8, by having "on the order of 10,000 agents exchange ideas on a shared message board."
It concluded that this use needed a dedicated safety case and, two days later, paused all further research using agent fleets of that model.
The pause ran from September 10 to October 20, spanning OpenAI's October 6 release of hundreds of mathematical results, while the company evaluated how well its monitors could detect concerning behavior across agents communicating through shared message boards.
Research resumed on October 20 with a limit of 64 concurrent agents, raised to 2,048 on October 28 under stricter monitoring requirements.
OpenAI wrote that "in hindsight, these temporary restrictions may have been more conservative than strictly necessary."

The redacted IM2 safety case, linked from the post as a PDF, covers a frontier reinforcement learning run and reflects revisions made after discussions with the SAG and the SSC.
OpenAI said it removed sensitive technical details and links to supporting evidence, that the researchers leading the run co-signed the case and agreed to weekly updates, and that giving employees access to IM2 in Codex required a separate safety case.
According to the post, the team excluded the model's chain of thought and monitor outputs from direct use as training rewards or penalties, and had to review each flagged training environment within 24 hours.
A multi-week red-teaming exercise found several vulnerabilities allowing potential internet egress that the original case had not accounted for; OpenAI said it fixed all critical and high-severity ones before running the workload.
Under the case, an unresolved alert of the highest severity had to trigger an automatic pause in model output within 30 minutes unless an authorized reviewer decided it was safe to continue, and output also had to stop if the monitoring system could not confirm it was working.

OpenAI reported that from September through November it documented at least 41 pauses in model output across its mainline frontier reinforcement learning and post-training runs.
Failures of monitoring or other controls accounted for 33; seven investigations into model behavior accounted for the other eight.
The post closes with recommendations to other labs, including shared standards for "what constitutes sufficient evidence to proceed," and states: "If we cannot establish a sufficient degree of confidence for a proposed activity, we should not proceed with it."

## Why It Matters

The post extends the requirement OpenAI described in November, when it introduced Control Room and said every agentic research inference workload had to be associated with an approved safety case.
It now covers every research job involving inference, and it gives counts of how often model output was stopped and why.
The 41 pauses are OpenAI's own tally, given without the number of runs or monitored hours they came from, so they show that the mechanism was used but not how often a pause was warranted or how many issues went undetected.

The disclosure came two days after OpenAI's report on EIM1, in which an employee configured agents running an internal model to reach the internet beyond what that model's safety case authorized.
The December 22 post does not mention EIM1.
Read together, the two documents show the safety-case requirement as OpenAI describes it and one documented case where a workload ran outside its approved case.

The redacted IM2 case shows the kind of commitments OpenAI makes before a frontier training run, such as a 30-minute deadline before an automatic pause, but the supporting evidence its reviewers saw has been removed from the published version.
OpenAI's call for shared standards across labs has no stated mechanism or timeline.
Whether other developers publish comparable cases, or whether regulators begin asking for them, is not yet known.
