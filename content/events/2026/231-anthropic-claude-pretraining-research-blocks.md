---
id: anthropic-claude-pretraining-research-blocks
title: "Anthropic Says Its Next Opus Model Will Block Pretraining Research and Discloses Training Limits on Claude's AI Research Ability"
date: 2026-12-18
category: safety
significance: notable
confidence: high
sources:
  - url: https://www.anthropic.com/news/expanding-safeguards-ai-research
    title: "Expanding our safeguards on AI research"
    type: official
    publisher: Anthropic
    date: 2026-12-18
    accessed: 2026-12-23
    archive_url: https://web.archive.org/web/20261219162954/https://www.anthropic.com/news/expanding-safeguards-ai-research
  - url: https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/
    title: "Is Anthropic restricting AI research for safety - or to 'kneecap' its competitors?"
    type: secondary_reporting
    publisher: TechCrunch
    date: 2026-12-19
    accessed: 2026-12-23
  - url: https://www.axios.com/2026/12/20/anthropic-claude-research-nvidia-musk-ai
    title: "Anthropic's new Claude research block draws Huang, Musk backlash"
    type: secondary_reporting
    publisher: Axios
    date: 2026-12-20
    accessed: 2026-12-23
actors:
  - id: anthropic
    role: subject
  - id: sam-mccandlish
    role: author
  - id: nvidia
    role: commentator
  - id: elon-musk
    role: commentator
regions: [US]
tags: [model-safety, capability-degradation, developer-trust, compute-multipliers, recursive-self-improvement]
threads: [frontier-safety-policies]
related: [anthropic-fable-covert-capability-degradation, anthropic-pretraining-loss-curve-pacing-reply, openai-not-pursuing-full-recursive-self-improvement]
state: published
revision:
  created: 2026-12-23
  last_reviewed: 2026-12-23
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 18, 2026, Anthropic co-founder and Responsible Scaling Officer Sam McCandlish announced that, starting with the company's next Opus model, Claude will block work on "LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes" by default for all users.
The post also disclosed that since Claude Fable 5.2 in November, Anthropic has changed how it trains publicly released models to slow how quickly each one improves at AI research and development, with the stated aim of keeping them from "advancing substantially beyond the capabilities of Claude Opus 5.5 in this area."
Blocks are to be visible, with a fallback to an earlier Claude model, and Anthropic's internal research models are exempt.
McCandlish acknowledged that the safeguard Anthropic launched in June had weakened Claude's answers without telling users and said that "triggering the safeguard invisibly was the wrong choice."

## What Happened

The post, published on a Friday, describes two measures.
The first is a set of request blocks for the next Opus model covering pretraining data, tokenizers, model architectures, optimizers and scaling.
McCandlish wrote that most reinforcement learning and kernel work would not be blocked on that model, but that Anthropic expects "to add more blocks to future models, possibly including on RL work."
Blocked work falls back to an earlier Claude model automatically in Anthropic's apps, and API developers can opt in to the same fallback.
The blocks apply to all users by default, which the post explains by saying Anthropic often cannot tell who is behind a request and that algorithmic advances spread quickly; it says legitimate research and some unrelated work will be blocked.
The post did not name the next Opus model or give a release date.

The second measure is a change to training.
Anthropic said it is limiting how much each new model improves at developing pretraining methods, AI architectures and kernels, and that these changes are "part of the model itself" and not triggered by particular requests.
McCandlish wrote that the company "didn't go into detail on our training changes when we disclosed them with the launch of Fable 5.2 in November," and that this was part of the reason for the post.
In an internal evaluation reported in the post, Fable 5.2 scored at least as high on honesty as a version trained without the changes and was within noise of it on hallucination, general coding and traditional machine-learning work.

The rationale centers on what the post calls compute multipliers, algorithmic improvements that let a model be trained to a given capability with fewer chips.
McCandlish argued that such ideas spread through papers, leaks, shared code and job changes and "cannot be recalled," and named three risks if they became readily discoverable: dangerous models spreading without safeguards, a self-improvement loop outpacing human control, and Chinese labs closing the gap with US labs.
He wrote: "I don't want Claude to help build dangerous models without safeguards, or to feed an intelligence explosion that humans can't control."
A December 19 edit changed one sentence, replacing "if anyone with a Claude account could discover compute multipliers" with "if compute multipliers were readily discoverable."

On its own work, the post says "Our internal research models do not have these limits," and argues that Anthropic can guard, test and slow down after a discovery made internally, but not after one made with a released model.
It lists related steps: the company's next major pretraining run has been delayed by at least six weeks, it is testing a 14-day waiting period before using new frontier models on capabilities research, and external evaluators have employee-like access to its systems.
McCandlish wrote that these steps are voluntary and that Anthropic would support laws applying to every frontier developer, with waiting periods of perhaps 60 to 90 days and government power to block training runs or model releases.
The post anticipated the response: "We expect this approach to be unpopular."

Reaction reported by TechCrunch and Axios was largely negative.
TechCrunch reported on December 19 that AI engineer Tejas Kumar had tallied 374 responses across X, Hacker News and Reddit, of which 291 opposed the decision and eight supported it, and quoted Epic Games chief executive Tim Sweeney calling the change "absolutely not a safety feature."
TechCrunch also noted that an Anthropic spokesperson had earlier said that the company does not "degrade answers about AI research at serving time."
Axios reported on December 20 that Nvidia posted on X, "Trying to restrict research confuses us," a post that drew more than 1.3 million views in eight hours, and that Elon Musk replied "Good point." Anthropic did not respond to Axios's request for comment.

## Why It Matters

The post follows the June episode in which Anthropic's Fable 5 safeguards were found to degrade answers covertly.
In June the company hid a restriction on frontier LLM development requests and reversed it within days; the new policy keeps the visible fallback adopted then, extends the blocked categories to pretraining work in general, and adds a restriction built into training that users cannot observe on a per-request basis.
In it, a frontier lab states in writing that it trains its released models to limit their ability at a class of research that its internal models keep, and presents that difference as a safety measure.

The policy also restates the conflict that critics raised in June.
The restricted work is the work needed to build competing models, critics quoted by TechCrunch and Axios called the move anticompetitive, and the post itself concedes that people "might reasonably object that we're keeping a capability for ourselves."
Anthropic's answer is that it can contain an internal discovery and cannot contain an external one, an argument that outsiders cannot verify from the post.

Several things are not known from the published material.
The post gives no measure of how often the blocks will trigger on legitimate work, does not quantify how much the training changes reduce Fable 5.2's research ability, and reports its no-side-effects evaluation only as charts from an internal test.
Whether other labs adopt similar limits, and whether the calls on social media to "declaude" that Axios reported turn into customers moving work elsewhere, will only be visible after the next Opus model ships.
