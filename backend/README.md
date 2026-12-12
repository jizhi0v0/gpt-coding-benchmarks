# Service changes · 服务端改动

[English](#english) · [中文](#中文)

## English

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

## 中文

**这两道范围明确的题，Astra Low 都能完成。** 每组每题各跑两次，全部通过。第一题检验服务端输入边界，覆盖元数据失真和写入冲突。第二题同时改查询与浏览器交互，耗时涵盖两端。每次使用新会话，同题各组接受相同检查。

上表依次列出纯服务端与跨端集成的单次平均秒数和 API 理论美元费用，包含开发者自测，不含独立验收和总控。Sol High 在这里估价最低。每题两次不足以确定稳定速度排名。没有测量订阅额度。

**单独回看历史题。** 早期跨端题明确给出验收条件后，GPT-6.3 Astra Low 通过 3/3，与历史 GPT-6.2 Low 相同。Medium 从 3/3 到 2/3，一条路径等到响应完成才输出。历史条件不同。另一项针对旧改动的匿名审查中，GPT-6.3 Low 和 Medium 各命中 3/7 个参考问题，High 命中 2/7。单个改动不足以给审查模型排总名次。建议独立核对用户可观察到的时序和恢复行为。
