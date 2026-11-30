# Scoped artifact outlines

Use these outlines for work that needs them. Copy relevant headings into the
feature or maintenance location named in [AGENTS.md](../AGENTS.md#authority-and-artifact-owners).
AGENTS.md owns the workflow and approval rules. These outlines contain no feature
decisions, completed checks or execution grants. Omit inapplicable filler.

## Discovery — existing issue or optional discovery.md

- **Question and boundary:** Person, actual input, useful result, authorized
  investigation, exclusions and stopping condition.
- **Evidence and alternatives:** Observed facts and their sources, assumptions,
  competing approaches, missing evidence and minimum sufficient witnesses.
- **Decisions:** Consequential questions, decision owners and attributed answers.
- **Disposition:** Proceed, clarify, defer or stop, with reasons, selected scope
  and the next permitted stage. A recommendation is distinct from authorization.

## Specification — spec.md

- **Status and authority:** Draft or approved candidate; task grant and decision
  sources; review/current disposition pointer; next permitted stage and stop.
- **Question and actual input:** Person, problem, supplied evidence and useful
  outcome. Baseline behavior and preserved compatibility.
- **Scope and exclusions:** What is supported, refused and outside the change.
- **Requirements:** Stable R identifiers, observable behavior, material failure
  paths, privacy/security boundaries and limits on claims.
- **Acceptance:** Finite AC identifiers mapped to requirements. For each, name
  the input, action, expected observation and required witness. Distinguish
  ordinary-user evidence, contract checks and optional stronger assurance.
- **Decisions and open questions:** Alternatives, attributed decisions with
  rationale, unresolved consequential choices and their decision owner.

## Technical plan — plan.md

- **Status and authority:** Exact approved specification and review disposition;
  planning grant, unresolved decisions and next gate.
- **Owners and boundaries:** Concrete components or document owners and their
  responsibilities; requirement-to-owner mapping.
- **Design:** Data/evidence flow, interfaces, integration and compatibility.
  Material failure/refusal behavior, security/privacy and resource boundaries.
- **Verification design:** Requirement/AC-to-check mapping, input assumptions,
  ordinary-user validation and collateral regressions. Required and optional
  evidence, integration checkpoints and access still needed.
- **Decisions:** Architecture choices, rejected alternatives and unresolved gaps.

## Task graph — tasks.md

- **Status and authority:** Exact spec/plan and their dispositions; graph review;
  separately granted execution phase, allowed actions and hard stop.

| ID | Requirement/plan reference | Bounded change | Predecessors | Phase | Acceptance/check | State/evidence |
| --- | --- | --- | --- | --- | --- | --- |

For each task, include affected owners, checks and observable completion evidence.
Use explicit integration and independent-review checkpoint tasks where needed.
Keep actual commands/results and candidate identities beside completed work or
link to the feature's validation record. An unchecked box is not evidence.

## Feature review and validation records

Use `reviews.md` and, when useful, `validation.md` beside the feature artifacts.
These records can remain short. Review dispositions can also identify preserved
reports rather than copying them repeatedly.

| Review gate and frozen candidate | Assigned/inspected coverage | Original findings and limits | Verdict | Correction candidate and focused verification | Current disposition |
| --- | --- | --- | --- | --- | --- |

| Claim/AC | Candidate and input | Required or optional | Command/action and actor | Actual observation and retained evidence | Limits/remaining gap |
| --- | --- | --- | --- | --- | --- |

## Bounded maintenance — maintenance/descriptive-name.md

- **Question and authority:** Actual input, authorized correction, limits and stop.
- **Closed baseline:** Contract, completed result and evidence being maintained.
- **Shortfall:** Evidence, Policy, Defect or Resource Ceiling; expected versus
  observed result and any mixed/unknown cause.
- **Correction design:** Smallest supported change, affected requirements and
  owners, failure behavior and consequential decisions if needed.
- **Ordered work:** Dependencies, checks, regression witnesses and checkpoints.
- **Review and closure:** Original findings, correction candidates, actual
  validation, focused review/current disposition and collateral coverage.
- **Continuation:** Working state, protected work, next authorized action and
  publication boundary. Explicit supersession for any approved contract change.
