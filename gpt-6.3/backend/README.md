# Service changes

[中文](README.zh-CN.md) · [Home](../../README.md)

[GPT-6.3 Astra](../README.md)

**Astra Low was sufficient for both bounded tasks.** Each configuration passed both attempts on each task. The first task tested a server-side input boundary, including misleading metadata and conflicting writes. The second required a query change and browser integration. Its elapsed time includes both layers. The tasks ran in fresh sessions with the same checks for each configuration.

| Configuration | Server only · seconds / USD | Integration · seconds / USD |
|---|---:|---:|
| GPT-6.2 Astra Low | 119.1 / 0.446 | 165.9 / 0.783 |
| GPT-6.3 Astra Low | 111.5 / 0.404 | 163.9 / 0.679 |
| GPT-6.3 Astra Medium | 137.0 / 0.458 | 210.6 / 0.758 |
| GPT-6.3 Astra High | 237.4 / 0.745 | 378.3 / 1.622 |
| GPT-6.2 Sol High | 201.4 / 0.211 | 475.0 / 0.423 |

Each cell reports mean elapsed seconds and mean estimated API-equivalent USD per implementation, including agent self-checks. Independent grading and orchestration are excluded. Sol High had the lowest estimated cost here. Two attempts per task cannot establish a reliable speed ranking. No subscription usage was measured.

**Separate longitudinal check.** On the earlier cross-layer task with explicit acceptance criteria, GPT-6.3 Astra Low passed 3/3, matching the historical GPT-6.2 Low result. Medium went from 3/3 to 2/3. One path buffered a response until completion. Historical conditions differ. A separate blind review of an earlier change found 3/7 reference issues with each of GPT-6.3 Low and Medium, and 2/7 with High. One change cannot establish a general reviewer ranking. Check observable timing and recovery independently.
