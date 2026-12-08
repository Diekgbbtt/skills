## What it does

`show-me` renders the current topic as a visual so you understand it in one look.
The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) picks from a menu of views: pseudocode, call trees, component trees, file trees, Mermaid diagrams, diffs, full code blocks, and focused HTML artifacts.
Prose stays brief, and preamble disappears.
It always picks the smallest view that makes the key point clear, so the visual serves the explanation instead of becoming a project of its own.

## When to reach for it

Type `/show-me`, or the agent reaches for it automatically when a topic is easier seen than said.
Reach for it when the thing under discussion is shape: an algorithm's flow, a call path, a component layout, a refactor's file moves, or a state change.
When the question is whether a design could work, use [prototype](https://aihero.dev/skills-prototype) instead: show-me explains what is, prototype tests what could be.

## The menu of views

| View | Use it when |
| --- | --- |
| Pseudocode | Logic or an algorithm, stripped to its shape |
| Call tree | Runtime control flow |
| Component tree | UI structure, including the state and module boundaries that matter |
| Shallow file tree | File responsibility or a broad refactor |
| Mermaid | Component interaction, control flow, or data flow |
| Diff | What changes inside a shape that already exists |
| Full code block | Most of the block is new, or you need a copyable target shape |
| Focused HTML file | A visual UI, layout, state comparison, or a concept too dense for Mermaid |

The leading word is **smallest**: one view usually lands the point, several occasionally, all of them never.
The HTML file is the big one: it matches the product's colors, type, and components, uses real labels and data, supports desktop and mobile, and opens itself in the browser.

## Common questions

**Do the visuals replace the prose?**
No: each visual sits next to the short text it supports.

**Does the artifact survive the conversation?**
The HTML file is a real file on disk, opened for you, so it does. The inline views live in the chat.

## It's working if

- You understood the point faster from the visual than from the paragraph it replaced.
- The artifact fits on one screen and explains one thing.
- The agent did not build an application when a sketch would do.
- The prose around it stayed brief.

## Where it fits

A reach-for-it-anytime standalone.
It explains what is; [prototype](https://aihero.dev/skills-prototype) answers a design question with runnable code.
The router for the whole set lives at [ask-matt](https://aihero.dev/skills-ask-matt).
