---
id: amazon-ergo-open-weights
title: "Amazon Releases the Weights of Ergo, a 1.1-Trillion-Parameter Model for Agentic Coding"
date: 2026-12-01
category: open-source
significance: notable
confidence: high
sources:
  - url: https://huggingface.co/Amazon-FMR/Ergo
    title: "Amazon-FMR/Ergo Model Card"
    type: primary_document
    publisher: Amazon
    date: 2026-12-01
    accessed: 2026-12-05
    archive_url: https://web.archive.org/web/20261204102642/https://huggingface.co/Amazon-FMR/Ergo
  - url: https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md
    title: "Amazon Ergo Open-Weights License"
    type: primary_document
    publisher: Amazon
    date: 2026-12-01
    accessed: 2026-12-05
    archive_url: https://web.archive.org/web/20261203183841/https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md
  - url: https://huggingface.co/Amazon-FMR/Ergo/blob/main/Amazon_Ergo_Public_Summary_of_Training_Content.pdf
    title: "Public Summary of Training Content: Amazon Ergo"
    type: primary_document
    publisher: Amazon
    date: 2026-11-29
    accessed: 2026-12-05
    archive_url: https://web.archive.org/web/20261203183800/https://huggingface.co/Amazon-FMR/Ergo/blob/main/Amazon_Ergo_Public_Summary_of_Training_Content.pdf
  - url: https://x.com/amazon/status/2127827093786407362
    title: "Introducing Amazon Ergo"
    type: primary_recording
    publisher: Amazon
    date: 2026-12-01
    accessed: 2026-12-05
    archive_url: https://web.archive.org/web/20261201180806/https://twitter.com/amazon/status/2127827093786407362
  - url: https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/
    title: "Amazon Says Its Open-Weight Ergo AI Model Is the 'Most Capable' to Date"
    type: secondary_reporting
    publisher: WIRED
    date: 2026-12-01
    accessed: 2026-12-05
  - url: https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/
    title: "Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'"
    type: secondary_reporting
    publisher: TechCrunch
    date: 2026-12-01
    accessed: 2026-12-05
actors:
  - id: amazon
    role: subject
  - id: hugging-face
    role: distribution-partner
  - id: moonshot-ai
    role: context
regions: [US]
tags: [open-weights, mixture-of-experts, agentic-coding, model-licensing, custom-silicon]
threads: [open-vs-closed-weights, sovereign-ai-race]
related: [mistral-large-4-open-weights, meta-muse-spark-open-weights, reflection-beam-open-weights, thinking-machines-inkling-open-weights, anthropic-amazon-aws-deal-2026]
state: published
revision:
  created: 2026-12-05
  last_reviewed: 2026-12-05
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 1, 2026, at its re:Invent conference in Las Vegas, Amazon released Ergo, a mixture-of-experts language model with 1.1 trillion total parameters and 55 billion active per token, and published its weights on Hugging Face under a free license that lets anyone run, modify, fine-tune and sell it.
The model was built by Amazon Frontier Model Research for software engineering and agentic tasks, and Amazon also serves it on Amazon Bedrock, where it runs on the company's own Trainium3 chips.
Amazon's own benchmarks place Ergo first among US open-weight models on the coding tests it reported, but behind Moonshot AI's Kimi K3.1 Pro on several public benchmarks.

## What Happened

WIRED and TechCrunch published interviews with Amazon executives about the model at 17:35 and 17:45 UTC on December 1, and Amazon's corporate X account posted the announcement as an article at 18:08 UTC.
The weights went up in three Hugging Face repositories: MXFP4 (626 GB), MXFP8 (1.17 TB) and BF16 (2.22 TB).
The model card lists 256 routed experts per layer with 8 active per token plus one shared expert, a context window of 1,048,576 tokens, a maximum output of 128,000 tokens, a June 2026 knowledge cutoff, and text-only input.
Amazon's announcement said it had "built the infrastructure behind Ergo from scratch in 11 months," and that the model was pretrained on GPU clusters on AWS and post-trained on a mix of accelerators, including Trainium.
By December 5 the main repository showed about 20,000 downloads.

On Bedrock, Amazon priced Ergo at $1 per million input tokens, $0.03 per million cached input tokens and $3 per million output tokens, and said it generates more than 400 output tokens per second.
A "turbo mode" running on Trainium3SR, a system announced the same day that pairs a Trainium3 chip with an SRAM-based chip for token generation, reaches 2,200 output tokens per second and is in limited preview with pricing to be announced.
AWS chips vice president Ron Diamant told TechCrunch that Amazon's own engineers use Claude for some tasks and Ergo where "the time per task and cost per task are the main objective."
He said the model came out of an initiative under senior vice president Peter DeSantis, who runs a group combining AGI, chips and quantum computing, in which chip and model teams worked in each other's offices once a week.

Amazon's announcement said Ergo "ranks first among U.S. open-weights models on all seven coding benchmarks we report, and first or second among all the open-weights models we compare against."
The model card's table shows Ergo ahead on Amazon's internal FMR-Bench tasks and on FrontierSWE v2 (31.5), and behind Kimi K3.1 Pro on DeepSWE (74.2 versus 77.9) and Terminal-Bench 4.0 (46.2 versus 63.3).
Amazon also said that on held-out tasks drawn from its own businesses, Ergo outperformed every open-weight model it tested and the previous generation of proprietary models, GPT-5.5 and Opus 4.8.
The card states that Ergo's first-attempt accuracy "trails the strongest closed models."
DeSantis told WIRED, "We think this is the most capable open-weight model on day one," and said the model was trained without distilling from other models.

The license is free of charge, with two restrictions beyond an acceptable use policy.
A licensee that operates a "Model as a Service business" and whose group revenue exceeds $20 million in any 12-month period must sign a separate written agreement with Amazon before offering the model to third parties through an API or hosted endpoint, and licensees may not use Ergo to try to reconstruct its training data.
Under the EU AI Act, Amazon named Amazon Media EU S.à r.l. as the provider placing the model on the EU market on December 1, and published the required public summary of training content, which reports more than 10 trillion tokens of text from public web data, licensed datasets and other private sources.
The model card says Ergo was evaluated under Amazon's Frontier Model Safety Framework with outside firms and refers to a Frontier Model Safety Report that had not been published at release.

## Why It Matters

Ergo adds Amazon to the US companies that publish weights for large general-purpose models, alongside Meta, Nvidia, Reflection AI and Thinking Machines Lab.
WIRED described an open-weight field led by Chinese laboratories such as Moonshot AI, Z.ai, DeepSeek and Alibaba, and Amazon's own table shows Ergo trailing Kimi K3.1 Pro on DeepSWE, Terminal-Bench 4.0 and ProgramBench.
Amazon framed the release around enterprise control over prompts and data: TechCrunch reported that it was designed as a US-made model for companies that do not want to send their "context exhaust" to proprietary model makers.

The license resembles the one Mistral used for Mistral Large 4 in October, which also keeps the weights free for most uses but requires Model-as-a-Service businesses to sign a separate agreement; Amazon's version applies only above $20 million in annual revenue.
For Amazon, that clause applies mainly to competing cloud and inference companies, and the model's speed and price figures are tied to Amazon's own Trainium hardware, which makes the release part of its chip strategy as well as a model launch.
The model card notes that customers who self-host the weights are responsible for safeguarding their own deployments.

Most performance claims at release came from Amazon, including results on internal benchmarks and held-out company tasks that outsiders cannot inspect.
The Frontier Model Safety Report that the card cites was still forthcoming, so the release shipped before Amazon's own published account of its pre-release safety evaluation.
