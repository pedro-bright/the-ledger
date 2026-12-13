---
id: claude-mit-tess-dwarf-planet-candidate
title: "A Graduate Student Using Claude and an MIT Team Independently Find the Same Dwarf Planet Candidate in Archival Telescope Images"
date: 2026-12-08
category: research
significance: notable
confidence: high
sources:
  - url: https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data
    title: "A new dwarf planet, hidden in public data"
    type: official
    publisher: Anthropic
    date: 2026-12-08
    accessed: 2026-12-13
    archive_url: https://web.archive.org/web/20261212023635/https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data
  - url: https://arxiv.org/abs/2611.18452
    title: "Eleven Trans-Neptunian Objects and Eight Candidates Discovered by TESS"
    type: primary_document
    publisher: arXiv
    date: 2026-11-13
    accessed: 2026-12-13
    archive_url: https://web.archive.org/web/20261212023712/https://arxiv.org/abs/2611.18452
  - url: https://www.reuters.com/science/claude-helped-find-dwarf-planet-candidate-anthropic-says-2026-12-09/
    title: "Claude helped find dwarf planet candidate, Anthropic says"
    type: secondary_reporting
    publisher: Reuters
    date: 2026-12-09
    accessed: 2026-12-13
actors:
  - id: nolan-koblischke
    role: author
  - id: anthropic
    role: developer
  - id: mit
    role: participant
regions: [US, CA]
tags: [ai-for-science, astronomy, dwarf-planet, agentic-research, independent-discovery, public-data]
threads: [ai-for-science]
related: [anthropic-biolab-claude-art-enzyme-discovery]
state: published
revision:
  created: 2026-12-13
  last_reviewed: 2026-12-13
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 8, 2026, Anthropic published an account by Nolan Koblischke, a University of Toronto PhD student in astrophysics, of how Claude Fable 5.2 found a dwarf planet candidate beyond Neptune in public telescope images in just under five hours.
A team at MIT had found the same object in a separate search and had already posted it to arXiv in November under the name TESS TNO-2.
The object's existence is supported by several telescopes, but its size is an estimate and it has not been recognized as a dwarf planet.

## What Happened

Koblischke, who studies galaxies, wrote that he gave the model a short prompt in November asking it to "find Planet 9," a proposed but never observed planet, or at least a new dwarf planet candidate above a set brightness.
The prompt pointed to a recent paper on stacking archival images.
Claude did not find Planet 9.

According to the post, Claude wrote its own software for "shift and stack," a method that aligns many images along an object's possible path so that its faint light adds up.
It tested ways of subtracting starlight on fake objects planted in real images, chose fields in the northern Milky Way because they had been searched less, and tried up to 25,000 paths for each patch of sky.
The candidate appeared in December 2019 images from NASA's TESS space telescope, then in TESS images from 2022 and 2023, in the Zwicky Transient Facility survey, and in Pan-STARRS images from 2010 to 2014.

Later checks drew on outside specialists.
Koblischke contacted the astronomers Matt Holman and Mario Jurić, and Jurić suggested looking in other archives.
A 2019 image from the Subaru telescope, which had not been used to calculate the orbit, showed the object where it was predicted to be.
Koblischke then submitted the measurements to the Minor Planet Center, the International Astronomical Union's clearinghouse for such discoveries.

The MIT paper, led by Te Han, was submitted to arXiv on November 13.
It reports a search of 572 TESS fields that identified 11 new trans-Neptunian objects and eight further candidates.
TESS TNO-2 is the largest of the 11 if all have the same reflectivity, and lies about 57 times as far from the Sun as Earth does.
Koblischke wrote that he recognized the object in the paper on November 16, seven days after sending his prompt, and that neither side had known of the other's search.
The groups combined their measurements, and the MIT team invited him to become a co-author.
As of December 13, 2026, arXiv listed only the first version of the paper, which does not include him or the Subaru measurement.

Koblischke estimates a diameter of 700 to 900 kilometers, about one-third that of Pluto.
The MIT paper gives about 910 kilometers for one assumed reflectivity and 520 to 1,300 kilometers across a wider range, and says a true diameter "needs a measured albedo."
The MIT team also used AI: its acknowledgments say Claude Opus 5.5, Claude Fable 5.2 and OpenAI's GPT-6 Astra assisted with analysis code, figures and manuscript preparation.
Koblischke wrote that the team "did not have AI drive the search."

## Why It Matters

The result comes with a check that does not depend on Anthropic.
The finding was announced by the company that sells the model, but a separate team had already reported the same object from the same public TESS archive, using its own pipeline.
That supports the detection itself. It does not independently confirm how much of the work Claude did without help, which rests on Koblischke's account.

The comparison also limits the claim.
The MIT search was much broader, was posted first, and found ten other objects.
Koblischke's search started from the MIT team's earlier paper on the method, and the Subaru image he called the strongest evidence came from a suggestion by a specialist.
What the post documents is a researcher from another subfield reaching one of the same results in hours with a general-purpose model.

Neither account gives an official designation for the object, and its classification depends on measurements not yet made.
Anthropic's post says amateurs have also used Claude and OpenAI models to find exoplanet candidates and another possible dwarf planet.
How many such findings hold up, and how many false detections similar searches produce, is not known from these sources.
