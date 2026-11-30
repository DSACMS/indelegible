# Working in Indelegible

Indelegible is a documentation harness, not an agent runtime. This file owns all
standing agent instructions, lifecycle, routing and recovery guidance.
[README.md](README.md) introduces the purpose and principles. The human's grant
authorizes work; these documents and their links grant no new access or execution.

[Authority](#authority-and-artifact-owners) · [References](#adopted-references) ·
[Task paths](#choose-a-task-path) ·
[Lifecycle](#develop-substantial-work) · [Review](#review-correct-and-converge) ·
[Maintenance](#maintain-a-closed-feature) · [Actors](#actors-and-routing) ·
[Continuation](#complete-and-continue)

## Scope and preservation

Inspect the actual branch, HEAD, staged, unstaged and untracked state before edits.
Preserve unrelated work, including staged work. Do not reset, clean, stash or
overwrite it to simplify a task. Isolate authorized changes. Stop dependent work
when safe separation is impossible; continue other work within the grant.

Keep changes small and readable. Use complete thoughts, concrete names and direct
explanations. Do not add runtime machinery, dependencies, Skills, plugins, workflows
or generalized interfaces speculatively. This repository needs no installation,
application build or product suite. A link or readable sibling is not permission
to inspect it. Keep filesystem, network and external-target access within the
human's explicit boundaries; never discover credentials to make progress.

Stage explicit paths or selected hunks, inspect the complete staged diff and
whitespace, and commit only when authorized. Use Conventional Commit subjects.
Preserve both original Git histories and `Tier2-outbound-full`. Local commit
authority grants no push, remote change, tags, releases or history rewriting.
Do not restore removed outbound scaffolding merely because it exists in history.

## Authority and artifact owners

| Owner | Governs |
| --- | --- |
| Human task grant and attributed decisions | Goal, permitted stages, access, consequential choices, checks, commits and stopping boundary. |
| This file | Standing workflow, preservation, actors and continuation. |
| README and participation policies | Project principles, contribution terms, conduct and reporting. |
| Feature `spec.md` | Approved behavior, scope, exclusions and acceptance witnesses. |
| Feature `plan.md` | Approved architecture within the specification. |
| Feature `tasks.md` | Bounded work, dependencies, phases and task evidence. |
| Feature `reviews.md` and `validation.md`, when needed | Exact reviewed candidates, current dispositions, original findings and actual validation results. |

Use `specs/NNN-feature-name/` for substantial features. Choose an unused identifier
from actual repository state; numbering creates no work or authority. Keep a short
current disposition beside the feature artifacts so historical pending text is
read alongside its superseding decision. Preserve reviewed bytes through Git or a
retained snapshot and digest. A later disposition must identify what it supersedes.

Approved requirements cannot be rewritten to justify an implementation. Plans
cannot change product requirements; tasks cannot change architecture or acceptance.
If authorities conflict, expose the conflict and stop dependent work. Record new
human decisions with their source and limits in the artifact they govern.
Reviewer recommendations do not resolve missing consequential authority.

Prompts carry new intent, authority, changes and evidence pointers. The repository
carries established decisions and sanitized evidence. Materialize necessary exact
inputs; a plausible summary cannot replace a missing original. Reducing repeated
context reconstruction must preserve the detail people need to understand the work.

## Adopted references

The commissioning human adopts [GitHub Spec Kit](https://github.com/github/spec-kit)
as the current SDD reference. Its separation of user needs, technical planning and
dependency-aware tasks informs this workflow and the artifact outlines. It is a
GitHub toolkit, not a universal or foundation-governed SDD standard. This repository
uses the conventions without installing Spec Kit, providing its commands or
importing its template directory, constitution file or automation.

The comparison used revision `490cd299f4a6143d090fb006a6446832603fdc38`.
Spec Kit's [evolution guide](https://github.com/github/spec-kit/blob/490cd299f4a6143d090fb006a6446832603fdc38/docs/how-to/evolving-specs.md)
distinguishes a defect from changed intent; its
[persistence guide](https://github.com/github/spec-kit/blob/490cd299f4a6143d090fb006a6446832603fdc38/docs/how-to/persisting-specs.md)
leaves retention conventions to the team. Here, demonstrated libyears practice
informs frozen independent reviews, attributed execution grants and preservation
of closed feature contracts. The shortfall taxonomy below governs the response to
failure. Spec Kit's broader philosophy about debugging through specification
changes does not justify rewriting a contract to accept faulty implementation.

Spec Kit's convergence command can append corrective tasks. Indelegible uses a
read-only independent assessment followed by separately recorded, authorized
correction. Required evidence and review coverage remain explicit; no automatic
generation, model equivalence or efficiency guarantee is adopted.

[AGENTS.md](https://agents.md/) is the adopted repository-instruction entry format;
it does not prescribe this SDD lifecycle. [Agent Skills](https://agentskills.io/specification)
is the future packaging reference for reusable procedures, whose instruction file
is named `SKILL.md`. Packaging is deferred below; no skill is required to use the
current harness. Libyears-derived practice, these adopted conventions and local
adaptations have distinct provenance; their combination remains experimental.

## Choose a task path

A small editorial correction may use one issue or short task record and an
appropriate check. Record five things: question and actual input; authority;
limits and stop; acceptance; and current state, including protected unrelated work.
Do not manufacture a specification, plan and task graph for a determined edit.

Substantial uncertain work follows discovery, specification, planning, task
decomposition, authorized implementation, review and convergence. Use the
[artifact outlines](templates/README.md) as prompts, omitting inapplicable filler.
They are blank outlines, not approved feature decisions or additional workflow.
Bounded maintenance can combine these stages in one record.

A grant may cover several stages or one dependency-ready phase. An approved
artifact alone does not authorize execution. Conversely, internal quality gates
are not automatic requests for renewed human permission. Continue through required
reviews and determined corrections when the existing grant covers the next step.
Stop for new consequential scope, architecture, policy, security, access or
publication decisions, or an explicitly human-owned gate. Continue independent
authorized work that does not need the missing decision.

## Develop substantial work

### Discover the useful question

Start from a person's question and an actual input. Ask: **For this real input,
what minimum evidence and smallest bounded capability would produce a useful
result?** Inspect existing behavior, decisions and available evidence. Identify
alternatives, exclusions and unresolved consequential choices before designing.

Keep observations, assumptions, alternatives and open decisions in an existing
issue or scoped discovery note; `discovery.md` beside a feature is an option.
End discovery with a bounded recommendation to proceed, clarify, defer or stop,
the evidence behind it and the decision owner. Record human selection where it is
consequential. A selected outcome and the next stage's grant allow specification;
a promising idea alone does not. No separate discovery file is mandatory.

State the claim and its minimum sufficient evidence. An inventory of declarations,
for example, does not establish what was deployed. Keep optional stronger assurance
separate. Do not weaken the evidence standard to obtain a positive result.

Classify shortfalls before proposing a specification or configuration change.
Mixed or unknown causes stay visible.

| Class | Meaning and response |
| --- | --- |
| Evidence | Necessary facts are absent or insufficient. Seek the smallest admissible input; do not guess it. |
| Policy | Approved rules exclude the case or need a new decision. Identify the rule and human choice. |
| Defect | Behavior violates the approved contract. Compare expected and actual behavior and correct within authority. |
| Resource Ceiling | A bounded allowance prevented completion. Identify the exhausted limit and unfinished work before proposing a change. |

Classification grants no new access, policy or resource allowance. Missing
bookkeeping need not block work that does not depend on it; missing necessary
authority or safety evidence blocks the dependent action.

### Specify, clarify and review

Write the user outcome, actual input, scope and exclusions in `spec.md`. Give
requirements stable identifiers and finite observable acceptance witnesses,
including material refusals and failures. Separate proposed checks from results.
Record consequential decisions, unresolved questions and who can resolve them.

Freeze the specification for independent review of completeness, ambiguity,
evidence sufficiency and boundary behavior. Resolve consequential choices through
the human; correct determined gaps within authority. Record the current disposition
and focused verification before proceeding to a stage that requires approval.

### Plan and review architecture

In `plan.md`, map the approved requirements to concrete components or document
owners, data/evidence flow, interfaces and integration boundaries. Describe material
failure behavior, compatibility, security/privacy limits and validation strategy.
For documentation, architecture may simply assign each concept one file owner.
Avoid a general framework when a direct change suffices.

Freeze the plan for independent architecture review. Check traceability to the
specification, feasibility, boundary enforcement and failure paths. A planning
witness shows how a claim could be checked; it is not a passed implementation test.
Resolve material findings before decomposition that relies on the plan.

### Decompose and review the task graph

In `tasks.md`, give each task an identifier, requirement/plan references, bounded
change, predecessors, phase, checks and completion evidence. Include documentation,
integration and review checkpoints where needed. Check that the graph is acyclic
and each acceptance obligation has an owner. Table order alone creates no readiness.

Freeze the graph for independent review of coverage, sequencing, safe intermediate
states and checkpoint placement. Keep optional checks out of required predecessor
chains unless authority makes them required. Record approval separately from the
human grant to execute a task or phase.

### Implement dependency-ready work

Recover the approved contract, plan, graph and execution grant. Execute only tasks
whose required predecessors are complete and whose phase is authorized. Work
sequentially unless parallel execution is explicitly granted and ownership can be
separated safely. Keep unrelated cleanup out. Do not cross into the next phase by
momentum; continue automatically only where the grant already covers it.

Add behavioral checks with changes. Begin with the narrow relevant checks and
include regressions for shared behavior. At material integration or phase
boundaries, run the applicable broader checks and independent checkpoints defined
by the plan. Mark a task complete only when its acceptance evidence exists.
Make coherent local commits within the granted boundary; no fixed commit count
or new test framework is required.

For this documentation repository, read changed passages continuously and check
local links/anchors, scope, attribution, applicable notices and staged whitespace.
Check metadata facts separately from parsing and schema compliance. Reuse prior
evidence only when its exact candidate and relevant assumptions remain unchanged.
When secret checks are authorized, distinguish current content from committed
history; record the installed scanner, rules, refs, candidate, findings and limits.
Do not install tooling or promise hosted checks to satisfy a template example.

Validate the ordinary user's path as well as the specified expert path, using
authorized real inputs when required. For a documentation task, follow the links
and instructions a newcomer would use. Record expected and observed results.
Specification/test convergence and useful outcomes are separate questions. A
negative answer or an evidence gap can be useful without satisfying a positive
acceptance criterion. External validation needs its own access and execution grant.

## Review, correct and converge

Self-audit prepares a candidate; it is not independent review. Freeze a commit or
preserved snapshot before assigning a fresh non-author reviewer. Supply the scope,
authority, exact exceptional restrictions, stop conditions, underlying evidence
and completion obligations. The reviewer inspects actual artifacts and recovers
truncated reads before claiming coverage.

Keep three dimensions separate: inspected coverage, findings and verdict.

| Verdict | Meaning |
| --- | --- |
| APPROVE | Assigned coverage is complete with sufficient evidence and no unresolved material finding for that gate. |
| REVISE | Validated findings require correction. A partial review can still establish a real finding. |
| INCOMPLETE | Required coverage or evidence is missing; approval is not established. This alone establishes no product defect. |

Validate findings against the controlling contract and underlying evidence.
Preserve original findings and failed or incomplete attempts. Record rejected
findings with reasons. Make a bounded correction, run focused regressions, freeze
again and obtain fresh focused non-author verification. Check relevant collateral
obligations; focused closure is not a new full audit. New consequential choices
return to the human; determined corrections continue within the grant.

At convergence, reconcile requirements, plan, tasks, implementation, checks,
documentation, review coverage and unresolved findings. Positive slices cannot
overrule a validated material finding elsewhere. Require the specified evidence,
not a vote or author confidence. Stop when required obligations are resolved
within scope or the next action needs new authority. Record remaining limitations
and ordinary-user usefulness separately from contract conformance.

Assess the frozen candidate read-only and record gaps before changing it. Necessary
missing evidence or unfinished required review prevents a convergence claim;
completing the inspection alone does not establish acceptance. Route findings into
the correction loop above, preserving the original assessment and the new candidate.

## Maintain a closed feature

A closed feature retains its historical contract and results. When a real input
reveals a material issue, reference that contract in `maintenance/descriptive-name.md`
or an existing scoped issue. Classify the shortfall and describe the smallest
correction, affected requirements, ordered work and regression witnesses. Several
stages can share that record; a larger correction may use a maintenance directory.

Implement within authority, preserve findings, obtain proportionate focused review
and verify collateral behavior. Change requirements only through an attributed
new decision with explicit supersession; do not retroactively reopen or rewrite
completed feature history. After useful work, consider which procedures cost more
than they help. Do not turn optional observations into new mandatory machinery.

## Actors and routing

For consequential steps, identify who observes, decides, acts and verifies, and
where the result is retained. Assign actions to actors able and authorized to do them.

| Actor | Responsibility and limit |
| --- | --- |
| Human Authority | Chooses intent, consequential scope, acceptable risk, exceptions, access and publication within their authority. Approval cannot create missing evidence. |
| Author/Orchestrator | Recovers state, prepares authorized work, arranges supported reviews, validates findings and reconciles the whole gate. Self-review remains separate. |
| Fresh Independent Reviewer | Inspects a frozen candidate and sources within assigned coverage; reports findings, completion and verdict. Agreement grants no product or publication authority. |
| Conversational Synthesis | Connects evidence and interpretation. Attribute it separately from authoring, execution and verification. |

Capability is what an actor can do; authority is what it may do. A prepared command
does not establish execution, and execution does not alone verify the intended
result. A prompt cannot create a fresh parent context. Use an actually available
fresh reviewer mechanism, such as a new child context, when independence is needed.
A fresh child does not establish filesystem isolation. Compaction is not a fresh
review. Requested model/settings are not observed telemetry; report unavailable
configuration and isolation limits honestly.

Route by the evidence needed, not model prestige. Keep readable obligations,
accessible models, smaller review assignments, alternate reviewers and humans
available without weakening acceptance or claiming model equivalence. Decompose
broad reviews when useful, preserve missing coverage and reconcile interactions.
Delegation and parallel work need applicable authority; this guidance grants no
standing fan-out. Let authorized actors exchange determined results without making
the human a routine message relay.

If an agent reaches a resource ceiling before completing review, preserve the
candidate, inspected coverage, findings and remaining obligations. Continue through
smaller assignments or an alternate or human reviewer within authority. If that
requires a new allowance or appointment, identify that specific human decision.
The required gate remains open until its evidence exists; one exhausted attempt
neither establishes a product defect nor permanently excludes the work from review.

## Complete and continue

Report what someone can now understand or do, actual checks and limits, review
disposition, exact commit and working state, preserved unrelated work, and the next
authorized action or decision. Publication and hosted execution are separate from
local preparation. By default, prepare locally and leave publication to the human;
a bounded explicit delegation must name the destination, candidate, operations and
checks. Observe actual remote refs and hosted results only after execution.

For Indelegible's selected lowest-risk publication route, the commissioning human
is Tier2 Authority, sole qualified engineer reviewer, OSPO approver and repository
administrator. One human review and OSPO approval suffice; no additional engineer
or institutional approver is required. The human reviews each new candidate,
publishes after approval and handles applicable admin actions afterward. Agent
review supplies preparation evidence and never impersonates that disposition.
There are no owned hosted jobs to await. A material scope/risk change requires
reassessing this route; it does not silently acquire the old outbound apparatus.

Before interruption or continuation, recover and retain these answers with pointers:

1. What was authorized and prohibited, by whom and within which limits?
2. What candidate and staged, unstaged and untracked working state actually exist?
3. What is prepared versus verified, and which checks and reviews actually ran?
4. Which findings, missing evidence and unrelated work must be preserved?
5. What is the next dependency-ready authorized action and stopping boundary?

Find answers in current instructions, the grant, feature/task artifacts, review
dispositions and actual state. A read-only recovery reports the next step without
executing it. Do not infer success from an artifact's presence or reconstruct
missing observations. Routine restart, context loss and task-number changes do not
revoke a recovered grant or require repeated permission.

Keep canonical decisions and sanitized evidence with their scoped owners. Necessary
private operational references belong in authorized repository-associated storage
with verified availability and exclusion from tracking. Name it in the handoff.
Do not assume a particular Git-directory layout, helper or schema transfers to
another repository. Local durability is not backup or permission to retain secrets.
Exclude credentials, trust material, private paths and real operational handoffs
from shared examples. Use temporary scratch only for recreatable work.

Observation is optional and proportionate. Collect extra observations only when
useful and with informed participation. Preserve original versus derived
evidence, human-supplied facts, actual results, corrections and unknowns. Leave
unavailable runtime/model/credit telemetry unavailable. Waiting is not necessarily
active work, and account readings are not exact task billing. Never score people
from help requests or claim causal savings from a successful continuation.

## Deferred work

After this methodology is reviewed, consider a separately authorized extraction
of libyears development procedures, followed by packaging reusable Indelegible
procedures using the Agent Skills specification. These are deferred possibilities,
not approved implementation tasks or evidence that the packaging works. Keep the
workflow here until a later grant selects what to extract and how to maintain it.
