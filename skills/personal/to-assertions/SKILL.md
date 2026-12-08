---
name: to-assertions
description: Project a spec or ticket into a catalogue of integration and end-to-end verification predicates, then mechanise them as tests in the separate integration/e2e tier - never in the red/green unit loop.
disable-model-invocation: true
metadata:
  opencode/autoinvoke: false
---

# To Assertions

Project an implementation **spec** (from `/to-spec`) or a **ticket** (from `/to-tickets`) into **verification predicates** - checkable claims about the produced system - then mechanise each as a test in the integration and e2e tiers.

A predicate is binary: it holds or it does not, on evidence, and it names a precise quantity rather than a vibe. This skill produces both kinds: **contract** predicates over the interface agreement between components, and **walkthrough** predicates that trace one full path through the system from the spec. It sits after `/to-spec` and `/to-tickets` in the workflow and consumes their output.

The issue tracker, domain glossary, and test tiers should have been provided to you - run `/setup-matt-pocock-skills` if not.

## Process

### 1. Gather the source of truth and fix the scope

Fetch the reference passed as an argument (a spec path, an issue number or URL) and read its full body and comments; otherwise work from the conversation.
Read the spec's Implementation Decisions, Testing Decisions, and the **seams** `/to-spec` chose - predicates attach at those seams, and an existing seam is reused before a new one is proposed.

One invocation covers one scope: a system spec yields system-level predicates; a ticket (with its own spec, if it has one) yields work-item predicates for that slice alone.

### 2. Ground in the produced components

Read the real interfaces, types, and delivery semantics of the components the predicates will range over, so each predicate is contextualised on what was actually built, in the domain glossary's vocabulary.
A predicate that could have been written without opening the code is too shallow to catch a defect.

### 3. Write the contract predicates (integration)

Start from the **interface agreement**: the typed boundary between the components under test, and what each side promises across it.

Enumerate the **delivery semantics** widely - every way the contract is exercised, not the happy path alone:

- the success shape;
- empty-but-valid, where a zero result is a result and not a failure;
- malformed, partial, or out-of-range input;
- duplicate or replayed calls, where idempotency means twice yields the same one effect;
- degradation, where a collaborator error resolves to an empty-or-error result rather than a crash;
- ordering, concurrency, and barrier conditions wherever the contract promises them.

Assert the contract holds under each, and reserve the sharpest predicates for the **outliers** that unfold unexpected executions: the empty that reads as failure, the filter that goes vacuously empty, the null that must degrade not crash, the retry that must converge.
Name the exact observable - the precise status, the exact shape, the exact count of side effects (one node, not "some"; run twice, count stays one).

### 4. Write the walkthrough predicates (end-to-end) - the deep ones

A **walkthrough** is one full traced path from the system's entry seam to its observable outcome, grounded in the spec's user stories and decisions, not in the code.

A walkthrough runs **live**: the deployed system executes at runtime state, every component the spec owns is the real one, and every quantity is read back out of the real datastore it was written to.
The one substitution it may carry is its **live edge** - the system's outer boundary, where a third party or a real target sits - and the predicate names that edge and the mode it runs in.
A path that substitutes anything inside its live edge is a simulation, not a walkthrough; keep it, but move it to the contract tier where the seam it actually exercises lives.

This is the category that matters most; specify each to a depth a skeptical reader could replay by hand:

- **Input to the value**: the exact object with every type attribute set to a stated value - not "a valid order" but the order with these fields holding these values.
- **Data flow and lifecycle**: what each component on the path receives and emits, and where state is created, mutated, persisted, and retired as the input travels.
- **The decision tree of each component**: the branch it takes for this specific input and why - the gate that routes on a zero return, the writer that matches an existing node rather than creating one, the guard that drops an out-of-contract item.
- **Terminal quantities**: the exact end state - precise node and edge counts, exact field values, exact provenance - stated to the "18 items, 9 of them consuming, 0 orphaned" level, never "some" or "several".
- **Observed artifacts**: the concrete interaction driven and the artifact read back - the request actually issued, the query actually run, and the rows, nodes, or files it returned. A quantity nobody queried is a quantity nobody verified.

Cover the spec's paths exhaustively: every user story and implementation decision in scope is exercised by at least one walkthrough.

### 5. Quiz the user

Present the catalogue as a numbered list (use the template below). Ask:

- Does every seam that matters carry a predicate, and is each predicate at a confirmed seam?
- Are the walkthroughs precise to the attribute value, and do the terminal quantities match what the spec implies?
- Which outlier executions are still unnamed?

A live walkthrough usually cannot bootstrap itself.
Before asking, work out what each one needs to stand up that only the operator can supply - the target at its live edge, credentials or an account, a seeded fixture, a sandbox tenant, the known surface the expected quantities are read from - and ask for each by name, one targeted question per missing item rather than a blanket request for setup.

Iterate until the user approves the catalogue.
A walkthrough whose bootstrap data is still unanswered is not mechanisable; carry it as blocked rather than substituting the missing input with a double.

### 6. Mechanise and attach

For each approved predicate, write one test at its seam: contract predicates in the integration tier, walkthroughs in the e2e tier.
A walkthrough test stands the deployed stack up and drives it through its entry seam, rather than importing components and wiring them by hand; its assertions read the terminal quantities back out of the live store.
Take every expected value from the spec (an independent source of truth), never recomputed the way the code computes it - an expected value the code derives is a tautology that can never disagree with the code.
Run the tier once to confirm each test collects and executes and fails for its predicate's reason (the path is not built yet) rather than erroring on a broken fixture.

Record the operator-supplied bootstrap values in the test beside the assertions they feed, and validate each one at setup so a stale credential, an unreachable target, or a fixture whose surface has drifted from the stated quantities fails loudly as a bad input, before the walkthrough runs.
That data is the walkthrough's other suspect: when one goes red, the input is as likely the cause as the system, so establish which before reporting a defect.

Attach the approved catalogue where the workflow can see it - an assertions section or comment on the spec or ticket issue, or appended to the local `.scratch` ticket file - so the verification contract sits beside the work it gates.
The executable tests live in the repo test tree.
Do not close or otherwise modify the parent spec or ticket beyond attaching the catalogue.

## Assertions are the gate, not the loop

Assertions live in the integration and e2e tiers and run only under the verification gate.
The `tdd` red to green loop runs the unit tier alone and never selects them.
This is deliberate: a walkthrough is derived from the spec and stays red until its whole path is built, so inside the red/green loop it would be the horizontal-slicing anti-pattern `tdd` forbids - a wall of imagined-behaviour tests that goes insensitive to real change.
Held in their own tier, those same tests are the specification the loop converges toward, checked once at the gate when the system is claimed done.

## Catalogue layout and predicate attributes

Read [template.md](template.md) before writing the catalogue in step 3 and follow its layout and attribute schema - it is the mandatory shape of the output.
Number predicates continuously per scope (`C1..`, `E1..`) so a mechanised test can cite the predicate id it realises and the verifier can run the catalogue as a checklist.

Optional: if a predicate's shape is unclear or you want a model to imitate, [REFERENCES.md](REFERENCES.md) holds two long worked catalogues with their yielded tests (one B2C ecommerce, one this recon pipeline). It is illustration, not instruction - skip it once the shape is clear, and never treat it as a prerequisite.
