---
name: cockpit-workflow
description: The project-agnostic workflow graphs and loop-engine primitives the cockpit serializes into each worker's first prompt. Use when authoring a worker's first prompt.
metadata:
  opencode/autoinvoke: false
---

# Cockpit Workflow skill

The project-agnostic generation graphs and loop-engine primitives the cockpit
serializes into each worker's first `kind: prompt`. Load this skill only when
authoring a worker's first prompt; never for fleet decisions (that is
`cockpit-manage`).

## Workflow graphs

A graph is one line of phases joined by `->`; copy the chosen line verbatim
into the first prompt and keep it a single line. Each phase token names the
skill the worker loads for that phase (one skill per phase, de-duplicated, in
order). The token `grill` expands to `grill-with-docs`: the worker always
operates in a worktree, so the interview is the stateful variant that retains
what it learns in `CONTEXT.md` and ADRs.

The canonical macro graph is the default for a full ticket:

    grill -> to-spec -> to-tickets -> to-assertions -> implement -> code-review

### Heavy work: wayfinder first, prototype after grilling

Work too big or too foggy to see the path to the end: investigate the route
beforehand with `wayfinder` (charts the way as decision tickets, resolved one
at a time - decisions, not deliverables), then grill the idea, then answer the
runnable questions with a `prototype` before any planning:

    wayfinder -> grill -> prototype -> to-spec -> to-tickets -> to-assertions -> implement -> code-review

### Splitting a ticket

A ticket that grows during grilling may be broken down into further smaller
tickets; each smaller ticket is addressed singularly, with its own first
prompt and its own session, worked blockers-first:

    (per ticket) grill -> to-spec -> to-tickets -> to-assertions -> implement -> code-review

### Light work

Work that is quite light does not need grilling or ticketing. Go straight to
implementation and close with review:

    implement -> code-review

## Project architecture and domain-modelling grounding

The first prompt grounds the worker in the project's architecture and domain
model before the graph runs - a standing section, serialized by the cockpit
alongside the graph line and the named skills:

- **Deep modules**: a well-designed codebase has one or more deep modules;
  each module carries a `CONTEXT.md` documenting its language, boundaries, and
  decisions.
- **Multiple modules**: when there are several, a `CONTEXT-MAP.md` at the repo
  root maps the contexts and where each lives.
- **Domain model**: each `CONTEXT.md` documents the project glossary, and that
  vocabulary must be used ubiquitously - tickets, code, messages, and reviews
  all speak it. Challenge any term that conflicts with it.
- **Architectural decision records**: hard-to-reverse decisions are recorded
  as ADRs. System-wide decisions live in `docs/adr/` at the repo root;
  context-specific decisions live in each module's `docs/adr/`. Follow
  recorded ADRs and record new ones the moment a decision hardens.

## Loop-engine primitives

- ledger: the worker's state ledger lives in its worktree; the cockpit reads
  the truth from disk, never from memory.
- constraints: the loop is bounded by the agent's mode (`readonly` may
  inspect, report, triage, dispatch verifiers; `mutating` may write, still
  bound by the denylist) and by the command catalog.
- verifier: a dispatched-in-place reviewer child that signs its verdict with
  parent id plus tag, so every verdict traces to the reviewer that produced
  it.