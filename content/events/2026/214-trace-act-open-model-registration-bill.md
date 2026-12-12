---
id: trace-act-open-model-registration-bill
title: "Gottheimer and Moolenaar Introduce TRACE Act Requiring Model Hosts to Register Users of Adversary-Linked AI Models"
date: 2026-12-09
category: policy
significance: notable
confidence: high
sources:
  - url: https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools
    title: "RELEASE: Gottheimer, Moolenaar Introduce Bipartisan Legislation to Stop Cybercriminals from Using Open Source AI Hacking Tools"
    type: official
    publisher: Office of Rep. Josh Gottheimer
    date: 2026-12-09
    accessed: 2026-12-12
    archive_url: https://web.archive.org/web/20261212032055/https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools
  - url: https://d12t4t5x3vyizu.cloudfront.net/gottheimer.house.gov/uploads/2026/12/TRACE_Act_xml.pdf
    title: "TRACE Act (bill text as posted by Rep. Gottheimer's office)"
    type: primary_document
    publisher: Office of Rep. Josh Gottheimer
    date: 2026-12-09
    accessed: 2026-12-12
    archive_url: https://web.archive.org/web/20261210202455/https://d12t4t5x3vyizu.cloudfront.net/gottheimer.house.gov/uploads/2026/12/TRACE_Act_xml.pdf
  - url: https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use
    title: "Exclusive: Bipartisan duo wants to trace AI model use"
    type: secondary_reporting
    publisher: Semafor
    date: 2026-12-09
    accessed: 2026-12-12
actors:
  - id: us-congress
    role: subject
  - id: us-commerce
    role: regulatory-context
  - id: hugging-face
    role: target
regions: [US, CN]
tags: [legislation, open-weight-models, know-your-customer, model-hosting, cybersecurity, foreign-adversary-ai]
threads: [open-vs-closed-weights]
related: [google-gtig-fbi-agentic-attack-frameworks, ai-kill-switch-act-introduced]
state: published
revision:
  created: 2026-12-12
  last_reviewed: 2026-12-12
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 9, 2026, Representatives Josh Gottheimer (D-N.J.) and John Moolenaar (R-Mich.), chair of the House Select Committee on China, introduced the TRACE Act, a bill that would require platforms such as Hugging Face and GitHub to collect identity information from anyone who uploads or downloads AI models, agents and tools developed by, or derived from models of, a "foreign entity of concern." The Commerce Department would set the parameter threshold for covered foundation models and could designate models directly. Platforms that fail to comply would face fines of up to $50,000 per violation.

## What Happened

Semafor reported the bill as an exclusive at 08:36 UTC on December 9, describing it as a "know your customer" bill. Gottheimer's office announced the introduction the same day and posted the bill text, a draft dated December 7, 2026, with the H.R. number and committee referral left blank.

The bill directs the Secretary of Commerce, acting through the Office of Information and Communications Technology and Services, to require covered platforms to collect registration information within one year of enactment, before a user may upload or download a covered model. Downloaders would give their name, country, affiliation, a verified email address and phone number, and payment information if applicable. Individual uploaders would provide a government ID, and organizations would provide formation documents, an employer identification number and the verified identity of each beneficial owner. The bill's privacy rules also cover any record a platform keeps of an upload or download, including the date, time, IP address and model.

A covered model is a foundation model, AI agent or tool developed or provided by a foreign entity of concern, a term the bill takes from 42 U.S.C. 18741(a), or derived from such a model by fine-tuning, distilling, merging, quantizing or otherwise modifying its weights. Foundation models are covered only if they meet a parameter level that Commerce sets and updates at least annually, if Commerce designates them, or if the uploader declares they were trained, tuned or marketed for an offensive cyber operation or for developing chemical, biological, radiological or nuclear weapons. "Tools" include software designed to remove or circumvent the safety training of such models. A covered platform is any online service that hosts or distributes a covered model for download and is based in the United States or serves US users.

The bill limits how platforms may use the data: registration information may not be sold, used for targeted advertising or profiling, or used to train AI models; it must be deleted two years after the account was last accessed; and it may be disclosed to Commerce or law enforcement only under a warrant, court order or subpoena. Platforms would have to report breaches within 30 days. Fines run up to $50,000 per violation for platforms and up to $10,000 per violation for users who knowingly give false information. A safe harbor covers platforms that keep a written compliance program and act within 10 business days of learning that a model is covered. The bill states that it does not require review or approval of any model before upload, or registration for models that are not covered.

The release ties the bill to AI-enabled cyberattacks. "Currently, anyone can download advanced cyber tools, including ARTEX, anonymously," it says, and it cites Google's detection of what it calls "the first-ever fully autonomous end-to-end cyberattack." Moolenaar said: "The TRACE Act requires American platforms that distribute AI models to know their customers. If they host a Chinese model, they need to know who is using it." Semafor noted that Microsoft President Brad Smith had alluded to a similar idea in a Washington speech the day before.

## Why It Matters

The TRACE Act is a federal proposal to attach identity requirements to the distribution of open-weight models by platforms based in or serving the United States. Gottheimer's case for it is that "anyone can download these tools without leaving a trace." It targets models by origin rather than by capability alone: a Chinese open-weight model, or a fine-tune or quantization of one, could fall under it, while comparable US models would not. It applies the know-your-customer approach used in finance to the download of model weights.

The bill was introduced near the end of the 119th Congress's second session, and its number, committee referral and any Senate companion are not yet known. Much of its reach would depend on Commerce rulemaking, including the parameter threshold, which the text leaves entirely to the department. Whether platforms like Hugging Face would gate downloads of whole model families, and how many derived models would be caught by the "derived from" definition, cannot be judged from the text alone.
