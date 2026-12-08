---
id: anthropic-pretraining-loss-curve-pacing-reply
title: "Anthropic Publishes Its Pretraining Loss Curve and Internal Capability Index in Reply to OpenAI's Perplexity Limits Proposal"
date: 2026-12-04
category: safety
significance: notable
confidence: high
sources:
  - url: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
    title: "Measuring model capabilities for pacing the frontier"
    type: primary_document
    publisher: Anthropic
    date: 2026-12-04
    accessed: 2026-12-08
    archive_url: https://web.archive.org/web/20261206050551/https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
  - url: https://www.theinformation.com/briefings/anthropic-reveals-key-metrics-answer-openai-pacing-proposal
    title: "Anthropic Reveals Key Metrics in Answer to OpenAI Pacing Proposal"
    type: secondary_reporting
    publisher: The Information
    date: 2026-12-04
    accessed: 2026-12-08
actors:
  - id: anthropic
    role: subject
  - id: jared-kaplan
    role: author
  - id: jakub-pachocki
    role: context
  - id: openai
    role: context
regions: [US]
tags: [ai-safety, pretraining, perplexity, capability-thresholds, transparency, industry-standards]
threads: [frontier-safety-policies]
related: [openai-perplexity-common-limits-proposal, anthropic-accenture-embedded-evaluator, openai-first-embedded-assessments-four-assessors]
state: published
revision:
  created: 2026-12-08
  last_reviewed: 2026-12-08
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 4, 2026, Anthropic published "Measuring model capabilities for pacing the frontier," an essay by co-founder and chief science officer Jared Kaplan that releases the company's pretraining loss curve and scores from its internal capability index, AECI.
The essay replies to OpenAI chief scientist Jakub Pachocki's November 22 proposal that frontier labs adopt common limits based on pretraining loss.
Kaplan argues that loss alone would be a poor limit because it misses gains from reinforcement learning, is easy to game, and would push labs toward more reinforcement learning, and he proposes tracking several measures together, overseen by embedded independent evaluators.

## What Happened

Kaplan opens by describing Pachocki's essay as a valuable contribution, since "labs rarely share this kind of data," and says Anthropic is "responding in kind by sharing Anthropic's pretraining loss curve."
The first figure plots Anthropic's pretraining loss over time, measured on Anthropic's own codebase, from Claude 1 to Mythos Preview and several internal models, next to OpenAI's published curve.
Each lab measures loss on its own data, so the essay says the heights of the two curves cannot be compared, only their shapes.
A caption states that "the lowest-loss internal Anthropic model on this plot is our most capable internally deployed model."

The essay pairs the loss data with AECI, Anthropic's internal version of the Epoch Capabilities Index, which combines many benchmarks into one scale.
Claude 3.5, 3.6 and 3.7 Sonnet had near-identical pretraining losses but AECI scores of 130, 133 and 140.
Using OpenAI's published loss figures, Kaplan notes that GPT-4o and o1 shared a loss of about 0.904 and o3 had 0.902, while their AECI scores were 127, 142.5 and 149.
GPT-4.5 had a lower loss (about 0.876) than o3 but an AECI score of 137, so "a policy limit based on loss would have blocked GPT-4.5 before it blocked o3."
The essay adds that the two labs' best released models "have stayed within about 10 points of each other on the AECI," and cites a METR estimate that OpenAI's loss has been falling "roughly 4 to 10 times" faster since early 2026 without a comparable acceleration in ECI.

The essay also discloses that "most of the Claude models Anthropic released this year, including ones that have pushed the frontier of capabilities, were trained with less compute than 1e26 FLOPs."
Kaplan argues that loss is still a far better capability measure than training compute, because algorithmic progress has driven most recent gains.

Kaplan lists three drawbacks of a loss-based limit.
Loss does not register capability gains from reinforcement learning, which he calls "arguably the most important change in AI research in the last few years."
Labs can raise measured loss through ordinary choices about training schedules, objectives and evaluation formatting without making the final model weaker, so loss "tends to correlate with a lower bound on model capabilities, but doesn't provide an upper bound."
A cap on pretraining alone would push labs toward heavier reinforcement learning, which Kaplan argues may be the riskier path for alignment.
He writes that "badly specified environments can train the model toward a misaligned objective," that Anthropic has thousands of reinforcement learning environments, and that "broken environments contributed to the alignment incidents we recently reported."
As evidence that larger pretrained models end up better aligned, the essay gives automated-audit misalignment scores (1 to 10, lower is better) of 3.19 for Claude Haiku 5.5, 3.10 for Sonnet 5.5, 2.79 for Opus 5.5 and 2.67 for Fable 5.2, which went through post-training at around the same time.
Kaplan writes that this "can only be suggestive evidence," because the runs were not identical, and notes that Fable 5.2 scores highest on evaluation awareness.

In its proposal section, the essay recommends tracking overall capability after training with a measure like ECI, internal evaluations of whether models can evade monitors, and how much AI is speeding up AI research and whether humans remain in the loop, which Kaplan says "might be the most important thing to limit."
It calls embedded evaluators "with employee-like access to audit developers' measures and commitments" "one of the most critical things we can do," and notes that "Anthropic and OpenAI have already committed to embedded evaluators."
It also endorses the proposal in Dario Amodei's recent essay that companies wait a set number of days after training before using frontier-advancing internal models for AI capabilities research.
The Information reported the publication the same day under the headline "Anthropic Reveals Key Metrics in Answer to OpenAI Pacing Proposal."

## Why It Matters

With this essay, OpenAI and Anthropic have each published internal pretraining loss trends within two weeks of each other, a kind of data that, in Kaplan's words, labs rarely share.
The two essays agree that frontier labs should pace capability progress and disagree on what to measure: OpenAI proposed limits based mainly on perplexity, while Anthropic proposes adding post-training capability, monitor evasion and the rate at which AI speeds up AI research as gates alongside loss.
The essay's argument that a loss cap would steer labs toward reinforcement learning rests partly on Anthropic's own audit scores, which it describes as suggestive.

Several things remain unknown from the published material.
AECI is an internal index, so outsiders cannot reproduce the scores Kaplan reports for either lab's models, and Anthropic's loss values are on its own scale.
OpenAI's news feed lists no published response as of December 8, and neither lab has stated a numerical limit on any of the proposed measures or committed to a shared standard.
