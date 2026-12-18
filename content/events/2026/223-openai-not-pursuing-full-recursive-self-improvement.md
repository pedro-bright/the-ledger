---
id: openai-not-pursuing-full-recursive-self-improvement
title: "OpenAI Says It Is Not Pursuing Full Recursive Self-Improvement and Renames Its RSI Team"
date: 2026-12-14
category: safety
significance: notable
confidence: high
sources:
  - url: https://openai.com/index/preserving-human-understanding/
    title: "Preserving human understanding in the age of superintelligence"
    type: primary_document
    publisher: OpenAI
    date: 2026-12-14
    accessed: 2026-12-18
    archive_url: https://web.archive.org/web/20261214231322/https://openai.com/index/preserving-human-understanding
  - url: https://www.axios.com/2026/12/15/exclusive-openai-pitches-new-federal-global-ai-agencies
    title: "Exclusive: OpenAI pitches new federal, global AI agencies"
    type: secondary_reporting
    publisher: Axios
    date: 2026-12-15
    accessed: 2026-12-18
actors:
  - id: openai
    role: subject
  - id: kai-chen
    role: author
regions: [US]
tags: [recursive-self-improvement, ai-rd-automation, human-oversight, safety-cases, alignment, pacing]
threads: [frontier-safety-policies]
related: [openai-us-led-global-frontier-ai-standards-rsi, openai-perplexity-common-limits-proposal, pachocki-alien-mind-voluntary-slowdown, anthropic-pretraining-loss-curve-pacing-reply]
state: published
revision:
  created: 2026-12-18
  last_reviewed: 2026-12-18
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 14, 2026, OpenAI published "Preserving human understanding in the age of superintelligence," a post by its Head of Alignment, Kai Chen, stating that "we are not pursuing full recursive self-improvement," which it defines as a closed loop in which AI systems design, train and use successive generations of models without humans assessing the research and deciding which results to adopt.
A footnote says OpenAI is renaming its research team called "RSI" to "Research Intelligence," because the name "has created confusion" about whether the company intends AI systems to build their successors without human direction.
The post describes OpenAI's current approach in three parts: research aimed at keeping model work legible to humans, signed human attestations on safety cases, and human review before an automated research method is used in large-scale training.

## What Happened

The post argues that as people delegate more consequential decisions to AI systems, "delegation can become dependence," and that "we should be willing to accept slower progress with less efficient systems if that allows us to preserve our capacity to understand and shape the world we inhabit."
It states the goal as "expand human comprehension and limit AI capabilities relative to it," and says AI research in particular "demands a higher standard of understanding to preserve meaningful human oversight."

The first part of the approach lists research directions OpenAI says it will expand: training under weaker supervision, so that less capable AIs or humans can evaluate a model's work; training and evaluating models on whether their explanations help humans reason about the work; capability gains from multi-agent coordination and inference compute that keep each agent's work inspectable; interpretability and monitoring; and internal tools for reviewing model-proposed code and training configurations.
The post says that "internally we are already struggling with models producing verbose, slop writing and artifacts that can make the underlying work harder to evaluate."
It calls for benchmarks that measure the gap between what AI systems can produce and what humans can understand or verify, and says such measurements "should inform when further development must slow or pause, though how to translate them into concrete limits remains an open question."

The second part describes human accountability for safety cases.
OpenAI says it asks workload owners to sign an attestation that begins "I understand clearly the kinds of jobs that are covered by this safety case" and states their belief that jobs run under the case "will not cause safety incidents, including sandbox escape."
If an incident occurs, the owner is responsible for investigating it and fixing deficiencies in the case.

The third part covers recursive self-improvement (RSI).
The post says that automating experiments or synthetic-data generation "within human-defined and reviewed limits does not by itself constitute full RSI, though it can still create significant risks and require pacing."
OpenAI says it still wants to train models "capable of conducting large-scale experiments and proposing new approaches to AI development," but that before a method is used in large-scale training, a human research owner should present the experimental evidence and answer questions from researchers with relevant expertise, and decisions to train or deploy the resulting systems must be supported by safety cases reviewed by humans.
It says OpenAI is developing "quantitative metrics of researchers' understanding and control of AI-assisted research," and that it will keep sharing measurements as outlined in its November 22 "Perplexity and Intelligence" essay and work "towards shared rules on pacing development."
The post closes by repeating a line from OpenAI's November 30 post "People must remain in control of the future": "we would rather never build superintelligence than build it in a way that surrenders humanity's control over its own future," adding, "This is a commitment every frontier lab should be willing to make."

Axios reported the post on December 15 in an exclusive saying that Sam Altman and Greg Brockman would be in Washington that day to pitch Congress and the Trump administration on a new federal AI agency with a companion international body, a proposal Altman had presented to world leaders on the sidelines of the G20 summit the day before.
According to Axios, OpenAI chief global affairs officer Chris Lehane said the agency would set "clear limits on the capabilities of the most powerful AI systems, with safety checkpoints for advancing beyond them."

## Why It Matters

The post states where OpenAI draws the line on automating its own AI research.
In September OpenAI reported that it had met its target of an "automated research intern," and a later OpenAI policy post called for global technical standards that would cover RSI.
This post separates the automation OpenAI says it will keep building, such as running experiments and proposing methods, from a fully closed loop that it says it will not pursue, and places human review at the point where a method enters large-scale training.

Much of what the post describes cannot be checked from outside.
It gives no threshold for "large-scale training," no published version of the understanding metrics it says are in development, and no external audit of whether the human review and attestations happen as described; it acknowledges that "human involvement is necessary but not sufficient for meaningful control."
The post does not say whether the renamed team's work or staffing changed.
Whether other frontier labs will make the same commitment, as the post's closing line says they should, is not known.
