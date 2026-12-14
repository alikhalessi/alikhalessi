# Visual SDD Canvas — research case study

**Status:** research-oriented engineering prototype. MSc thesis direction, not a completed or validated thesis.

[Source repository](https://github.com/alikhalessi/Visual-SDD-Canvas-GPT) · [Engineering roadmap](https://github.com/alikhalessi/Visual-SDD-Canvas-GPT/blob/main/docs/ROADMAP.md) · [Release record](https://github.com/alikhalessi/Visual-SDD-Canvas-GPT/blob/main/docs/SPRINT_10_RELEASE_RECORD.md)

## Research problem

Rapid AI-assisted software development can leave non-technical stakeholders unable to inspect, understand or influence the specifications that guide implementation. Visual SDD explores whether a reviewable specification environment can make intent, traceability and change impact more accessible.

## Proposed research question

How can visual and structured-text representations of equivalent software specifications support non-technical stakeholder comprehension, participation and oversight in AI-assisted software engineering?

This is a working research direction, not a finalized protocol.

## Architecture and governance

```mermaid
flowchart LR
  A[Stakeholder intent] --> B[Versioned specification]
  B --> C[Human review]
  C --> D[Technical plan and tasks]
  D --> E[Evidence-linked implementation handoff]
  E --> F[Traceability and evaluation]
  B --> G[Change impact]
  G --> C
```

Conceptual diagram, not a guarantee of implemented or production-verified behavior. The roadmap describes a single underlying model with business-review and engineering views, structured-text comparison and deterministic export. Approval is revision-bound and missing or stale evidence must remain distinguishable from verified evidence.

## Verified documentary baseline

The [Sprint 10 owner-authorized release record](https://github.com/alikhalessi/Visual-SDD-Canvas-GPT/blob/main/docs/SPRINT_10_RELEASE_RECORD.md) identifies merged PR #7 and reports candidate CI passing 265 Node checks, 9 Python checks, adapter self-test, typecheck/build and 76 browser results. These are counts reported by the project's release documentation, not independently rerun for this portfolio. See [PR #7](https://github.com/alikhalessi/Visual-SDD-Canvas-GPT/pull/7) for final release verification. Later open PRs are proposals, not merged results.

## Evaluation and limitations

Engineering test success is not evidence that stakeholders understand specifications better. A future empirical study should compare equivalent visual and textual conditions, define comprehension and task-success measures, account for participant experience and report limitations. Local review history is not an authenticated signature; the handoff does not itself execute a runner. Physical-phone and screen-reader-user studies remain unclaimed in the release record.

## Reproducibility

Start with the exact source revision and release documentation. Follow the [repository setup](https://github.com/alikhalessi/Visual-SDD-Canvas-GPT#development) and inspect the [CI workflow](https://github.com/alikhalessi/Visual-SDD-Canvas-GPT/blob/main/.github/workflows/ci.yml). Use synthetic data and non-production credentials. Do not treat expiring CI artifacts as a permanent archive.

## Attribution and scope

This page summarizes public repository evidence. It does not expose private project material, assert sole authorship of generated code, grant a new license or alter the project's release/deployment workflow.
