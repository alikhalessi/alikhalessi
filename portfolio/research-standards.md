# Research artifact documentation checklist

Use this checklist for future repository-specific documentation. A checked item must correspond to an actual artifact or verified result.

| Area | Evidence to record |
| --- | --- |
| Scope | Research question, intended use, project stage and non-goals |
| Provenance | Author and contributor roles; AI assistance disclosure grounded in actual records |
| Methods | Data source, license/permission, sampling, preprocessing, baselines, metrics and experimental design |
| Execution | Exact Git commit, dependency versions, environment, commands, random seeds where applicable |
| Results | Dated outputs, evaluation counts, failed cases and comparison limitations |
| Reproduction | Available data and unavailable data, compute requirements, expected outputs, independent rerun status |
| Safety | No secrets, participant data or private artifacts; review generated reports and logs before publication |
| Citation | CITATION.cff or citation text only after authorship and citation scope are confirmed |
| Licensing | Do not add a license without rights and institutional permission |
| Review | Human review of diff, claims, links, tests and side effects before merging |

## Code review workflow

1. Read the goal, scope and acceptance criteria of the pull request.
2. Inspect Files changed and identify behavior, security, correctness and documentation implications.
3. Distinguish blocking defects from questions and optional suggestions.
4. Ask for concrete evidence where claims are unsupported.
5. Check CI results and relevant manual tests; a green check does not prove unrelated properties.
6. Submit a review with clear reasons. A self-review is not independent peer review.

Learning resources: [GitHub Skills: Review pull requests](https://github.com/skills/review-pull-requests) and [Google Engineering Practices: code review](https://google.github.io/eng-practices/review/reviewer/).
