# Assertion Catalogue - Layout and Attribute Schema

Reference for the catalogue `/to-assertions` produces.
One catalogue covers one scope - a single system spec, or a single work-item ticket.
It has a header, a contract section, and a walkthrough section.

## Catalogue layout

```
# Assertions - <scope>

**Source:** <spec path or ticket id/URL>
**Seams under assertion:** <the seams /to-spec chose>

## Contract predicates (integration)
C1 ... Cn

## Walkthrough predicates (end-to-end)
E1 ... En
```

Header attributes:

- **Scope** - `system "<spec-title>"` or `work-item "<ticket-title>"`. One catalogue is exactly one scope.
- **Source** - the spec path or ticket id/URL this catalogue verifies.
- **Seams under assertion** - the seams `/to-spec` chose; every predicate names one of them.

## Contract predicate attributes (integration tier)

| Attribute | What it holds |
|---|---|
| **id** | `C<n>`, continuous within the scope. |
| **seam** | the two components and the typed interface agreement between them. |
| **delivery semantic** | the semantic exercised: success, empty-valid, malformed, duplicate-idempotent, degradation, ordering, or concurrency. |
| **input** | the request or state that drives the seam, carrying the outlier value when the semantic is an outlier. |
| **observable** | the exact result the contract must yield: precise status, shape, and count of side effects. |
| **yields** | the integration-tier test that mechanises it. |

A contract predicate reads: *given `<input>` at `<seam>`, exercising `<delivery semantic>`, the contract yields `<observable>`.*

## Walkthrough predicate attributes (e2e tier)

| Attribute | What it holds |
|---|---|
| **id** | `E<n>`, continuous within the scope. |
| **grounds** | the spec user story or implementation decision this path proves. |
| **entry seam** | where the input enters the system. |
| **input** | the object at the value: every type attribute set to a stated value. |
| **live edge** | the system's outer boundary and what sits there - the third party or real target, and the mode it runs in. `none` when the path is self-contained. Nothing inside this edge is substituted. |
| **path** | the ordered components on the path; for each, the branch it takes for this input and the state change it makes. |
| **terminal** | the exact end state: node/edge/row counts, field values, provenance. |
| **observed** | the interaction driven and the artifact read back: the request issued, the query run, and what it returned. |
| **yields** | the e2e-tier test that mechanises it. |

A walkthrough predicate reads: *grounding `<spec path>`, input `<object>` entering at `<entry seam>` flows `<path, with each component's branch and state change>` and terminates in `<exact quantities>`, observed by `<the interaction driven and the artifact read back>`.*

## Precision bar (both kinds)

- Quantities are exact: "one Order, count stays one on replay", never "an order is created".
- Values are literal: the input's attributes and the terminal's field values are stated, not described.
- A walkthrough's quantities are read back from the live store by a named query, and its **live edge** is declared even when it is `none`.
- Expected values come from the spec, never recomputed the way the code computes them (a value the code derives is a tautology that can never disagree with the code).

See [REFERENCES.md](REFERENCES.md) for two worked catalogues and the tests they yield.
