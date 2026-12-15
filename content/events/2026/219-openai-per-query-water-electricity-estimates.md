---
id: openai-per-query-water-electricity-estimates
title: "OpenAI Publishes Per-Query Electricity, Water and Emissions Estimates for ChatGPT and Codex"
date: 2026-12-09
category: industry
significance: notable
confidence: high
sources:
  - url: https://openai.com/index/how-much-water-and-electricity-does-ai-use/
    title: "How much water and electricity does AI use?"
    type: official
    publisher: OpenAI
    date: 2026-12-09
    accessed: 2026-12-15
    archive_url: https://web.archive.org/web/20261209210413/https://openai.com/index/how-much-water-and-electricity-does-ai-use/
  - url: https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf
    title: "Inference Water and Energy Use"
    type: primary_document
    publisher: OpenAI
    date: 2026-12-09
    accessed: 2026-12-15
    archive_url: https://web.archive.org/web/20261209210308/https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf
  - url: https://www.wired.com/story/openai-power-users-water-and-energy-use/
    title: "OpenAI 'Power Users' Are Driving Up Water and Energy Use"
    type: secondary_reporting
    publisher: WIRED
    date: 2026-12-09
    accessed: 2026-12-15
  - url: https://www.bloomberg.com/news/articles/2026-12-10/openai-says-30-million-queries-equal-a-shower-s-worth-of-water
    title: "OpenAI Says 30 Million Queries Equal a Shower's Worth of Water"
    type: secondary_reporting
    publisher: Bloomberg
    date: 2026-12-10
    accessed: 2026-12-15
  - url: https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures
    title: "OpenAI's new water and power numbers are missing the big picture"
    type: secondary_reporting
    publisher: The Verge
    date: 2026-12-12
    accessed: 2026-12-15
actors:
  - id: openai
    role: subject
  - id: google
    role: partner
  - id: microsoft
    role: partner
regions: [US]
tags: [data-centers, energy, water-use, emissions, environmental-impact, transparency]
threads: [ai-governance-evolution]
related: [openai-national-community-compact-data-centers, hawley-moratorium-ai-data-centers-act]
state: published
revision:
  created: 2026-12-15
  last_reviewed: 2026-12-15
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 9, 2026, OpenAI published a blog post and an 18-page technical report estimating the electricity, water and emissions used to answer a single ChatGPT or Codex query in July 2026.
The median query used 0.33 watt-hours of electricity and 0.002 milliliters of water at the data center, while the average query used 2.9 watt-hours and 0.97 milliliters.
The estimates cover data centers holding just over a quarter of OpenAI's inference capacity and leave out training, API traffic, chip manufacturing, data center construction and OpenAI's total footprint.

## What Happened

The report, "Inference Water and Energy Use," is credited to four OpenAI authors: Steven Chun, Robert Donnelly, Ali Mohammad and Renaud Gaubert.
OpenAI sampled 0.1 percent of ChatGPT and Codex queries from July 2026, including text, image and audio requests, and traced each one to the servers that processed it.
It then combined hourly GPU energy measurements with site records from three cloud providers, which the report names as Google Cloud, Azure and CoreWeave.
Because OpenAI rents its inference capacity, those providers own the energy and water data.
The dataset covers "over 27%" of OpenAI's inference fleet capacity; Codex queries were underrepresented in the sample, so the authors weighted them up to match their share of overall traffic.

OpenAI counted a query as one request and everything needed to answer it, including multiple steps, web searches, images and audio, plus a share of the servers, cooling and idle equipment required to serve it.
It reported three figures for each measure:

- Electricity: 0.33 watt-hours median, 2.9 average, 2.7 at the 90th percentile.
- Water consumed at the data center: 0.002 milliliters median, 0.97 average, 1.0 at the 90th percentile.
- Water consumed to generate the electricity, U.S. sites only: 0.91 milliliters median, 11 average, 11 at the 90th percentile.
- Emissions, U.S. sites only: 0.15 grams of CO2-equivalent median, 1.5 average, 1.5 at the 90th percentile.

The average exceeds the 90th percentile for electricity because a small share of long, demanding jobs, such as some Codex tasks, use far more power than the typical query.
The indirect water figures count evaporation from hydroelectric reservoirs; with hydropower assigned no water use, the median falls to 0.55 milliliters and the average to 5.7.
Emissions are location-based and do not credit renewable energy purchases; for its Google-hosted sites, the report says, market-based emissions are 89 percent lower.
OpenAI said it believes the study is "the first industry study to report both the water consumed at data centers and the water consumed to generate the electricity used to answer AI queries."

The report also estimates training energy separately for "one recent flagship model," whose pretraining worked out to 2.43 watt-hours per query served as of October 7, 2026.
That model was trained in a closed-loop data center and, according to the report, consumed "functionally zero water."
From March to July 2026, average electricity per query fell 27 percent and average water at the data center fell 49 percent, even though the average query used more tokens; OpenAI attributed most of the change to software improvements.

John Bistline, head of science at Watershed, reviewed drafts of the methodology.
The report states that his review "did not include access to the underlying data or code, or independent verification of the results."
In the blog post, OpenAI repeated a commitment from its November National Community Compact: every future data center it owns and operates will have a water plan, and "we'll report the actual amount of water we use publicly."

WIRED, which published its story as OpenAI released the report, reported that the company had still not released figures for its overall water use or carbon emissions.
The Verge's environment reporter wrote on December 12 that the figures measure individual queries rather than the facilities serving them or their effect on nearby communities, a limit the blog post itself states: "It measures queries, not communities."

## Why It Matters

Public figures for the water and power used by a single AI query had ranged from a few drops to a bottle of water per email, depending on what each study counted.
The report says public estimates "often rely on modeled data," and it names Google's 2025 study of Gemini text prompts, which reported a median of 0.24 watt-hours and 0.26 milliliters of onsite water, as the closest precedent.
OpenAI's report adds measured data from its cloud providers, water used in power generation and Codex workloads, and it shows how far long agentic and coding jobs pull the average above the typical query.

The disclosure came while data center water and electricity use had become a political issue in the United States.
OpenAI had published its National Community Compact in November in response to local opposition, and Senator Josh Hawley introduced a bill for a one-year moratorium on large AI data centers on the same day as the report.
Per-query estimates do not answer the question raised in those disputes, which is how much a given campus uses and what it does to local water supplies and power prices.

Several things remain unknown.
The results rest on one month and on less than a third of OpenAI's inference fleet, and no outside party has checked them against the underlying data.
OpenAI has not published a company-wide total for electricity, water or emissions, and it has not said whether it will repeat the per-query study.
