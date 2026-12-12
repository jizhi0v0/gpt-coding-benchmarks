# GPT coding benchmarks

[中文](README.zh-CN.md)

**Start with GPT-6.3 Astra Low for implementation. Use Medium for a fresh review and High for high-risk changes.** Define observable success before choosing a higher effort level.

| Situation | Suggested workflow |
|---|---|
| Bounded features, fixes and integrations | Low implements and tests. Verify the user journey. |
| Ambiguous brief | Specify timing, identity and expected state after failure. |
| Conflicting contracts or elusive failures | Use Medium to isolate the conflict and produce a failing case. |
| Routine review | Give a fresh Medium reviewer the brief, diff and verified facts. |
| Authorization, irreversible writes, transactions or shared async state | Go straight to High for review. Verify findings and retest fixes. |

Choose effort by uncertainty and consequences. File count alone is a poor guide. Switching effort mid-task was not tested.

## Studies

- [GPT-6.3 Astra](gpt-6.3/README.md) · [Frontend](gpt-6.3/frontend/README.md) · [Backend](gpt-6.3/backend/README.md) · [133 runs](gpt-6.3/runs.csv)
- [GPT-6.2 Astra & Sol](gpt-6.2/README.md) · 31 implementations, 4 reviews
