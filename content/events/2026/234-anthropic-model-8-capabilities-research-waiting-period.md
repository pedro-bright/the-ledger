---
id: anthropic-model-8-capabilities-research-waiting-period
title: "Anthropic Reports Results of a 14-Day Pause on Using Its Newest Model for Capabilities Research"
date: 2026-12-21
category: safety
significance: notable
confidence: high
sources:
  - url: https://www.anthropic.com/news/piloting-a-speed-limit
    title: "Piloting a speed limit on AI self-improvement"
    type: official
    publisher: Anthropic
    date: 2026-12-21
    accessed: 2026-12-25
    archive_url: https://web.archive.org/web/20261222011143/https://www.anthropic.com/news/piloting-a-speed-limit
  - url: https://www.axios.com/2026/12/22/anthropic-ai-pause-safety-research
    title: "Scoop: Inside Anthropic's \"meaningless\" pause"
    type: secondary_reporting
    publisher: Axios
    date: 2026-12-22
    accessed: 2026-12-25
  - url: https://www.theinformation.com/briefings/anthropic-pilots-speed-limit-self-improving-ai
    title: "Anthropic Pilots \"Speed Limit\" On Self-Improving AI"
    type: secondary_reporting
    publisher: The Information
    date: 2026-12-22
    accessed: 2026-12-25
actors:
  - id: anthropic
    role: subject
regions: [US]
tags: [recursive-self-improvement, compute-multipliers, frontier-pacing, internal-deployment, voluntary-commitments]
threads: [frontier-safety-policies]
related: [anthropic-claude-pretraining-research-blocks, metr-anthropic-ai-rd-acceleration-assessment, anthropic-pretraining-loss-curve-pacing-reply, anthropic-s1a-rsp-ai-rd-threshold-disclosure]
state: published
revision:
  created: 2026-12-25
  last_reviewed: 2026-12-25
  draft_assistance: ai-assisted
  final_author: pedro-bright
---

## Summary

On December 21, 2026, Anthropic published the results of its first "waiting period," a 14-day pilot during which a newly trained internal frontier model, which it called Model 8, could be used for safety work but not for capabilities research.
Anthropic estimated that 0.3% of Model 8's compute usage during the period went to the kinds of research it had paused, compared with about 12% for its previous frontier model, Model 7, in that model's first 14 days.
The company described the pilot, announced on November 30, as a first test of a "speed limit" on recursive self-improvement and said the result reinforced its "cautious optimism" that laws requiring such delays could work.
Axios reported the next day that a dozen people close to the company said Anthropic's broader pledge to slow down was not slowing its research, and noted that researchers could keep using earlier models during the test.

## What Happened

Anthropic finished training Model 8 on December 3, and its internal policy took effect on December 4, with the 14 days counted from December 3.
The company had committed to a waiting period for any model that "advances the frontier of capabilities," and wrote that it was at first unsure Model 8 met that bar.
In most early evaluations the model was no more capable overall than Model 7, an internal model described in Anthropic's December risk update, but it was slightly better at machine learning research and substantially better at writing kernels, the code that runs models on AI chips.
The post says: "Under this uncertainty, because both skills are key to building new models, we erred on the side of restraint and started the 14-day waiting period." It adds that later testing gave more evidence that Model 8 advances the frontier in some areas of AI research.

The policy sorted work by its main goal.
Work aimed at making future frontier models better at harder problems, or faster and easier to train, counted as capabilities research.
Four kinds of work were paused: research on compute multipliers (algorithmic improvements that let a more capable model be trained or run with the same computing power), writing kernels or optimizations to train models faster or at larger scale, building reinforcement learning environments or datasets mainly to advance capabilities, and directing other models to do any of these.
Math and science research, security fixes, product work and evaluation of Model 8 were allowed by default, as were three gray areas: fixing reward hacks in existing training environments, reviewing code, and interpretability research.
After a safety and alignment review, Model 8 became broadly available to staff for safety work; for capabilities research, staff had to wait or use another model.

Enforcement relied mainly on employees.
"We primarily relied on our staff to follow the policy, with AI agents and automated monitoring as a second check," the post says.
Employees had to attest that they would not use Model 8 for the paused work before using it on a project in key internal research tools, a small team answered more than 95% of policy questions within 24 hours and ruled on unclear cases, and the same team used groups of AI agents to search for violations.
Anthropic wrote that its "approach wasn't designed to stop someone determined to get around the rules."
It described the violations it found as generally minor and unintentional: one team briefly used Model 8 on a simulator for training environments before the rules were clarified, moving agents to Model 8 also moved some ongoing capabilities work, and one researcher began using Model 8 to build an automated search for compute multipliers before learning that the policy applied.

The 0.3% figure (95% confidence interval 0.1% to 1.1%) and the 12% figure for Model 7 (11% to 14%) come from an AI agent that classified a random sample of transcripts and research jobs, which Anthropic described as a reduction of roughly 98%.
The sample excludes transcripts from tools outside the company's primary AI research platform and from restricted-access projects outside AI research, as well as compute used to keep evaluating each model and to train new versions.
The post notes that the estimate does not count allowed work, such as scientific research, whose results could later be used in training.
Anthropic had intended to keep the results of Model 8's math and science work out of training data but found it could not reliably trace which results came from Model 8, because AI agents read and build on each other's output.
"We can't yet enforce this rule reliably, so we lifted it after the waiting period, along with the policy's other limits on using Model 8's work products," the post says; later models can now be trained on those results.

Anthropic called the pilot "a small first test, covering one model for 14 days under rules we wrote and interpreted ourselves," and linked a redacted version of its internal policy.
It said it is considering rules based on which internal compartment work takes place in, asking its own researchers to red-team the policy for loopholes, stricter rules in training compartments, and longer waiting periods for future models.
No outside evaluator is named in the post.
About an hour after publication, Anthropic edited four sentences that had described capabilities work being moved to "an older model" or "older models" so that they read "another model" or "other models."

On December 22, Axios reported that a dozen people close to the company said its promise to "pace the frontier" by delaying model training was not slowing it down, because Anthropic is continuing advanced AI research that will feed its next generation of models.
Axios noted that researchers could still use earlier models during the waiting period, recalled that the November commitments included moving more than 100 staff to safety and security teams and delaying a pretraining run by at least six weeks, and quoted one insider calling a six-week training pause "meaningless" in that context.
It also quoted Dario Amodei's latest pacing essay: "It could make sense to pause all internal R&D rather than just frontier training, in order to avoid an overhang of compute multipliers."
The Information reported the pilot the same day.

## Why It Matters

The post puts numbers on a restriction that Anthropic had until then described only as a commitment: limiting the use of its own newest model to do AI research.
When Anthropic's December 18 post on research safeguards appeared, the waiting period was a test in progress; the December 21 post reports how the line between safety and capabilities work was drawn in practice, how compliance was checked, and what share of usage crossed it.
Anthropic presents the result as evidence for legislation, and names the two questions a law would have to settle: which models trigger a waiting period, and where allowed uses end.

The published figures also show the limits of the pilot.
The 98% reduction is Anthropic's own estimate, produced by an AI classifier over a sample that leaves out some tools and projects.
The restriction applied only to Model 8, so the same research could continue on Model 7 and other models, and the rule meant to keep Model 8's scientific results out of later training was dropped because it could not be enforced.
The post reports no measure of the company's overall research output during the two weeks, and overall pace is what Axios's sources said was not slowing.

What is not known is whether other developers will run comparable waiting periods, whether the redacted policy gives outsiders enough to check the 0.3% figure, and how long Anthropic's next waiting period will be or which model will trigger it.
