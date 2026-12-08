## What it does

`humanize-text` rewrites text that reads as machine-written until it stops.
It edits at three levels in a fixed order: whole-text structure first, sentence patterns next, vocabulary last.
The defining insight is that vocabulary is the least important problem: word tells evolve with every [model](https://www.aihero.dev/ai-coding-dictionary/model) release, while the structural tells persist, because they come from how language models predict the next most probable [token](https://www.aihero.dev/ai-coding-dictionary/token).

## When to reach for it

Type `/humanize-text`, or the agent reaches for it automatically when you ask to humanize text, make writing sound human, or remove AI patterns.
It also fires proactively: for any long-form piece you commission, an essay, an article, a report, the principles apply while writing so the output never reads as AI in the first place.
For documents written to be consumed by agents, skills, `AGENTS.md` and pointed-at docs, use [writing-for-agents](https://aihero.dev/skills-writing-for-agents) instead: the two optimizations pull in opposite directions.

## The tells, ranked by damage

The leading word is **tells**, and the skill ranks them by how much they matter:

1. **Abstraction trap** - text you cannot visualize
2. **Treadmill effect** - text that covers ground without going anywhere
3. **Subtext vacuum** - text that explains everything and leaves the reader no work
4. **Equivocation seesaw** - every claim hedged inside the same sentence
5. **Burstiness deficit** - one sentence rhythm throughout
6. **Harmless filter** - no edge, no texture, no friction

The remaining tells, vocabulary, formatting, chatbot residue, sit at the bottom on purpose.
The fix runs from the top of the list down, then adds voice: real opinions, varied rhythm, concrete detail, and a cut of at least 30 percent.

## Common questions

**Does it get text past AI detectors?**
Detectors are unreliable in both directions, so no tool can promise that. The skill removes the named tells; detectors respond to many of the same signals, which is why the two correlate.

**Will it change what the text says?**
The instruction is to preserve the core meaning while changing how it reads: concrete replacements for abstractions, specific facts for vague claims. A claim that exists only as an abstraction gets deleted rather than inflated.

## It's working if

- You can form a mental image of passages you could not before.
- Sentence lengths vary when you read the text aloud.
- Escalation scaffolding and tidy summary endings are gone.
- The piece is shorter than the original, and every claim in it is one you recognize.

## Where it fits

A reach-for-it-anytime standalone that polishes prose.
[wait-what](https://aihero.dev/skills-wait-what) repairs one message mid-conversation; humanize-text works on finished text.
The router for the whole set lives at [ask-matt](https://aihero.dev/skills-ask-matt).
