# Scoring

Score each area from 1 to 10 with one line of evidence from the profile. 3, 6 and 9 are anchors.

| Area | 3 | 6 | 9 |
|---|---|---|---|
| Presentation | No profile page or pins | Profile page, pins and contacts | Target role and best work clear in seconds |
| Relevance | Little matches the target role | Some featured work matches | Featured work answers the role's main requirements |
| Range | One kind of exercise | Several kinds of project | Different problems, each finished |
| Evidence | Claims with nothing to check | Code backs most claims | Code, demo and measured results back them |
| Code quality | Build output, dead files | Readable and organised | Consistent, reviewed, easy to change |
| Security | Secrets or private material exposed | No obvious exposure | Secrets handled, access controlled, scanning on |
| Testing | None | Some tests that run | Meaningful tests in CI |
| Documentation | No README | What it does and how to run it | Also decisions, limits and the person's role |

## Weights (percent)

| Area | AI / ML | Web / back end / mobile | Data |
|---|---|---|---|
| Presentation | 10 | 10 | 10 |
| Relevance | 20 | 20 | 20 |
| Range | 10 | 10 | 10 |
| Evidence | 20 | 15 | 20 |
| Code quality | 15 | 15 | 10 |
| Security | 10 | 10 | 10 |
| Testing | 10 | 15 | 5 |
| Documentation | 5 | 5 | 15 |

Overall = the weighted average, to the nearest half point. For another role, say which weights you chose. If a secret or private material is exposed, cap the overall score at 5 until it is fixed. Use the same weights before and after. Say the score is a judgement, not a measurement.
