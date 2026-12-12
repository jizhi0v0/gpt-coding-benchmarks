# GPT-6.3 Astra · 2026-12-12

[中文](README.zh-CN.md) · [Home](../README.md)

[CSV](runs.csv) · [Backend](backend/README.md) · [Frontend](frontend/README.md)

55 implementations + 78 fresh read-only reviews. The service and browser reports overlap this dataset. Historical v1 rows, workflow experiments and visual trials are separate.

## Implementation

| GPT | Admin | Mean seconds / USD | Explicit TTS | Mean minutes / USD |
|---|---:|---:|---:|---:|
| 6.2 Astra Low | 8/8 | 115 / 0.490 | 3/3 (v1) | 11.1 / 2.92 |
| 6.2 Astra Medium | — | — | 3/3 (v1) | 12.7 / 3.52 |
| 6.3 Astra Low | 8/8 | 119 / 0.441 | 3/3 | 9.9 / 2.515 |
| 6.3 Astra Medium | 8/8 | 161 / 0.559 | 2/3 | 12.3 / 3.411 |
| 6.3 Astra High | 8/8 | 297 / 1.103 | — | — |
| 6.2 Sol High | 8/8 | 346 / 0.358 | 2/3 | 19.8 / 1.341 |

## Review

| GPT | Small | Expanded | History | TTS | History mean seconds / USD |
|---|---:|---:|---:|---:|---:|
| 6.2 Astra Low | — | 20/22 | 4/6 | — | 96 / 0.673 |
| 6.3 Astra Low | 13/13 | 20/22 | 4/6 | 3/7 | 85 / 0.558 |
| 6.3 Astra Medium | 13/13 | 20/22 | 5/6 | 3/7 | 116 / 0.929 |
| 6.3 Astra High | 13/13 | 20/22 | 6/6 | 2/7 | 239 / 2.117 |
| 6.2 Sol High | 13/13 | 20/22 | 4/6 | 1/7 | 236 / 0.507 |
| 6.2 Sol Max | 13/13 | 20/22 | 4/6 | 2/7 | 501 / 0.782 |

## Choosing effort

**Routine implementation.** Each configuration ran four tasks twice each, covering integration, stale callbacks after page reactivation, upload limits and cross-page selection with export. All passed. Astra 6.3 Low saved 42 seconds on average over Medium. For batch work, Sol High cost about 19% less than 6.3 Low and took 227 seconds longer. Four seconds between Low generations is too small to establish a speed advantage across environments.

**Increasing complexity.** Low passed all three explicit [six-check TTS runs](../gpt-6.2/README.md#baseline-for-future-models) across SDK, worker, database and browser. One Medium implementation waited for complete audio. One Sol High implementation delivered bytes without timely playback. With a short brief and a separate planning step, neither Low nor Sol High delivered both early playback and reuse after reopening in any of three attempts each. Excluding one timed-out Sol snapshot leaves the conclusion unchanged. Unstated expectations were exploratory.

Specify the observable behavior. While the provider is still generating, playback must advance past 0.08 seconds within seven seconds of clicking. Reopen the editor and apply the original result. Kill and restart the service and verify completion under the same ID. If callers still disagree, ask Medium to trace each entry point and isolate a failing case. Delegate only when writes are independent and each part can be verified separately.

**Review.** Three historical issues were scored twice each. A click and a route listener issuing duplicate requests explained the entire gap. Low, Medium and High caught it zero, one and two times. Removing another item rescored after checking the build configuration leaves 2/4, 3/4 and 4/4. High missed an infinite retry on permanent errors that Low and Medium caught in TTS. Use one fresh Medium review by default. Go directly to High when failure is costly. Authorization and transaction guidance reflects risk judgment. Ask for the trigger, call path and wrong outcome. Verify each finding and retest normal behavior after fixing it.

**Workflow and visuals.** In [three workflow experiments](https://github.com/jizhi0v0/duo-updater/tree/main/bench/workflows), only 1/22 first-round runs delegated. Round two passed 18/18 automated checks at final handoff but only 3/18 strict judgments, or 4/18 allowing disputed rounding. Checking contracts early and late each scored 3/3 then 2/3 after boundary probes. Invest in counterexamples. On one additional page, one rater gave Low 6/10 before and after self-revision. Blind comparison of Low revisions after Medium and High review yielded 7 and 6 respectively. This measures one preference. Specify reserved space for deferred features, inspect narrow screenshots and test actual clicks.

## Data notes

- A–D = admin tasks in the order above. T = explicit, U = brief. Six behavior columns follow v1 order. Recorded results include fixture adjustments. 1/0 means yes/no. Blank means unscored.
- Sum hits per model within each group. Small includes a clean control. Expanded and history repeat each diff twice. All missed one unspecified protocol literal twice. No overall precision estimate.
- USD estimates cover the measured session, excluding external acceptance and human work. Subscription usage unknown. Private fixtures omitted. Repeated runs measure variability on the same tasks.
