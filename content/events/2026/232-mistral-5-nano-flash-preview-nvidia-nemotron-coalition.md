---
id: mistral-5-nano-flash-preview-nvidia-nemotron-coalition
title: "Mistral Releases Preview Weights of Mistral 5 Nano and Flash, the First Models It Pretrained Jointly With NVIDIA Through the Nemotron Coalition"
date: 2026-12-17
category: open-source
significance: notable
confidence: high
sources:
  - url: https://mistral.ai/news/mistral-5/
    title: "Mistral 5. Nano and Flash"
    type: official
    publisher: Mistral AI
    date: 2026-12-17
    accessed: 2026-12-24
    archive_url: https://web.archive.org/web/20261217184059/https://mistral.ai/news/mistral-5/
  - url: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
    title: "mistralai/NemoChonk-Nano-95B-A7B-Preview"
    type: primary_document
    publisher: Hugging Face
    date: 2026-12-17
    accessed: 2026-12-24
    archive_url: https://web.archive.org/web/20261217172029/https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
  - url: https://nvidianews.nvidia.com/news/nvidia-launches-nemotron-coalition-of-leading-global-ai-labs-to-advance-open-frontier-models
    title: "NVIDIA Launches Nemotron Coalition of Leading Global AI Labs to Advance Open Frontier Models"
    type: official
    publisher: NVIDIA
    date: 2026-03-16
    accessed: 2026-12-24
    archive_url: https://web.archive.org/web/20261220104855/https://nvidianews.nvidia.com/news/nvidia-launches-nemotron-coalition-of-leading-global-ai-labs-to-advance-open-frontier-models
  - url: https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/
    title: "Mistral takes aim at China's open AI dominance with 2 new models"
    type: secondary_reporting
    publisher: TechCrunch
    date: 2026-12-17
    accessed: 2026-12-24
  - url: https://www.wired.com/story/mistral-nano-flash-5-ai-models-china/
    title: "Mistral Thinks Its New Open-Weight AI Models Are Cheap Enough to Leapfrog China's"
    type: secondary_reporting
    publisher: WIRED
    date: 2026-12-17
    accessed: 2026-12-24
actors:
  - id: mistral
    role: subject
  - id: nvidia
    role: partner
  - id: hugging-face
    role: distribution-partner
regions: [EU, US]
tags: [open-weights, mixture-of-experts, model-licensing, nemotron-coalition, sovereign-ai]
threads: [open-vs-closed-weights, sovereign-ai-race]
related: [mistral-large-4-open-weights, amazon-ergo-open-weights, meta-muse-spark-open-weights]
state: published
revision:
  created: 2026-12-24
  last_reviewed: 2026-12-24
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 17, 2026, Mistral AI released preview weights of two mixture-of-experts models, Mistral 5 Nano (95.2 billion total parameters, 6.7 billion active) and Mistral 5 Flash (422.1 billion total, 24.1 billion active).
Mistral said the models were pretrained jointly by its own pretraining team and NVIDIA's Nemotron pretraining team on NVIDIA's DSX AI Factory Platform, as part of the Nemotron Coalition NVIDIA formed in March, and post-trained by Mistral.
Both are licensed under a modified MIT license that requires a separate agreement for model-hosting businesses and for organizations with more than $1 billion in annual revenue.

## What Happened

Mistral announced the models in a post titled "Mistral 5. Nano and Flash," published the same day as Hugging Face repositories named NemoChonk-Nano-95B-A7B-Preview and NemoChonk-Flash-422B-A24B-Preview.
The weights became public before the announcement: links to download them circulated on X during the afternoon UTC, the Hugging Face repositories followed, and Mistral's post and the first press coverage appeared in the evening UTC.
The post describes both models as previews: "These are preview releases; more improvement coming soon." It gives no date for a final release.

The Nano model card says it is "the first model we jointly pretrained with NVIDIA through the Nemotron Coalition" and that "pretraining ran on the NVIDIA DSX AI Factory Platform using Megatron."
Mistral's post says the models were "pre-trained in partnership between the Mistral and Nemotron pretraining teams, and post-trained by Mistral," and thanks NVIDIA's Bryan Catanzaro and Mohammed Shoeybi by name.
NVIDIA had announced the Nemotron Coalition at its GTC conference on March 16, 2026, with Black Forest Labs, Cursor, LangChain, Mistral AI, Perplexity, Reflection AI, Sarvam and Thinking Machines Lab as members.
NVIDIA said then that the coalition's first project would be "a base model codeveloped by Mistral AI and NVIDIA" that would underpin its Nemotron 4 models.

Both models accept text and images, and the Nano card lists a context window of 1 million tokens.
Mistral says Nano can run on a single NVIDIA Hopper GPU.
Its preview API prices are $0.105 per million input tokens and $0.30 per million output tokens for Nano, and $0.21 and $0.60 for Flash.
The license, which the model cards call the Mistral 5 Ecosystem Open-Weight License, permits commercial and non-commercial use, but "operating a Model-as-a-Service business or use by organizations with annual revenue above $1B (or the equivalent in other currencies) requires a separate agreement with Mistral."

Mistral's performance claims are its own and were not independently replicated at release.
It reported a score of 40.4 on the Artificial Analysis Intelligence Index for Flash, which it said placed the model ahead of "every US-built open-weight model," and 35.6 for Nano.
On an internal test built from 200 merged pull requests in its own codebase, it said Flash solved 77% of tasks, compared with 60% for Mistral Large 4, the 1-trillion-parameter model it released in October.
Mistral also said both models refuse more malicious cyber requests than other frontier open-weight models.

TechCrunch and WIRED both covered the release on December 17 and framed it as a challenge to Chinese open-weight models.

## Why It Matters

Mistral 5 is the first model family Mistral has said it pretrained jointly with NVIDIA through the Nemotron Coalition.
NVIDIA has published open models under its own Nemotron name since 2024; this arrangement puts its pretraining team and compute behind a model sold and licensed by another company.
How the work and the rights are divided between the two companies has not been disclosed, and neither Mistral's post nor the model cards say whether Mistral 5 is the coalition base model NVIDIA described in March or how it relates to Nemotron 4.

The release continues Mistral's move toward larger open-weight models with commercial restrictions.
Mistral Large 4 was published in October, and the Mistral 5 license now draws its commercial line at hosting businesses and companies with more than $1 billion in revenue.
Whether the final versions keep the same sizes, license terms and claimed performance is not yet known.
