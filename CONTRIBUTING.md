# Contributing to Indelegible

Help make the next person's work easier to understand. We welcome clearer
instructions, corrections to facts or links, and improvements to the task and
recovery conventions. Explain the question your contribution helps someone answer.

## Make a small contribution

Read the [README](README.md) first. Its [task outline](README.md#begin-one-useful-task)
can help you choose one useful result and keep the change within an agreed scope.
If the scope is unclear, ask in an
[issue](https://github.com/DSACMS/indelegible/issues) before expanding the work.

1. Start a short-lived branch from `main`. You can use a fork if you do not have
   write access. Inspect the working state and preserve unrelated changes.
2. Edit the files needed for the question. Follow the README's
   [readability principles](README.md#principles), and link to shared guidance
   instead of copying it.
3. Check the result and open a focused pull request against `main`. Explain the
   problem, the resulting behavior and the checks you actually performed. Use
   Conventional Commit subjects.

For substantial uncertain work, use the
[development lifecycle](AGENTS.md#develop-substantial-work) and
[artifact outlines](templates/README.md). Standing workflow and recovery instructions
live in AGENTS.md; keep decisions for a feature in its own scoped artifacts.

The [pull request template](.github/PULL_REQUEST_TEMPLATE.md) asks for scope,
checks, limits and AI assistance. An existing issue or task record can hold the
details; link to it rather than repeat it.

## Check your change

Use an ordinary editor. The repository has no build, package installation or
project linter. Read the changed passages from start to finish and check that a
newcomer can find the next action.

Follow the [applicable checks](AGENTS.md#implement-dependency-ready-work) for
local links, scope, notices, metadata and whitespace. Current-content and
committed-history secret checks have different scopes. Use available installed
tools within the task grant; this repository supplies no validator or scheduled
job. A file's presence alone does not establish meaningful content.

## Review and publication

Follow the [review and correction instructions](AGENTS.md#review-correct-and-converge).
Reviewers inspect the actual candidate against its purpose, scope and evidence.
Publication is separate from local preparation. The
[selected human publication route](AGENTS.md#complete-and-continue) remains one
qualified human engineer review and OSPO approval. Agent review does not supply
the human disposition. There are no owned hosted jobs or package releases.

## Ask for help

Use [issues](https://github.com/DSACMS/indelegible/issues) for public questions and
project feedback. [COMMUNITY.md](COMMUNITY.md) explains who maintains the work and
how to participate. Follow the [Code of Conduct](CODE_OF_CONDUCT.md).

Use [SECURITY.md](SECURITY.md) to report sensitive security concerns. Keep
credentials, private paths, personal data and operational handoffs out of public
issues and pull requests.

## AI assistance

AI tools are welcome in a contribution workflow. You remain responsible for the
work you submit. Disclose AI assistance explicitly in your pull request description.

### Recommended uses

Use AI to understand existing code or explore possible solutions. It can also help
translate or proofread comments and pull request descriptions. When using it for
that writing, keep the wording as close as possible to what you originally wrote.

### Uses we do not recommend

We do not recommend letting external AI bots or agents interact directly with the
project by creating issues, opening pull requests or posting comments.

We do not recommend submitting generated code you cannot explain line by line to
a developer. We also discourage using output before understanding it and verifying
the approach.

Avoid a pull request where prompting takes less effort than reviewing the result
would take a maintainer. Maintainers can run prompts and tools themselves; a
contribution should justify the review work it asks of them.

We also discourage using AI to spread contributions across many projects. Engage
deeply with one or two projects so your work benefits from understanding their
needs.

## Policies

We adhere to the [CMS Open Source Policy](https://github.com/CMSGov/cms-open-source-policy).
For policy questions, contact [opensource@cms.hhs.gov](mailto:opensource@cms.hhs.gov).
The [security and responsible disclosure policy](SECURITY.md) gives the CMS
reporting channel and its acknowledgement commitment.

## Public domain

This project is in the public domain within the United States, and copyright and related rights in the work worldwide are waived through the [CC0 1.0 Universal public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/) as indicated in [LICENSE](LICENSE).

All contributions to this project will be released under the CC0 dedication. By submitting a pull request or issue, you are agreeing to comply with this waiver of copyright interest.

Source adaptation: [preserved source attribution](https://github.com/DSACMS/indelegible/blob/832da47760ba993f202e22a6f0e7a2803b80959c/PROVENANCE.md#standard-policy-adaptation).
