# Indelegible

**Leave the next person enough to continue.**

A conversation helps us find our way. A repository helps someone follow.

Indelegible is a collection of practices for keeping agent-assisted software work
understandable. It helps people preserve the purpose of a change, the decisions
behind it, and the evidence needed to carry it forward.

The next person may be a new contributor. They may be a longtime maintainer.
They may be you, returning tomorrow.

## Use the harness

Start with one change someone already needs. [AGENTS.md](AGENTS.md) holds the
operating instructions: a small-task path, a substantial development lifecycle,
review and recovery. The [artifact outlines](templates/README.md) help you write a
specification, plan, task graph or bounded maintenance record when the work needs
one. There is no runtime, installation or hosted workflow to set up.

Our mission is to help people understand, direct and continue the work. Our vision
is that someone who was absent can make the next safe change without reconstructing
the original conversation. Indelegible treats that understanding as part of the work.

CMS Open Source Program Office owns and internally maintains the project within
CMS/OHTP/OSPG. Indelegible optimizes for human context: the understanding, agency
and continuity a person needs to carry work forward. These are design commitments,
not measured gains.

[Begin a task](#begin-one-useful-task) · [Principles](#principles) ·
[Evidence and limits](#evidence-and-limits) · [Participate](#participation) ·
[Origin and sources](#origin-and-sources)

## Begin one useful task

Choose a small, real question. An instruction may leave a contributor unsure which
action is allowed next. Begin with that instruction and the answer they need.
Describe a result someone can judge, using the input and minimum evidence needed
to answer the question. A partial or negative answer can still help someone decide
what to do next.

The [small-task path](AGENTS.md#choose-a-task-path) uses five fields in an existing
issue or task note: question and input, authority, limits and stop, acceptance, and
current state. It gives a determined edit enough structure without creating a set
of empty process files.

For substantial uncertain work, follow the
[development lifecycle](AGENTS.md#develop-substantial-work). Approved requirements
belong in the feature's specification. Its plan carries architecture; its tasks
carry ordered execution work. Reviews and validation evidence stay with that
feature. The standing instructions explain how to move through those stages
within the human's grant.

When returning to interrupted work, use the
[continuation questions](AGENTS.md#complete-and-continue) to recover actual state
and the next authorized action. You do not need the original conversation to find
the recorded decisions. A missing decision or observation must still be identified.

## Principles

The reader's attention is part of the project's budget. Conserve it while
preserving correctness, security and accountable choice. A shortcut that leaves
someone else with unexplained maintenance is a cost to account for.

### Keep decisions with the work

A decision should survive the conversation that produced it. Human-readable
requirements, approved decisions and sanitized evidence give the next person
something they can inspect and challenge. When code, decisions and evidence
disagree, the disagreement matters.

New prompts can carry intent, changes and evidence pointers. Promptextual
minimization means reducing repeated context reconstruction. It preserves the
detail and original inputs people need to understand the work.

### Make the work readable

Write for the least experienced maintainer reasonably expected to work on the
project. Direct explanations, descriptive names and visible reasons make a change
easier to maintain. Give an abstraction a job before giving it a home.

Readable work includes the evidence behind a claim. A dependency inventory, for
example, may show which declarations were found. That alone does not show what
was built or deployed. A useful answer states its limits as clearly as its result.

### Give people meaningful control

Human oversight should give people control they can exercise. People choose the
goal, set limits and make consequential decisions. A bounded grant lets capable
actors carry routine work forward without repeated permission or message relay.

Understanding, authority, evidence and execution do different jobs. Understanding
helps someone judge a change. Authority permits an action. Evidence supports a
claim about what happened. A prepared command is still only prepared until it runs.
The [actor guidance](AGENTS.md#actors-and-routing) makes those responsibilities
explicit.

### Ask whether the result is useful

Report what someone can now understand or do. A result can meet its specification
and pass tests while leaving the original question unanswered. Minimum sufficient
evidence for one claim may be inadequate for a stronger claim.

The operating instructions turn these distinctions into practical questions:
[what kind of shortfall occurred](AGENTS.md#discover-the-useful-question),
[what review established](AGENTS.md#review-correct-and-converge), and
[when a closed feature needs maintenance](AGENTS.md#maintain-a-closed-feature).

### Keep participation accessible

People have different resources. Readable obligations and smaller review
assignments can give another contributor, model or human a way to continue the
same work. Accessible routes still owe the required evidence; their availability
does not establish model equivalence.

The harness has a maintenance cost too. Its documents should help people act and
understand. Retiring unnecessary ceremony is part of maintaining it. Humanic
development names this emphasis on understanding, agency and continuity.
Maintainerware describes work produced through the approach; contribunomics is
broader than this harness. These are working terms, without claims of a formal
taxonomy, novelty or community adoption.

## Evidence and limits

The practices draw on bounded experience building libyears and earlier fictional
recovery witnesses. Those witnesses supported narrow comprehension reports and
matching inventories. They did not enforce isolation, exclude temporary writes or
undisclosed reads, or execute an interrupted product task. Complete tool traces
were unavailable; hashes alone did not authenticate capture order or first-response
status.

This guidance does not establish general portability, execution safety, causal
effectiveness, measured attention savings or comparative cost. Real-task usefulness
and net coordination burden remain experimental. A file layout or scoped review
cannot guarantee continuity or comprehension.

## Participation

CMS OSPO maintains Indelegible. Ask public questions through
[issues](https://github.com/DSACMS/indelegible/issues), or propose a focused pull
request against `main`. [CONTRIBUTING.md](CONTRIBUTING.md) explains the contribution
path and AI-use policy. [COMMUNITY.md](COMMUNITY.md) describes participation and
responsibility. Participants follow the [Code of Conduct](CODE_OF_CONDUCT.md).

For policy or conduct questions, contact
[opensource@cms.hhs.gov](mailto:opensource@cms.hhs.gov). [SECURITY.md](SECURITY.md)
gives the CMS reporting channel and disclosure policy for sensitive concerns.
Keep private information out of public issues.

## Origin and sources

Indelegible grew from practices recorded while building libyears. The initial
extraction used revision `616f14e67b25c4935fb77bf4c16acc96e7cb0226`. The lifecycle
and recovery guidance now in AGENTS.md also adapts `AGENTS.md`, `SDD_WORKFLOW.md`,
`AGENT_ROUTING.md` and `observations/README.md` at
`a055a965d19cf7cdd1760bf03c46b5eed78a7f5f`. Feature 004/005 review and retrospective
records and `maintenance/nuget-repository-sources/` informed the adaptation.
Later NuGet, Maven and SBOM experience informed the principles. Libyears is an
originating case study, not a dependency or governing instruction source. Its
adapted material was dedicated under CC0-1.0; [LICENSE](LICENSE) retains that
notice's substantive text.

`Tier2-outbound-full` at `832da47760ba993f202e22a6f0e7a2803b80959c` preserves the
fuller edition's provenance, historical original, recovery handout, frozen synthetic
evidence and outbound proposals. Main selectively restores participation documents
and metadata while keeping one standing workflow in AGENTS.md. Ordinary harness
use needs only the current files. The human authorized distribution of the
historical original under CC0; no original date or sole authorship is inferred.

### Standard sources

The participation documents adapt verified repo-scaffolder templates at
`172e445ce022d98d06b457ca03a0a5cb8e4b1dad`, restored through the preserved edition.
Their CMS reporting channel, AI-use recommendations, conduct provisions and
Contributor Covenant/USDS/Justice40 credits retain their adopted meaning. These
are retained sources, not a new verification of today's external policies.
We adhere to the [CMS Open Source Policy](https://github.com/CMSGov/cms-open-source-policy/blob/f4b95dfeaf823c7f28df7b3db89d75c6ce86dc30/Policy.md).

[code.json](code.json) uses CMS schema 2.1.0 from gov-codejson revision
`06c7d5083f7dd7ecef0240fb7baa7453662fd583`. CMS OSPO ownership, internal maintenance,
FISMA Low, group CMS/OHTP/OSPG, laborHours 10, contract number 0, related system
libyears and AI inventory ID 0 were supplied by the commissioning human. Labor is
an attributed value, not a measured COCOMO result. The retained forks count is the
prior inventory snapshot, not a fresh usage measurement. No validation software
or hosted automation is supplied by this repository.

## Public domain

This project is in the public domain within the United States, and copyright and related rights in the work worldwide are waived through the [CC0 1.0 Universal public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/) as indicated in [LICENSE](LICENSE).

All contributions to this project will be released under the CC0 dedication. By submitting a pull request or issue, you are agreeing to comply with this waiver of copyright interest.
