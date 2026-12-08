# Research Skill Set

This folder holds DARE, the De-Anthropocentric Research Engine.
DARE is a research skill graph for AI-native science.
It contains 271 `SKILL.md` files with no runtime, no dependencies, and no build step.
Source and full documentation: <https://github.com/yogsoth-ai/de-anthropocentric-research-engine>

## Usage Cookbook

**Guided, full engine (default).**
Invoke the `dare` skill and give it a research direction in plain language.
DARE crystallizes a North Star and a ResearchBrief, drafts a staged Research Spec, and executes it phase by phase with append-only checkpoints.
Nothing runs before you approve the Spec.
An interrupted run resumes from the last complete checkpoint.

**Custom, catalog as toolbox.**
Invoke the `research-catalog` skill when you do not want the full engine.
The agent reads the 51-tactic index, plans its own route, and loads whichever tactics fit.
A prompt that works:

> DARE ships a large library of research skills. Use them wherever they fit. Before you start, tell me your research plan: which tactics you intend to use, in what order, and why.

Each tactic still runs its own SOPs and quality gates.
You give up the approval step and the checkpoint log, so an interrupted run does not resume.

**Retrieval.**
The library binds to no retrieval tool.
No skill names an MCP server, a tool, or an API key.
Retrieve with whatever your agent already has, and hand the results in.
If your work routes through `trace-citation-neighborhood`, make sure at least one configured server returns citations as edges, not only metadata.

## The De-Anthropocentric Principle

The bottleneck in modern research is not data or compute.
It is the human in the loop.
Every existing AI research assistant still needs a human to decide what to search, what to read, which gaps matter, and which ideas are worth pursuing.
Human desire is mimetic: researchers imitate what is fashionable rather than choose hypotheses rationally.
Institutions filter for conformity, not truth.
Hence a 90 percent decline in scientific disruptiveness since 1945 (Park et al., 2023) while researcher headcount exploded.
DARE removes the mimetic agent from the center of knowledge production.
The agent has no career to protect, no disciplinary identity to defend, and no ceiling on how many fields it holds at once.
The human shifts to two roles: oracle (intuition when consulted) and guardian (ethical floor, sanity check).
The ceiling is machine ambition.
The floor is human judgment.

## Architecture

```text
271 skills, one flat directory
├── 4 product shells   entry / catalog / write-spec / execute-spec
└── 267 graph nodes    51 tactics + 216 SOPs
```

**Two layers.**
A tactic owns a complete research transformation: its thresholds, its gates, and the SOP calls required to reach them.
An SOP is one conceptual operation with one output contract, and it calls nothing above itself.
That is the entire layering rule.

**Product shell.**
`dare` is the entry shell and enforces the phase order:

1. North Star. Collect and crystallize the North Star and ResearchBrief, or verify presented ones against the request.
2. Spec. Draft 5-10 stages, each with an objective, expected input, focus areas, tactic, numeric completion criteria, backtrack condition, and execution steps. No research runs while this phase is open.
3. Execution. Only after approval. Each item loads its tactic as a skill, and each item appends one checkpoint.

**Ten tactic families.**
The `research-catalog` skill indexes the 51 tactics and states, for each, when it is the right move.

| Family | Tactics | Covers |
| --- | --- | --- |
| STRESS | 9 | Red-teaming, FMEA, counterfactuals, reductio, independence audits |
| IDEATION | 8 | Analogy, inversion, recombination, TRIZ, biomimicry, blending |
| ACQUISITION | 7 | Literature, patents, prior art, benchmark validity, meta-analysis, baselines |
| INSIGHT | 7 | Gap validation, root causes, assumption stress, robustness, sensitivity |
| CROSS | 5 | Ranking, validity envelopes, dimensional space, deliberation, readiness |
| HYPOTHESIS | 4 | Question formulation and decomposition, hypothesis formation, falsifiability |
| CONVERGENCE | 3 | Pairwise ranking, structured consensus, portfolio selection |
| EXPERIMENT | 3 | Experiment design, scenario analysis, result interpretation |
| STRUCTURING | 3 | Ontology, causal models, argument maps |
| DIRECTION | 2 | Landscape mapping, goal decomposition |

**Two edge registers.**
The graph lives in the skill bodies, not in a side file.
A mandatory call reads "You MUST load skill `x`" (339 edges, 219 distinct targets).
A soft jump reads "consider `x`" (146 edges, 107 distinct targets); the receiver may decline it, and it never bypasses a gate.

**State: append-only checkpoints.**
Every tactic and SOP returns the same eight Delta fields:
`findings · evidence_updates · hypothesis_updates · assumption_updates · uncertainties · decisions · open_questions · recommended_jumps`.
They append to a per-phase context file as numbered checkpoints, and earlier checkpoints are never edited.
The live plan is a projection replayed from those events, so plan and history cannot drift apart.
Recovery: read `context/INDEX.md`, replay to the latest complete checkpoint, and resume at the first incomplete item.
A `partial` checkpoint is not a resume point.

## Design Principles

**Arsenal, not pipeline.**
DARE prescribes no order.
The catalog exposes 51 tactics; the Spec commits to a sequence and records the conditions under which that sequence is abandoned.
Inside the approved plan, the executing agent holds full routing authority.
Pipelines assume the research process is predictable.
Arsenals assume it is not.

**Contracts, not prose.**
Every node carries the same five parts: input contract, procedure, output contract, quality gates, failure clause.
A node finishes because a stated condition is objectively satisfied, not because its steps were performed.
Elapsed time, an empty result, and an interruption are never completion.
Each node states what its output looks like when the work did not hold, so the caller gets a diagnosis instead of silence.

**Pure markdown.**
No build, no deploy, and no runtime beyond the agent itself.
Any skill references any other by name.
Open a file and you know exactly what the agent will do.
Change behavior by editing text.

**Host-selected retrieval.**
Tool choice is left to the host AI, so swapping providers needs no skill edit.
The library owns everything downstream of retrieval: coverage, saturation, gap validity, and stopping.
