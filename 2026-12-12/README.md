# GPT-6.3 Astra · 2026-12-12

[中文](#中文) · [English](#english) · [CSV](runs.csv) · [Decision guide · 选档指南](../)

55 implementations + 78 fresh read-only reviews. The [service](../backend/) and [browser](../frontend/) reports overlap this dataset. Historical v1 rows, workflow experiments and visual trials are separate.

55 份实现与 78 份新会话只读审查。前后端分项报告与本批数据重叠。历史 v1、工作流和视觉实验另计。

### Implementation · 编码

| GPT | Admin · 通过 | Mean seconds / USD · 平均秒数与美元 | Explicit TTS · 六项全过 | Mean minutes / USD · 平均分钟与美元 |
|---|---:|---:|---:|---:|
| 6.2 Astra Low | 8/8 | 115 / 0.490 | 3/3 (v1) | 11.1 / 2.92 |
| 6.2 Astra Medium | — | — | 3/3 (v1) | 12.7 / 3.52 |
| 6.3 Astra Low | 8/8 | 119 / 0.441 | 3/3 | 9.9 / 2.515 |
| 6.3 Astra Medium | 8/8 | 161 / 0.559 | 2/3 | 12.3 / 3.411 |
| 6.3 Astra High | 8/8 | 297 / 1.103 | — | — |
| 6.2 Sol High | 8/8 | 346 / 0.358 | 2/3 | 19.8 / 1.341 |

### Review · 已知问题命中次数

| GPT | Small · 小改动 | Expanded · 完整改动植入缺陷 | History · 历史改动 | TTS · 语音 | History mean seconds / USD · 历史审查均值 |
|---|---:|---:|---:|---:|---:|
| 6.2 Astra Low | — | 20/22 | 4/6 | — | 96 / 0.673 |
| 6.3 Astra Low | 13/13 | 20/22 | 4/6 | 3/7 | 85 / 0.558 |
| 6.3 Astra Medium | 13/13 | 20/22 | 5/6 | 3/7 | 116 / 0.929 |
| 6.3 Astra High | 13/13 | 20/22 | 6/6 | 2/7 | 239 / 2.117 |
| 6.2 Sol High | 13/13 | 20/22 | 4/6 | 1/7 | 236 / 0.507 |
| 6.2 Sol Max | 13/13 | 20/22 | 4/6 | 2/7 | 501 / 0.782 |

## 中文

**日常编码。** 接口联动、页面重新激活后的请求时序、文件大小限制、跨页多选导出各做两次。五组全过，无法按正确率排名。6.3 Low 平均比 Medium 少等 42 秒。对可排队的批量任务，Sol High 每份估价低约 19%，平均多等 227 秒。两代 Low 只差约四秒，环境差异足以影响排序。

**复杂度上升时先找不确定点。** 语音任务横跨 SDK、后台任务、数据库和浏览器。沿用 [v1 六项验收](../#baseline-for-future-models)，Low 三次都过。Medium 有一次等到整段生成完才返回，Sol High 有一次已收到音频却没按时播放。只给“快速试听、重启恢复”并要求先列清单时，Low 和 Sol High 各三份，均无一同时做到提前播放和重开选用。包含一份 Sol 超时快照，去掉它结论相同。简报未要求的体验不算违约，计划步骤也不同。

把“快且可恢复”写成“上游仍在生成时，点击后七秒内播放进度超过 0.08 秒。关闭编辑器再打开，能找到并应用原任务。服务被强杀重启后沿用原 ID 完成”。若仍有调用方契约冲突，让 Medium 追踪各入口并写出最小失败用例。只有各部分能独立验收、写入互不干扰时才考虑并行。

**审查。** 历史组只有三个问题，各看两遍。拉开差距的是点击和路由监听重复触发同一请求，Low、Medium、High 分别命中 0、1、2 次。另一项按实际构建行为修正答案后统一重评，剔除后仍为 2/4、3/4、4/4。High 在语音题漏掉了 Low 和 Medium 找到的永久错误无限重试。默认一次独立 Medium，高风险直接 High，要求给出触发条件、调用链和错误结果。修复前验证反例，修复后同时回归正常路径。权限与事务等选档依据是失败后果，本批未逐类实测。

**工作流与视觉。** [三轮工作流实验](https://github.com/jizhi0v0/duo-updater/tree/main/bench/workflows)首轮仅 1/22 真正委派。第二轮终版自动验收 18/18，严格复核仅 3/18，放宽争议舍入条件为 4/18。第三轮契约检查前置和后置均为 3/3，追加边界检查后各 2/3。优先补反例。另一个页面由同一人评分，Low 首版和自改均为 6/10，独立盲比中 Medium 审查后由 Low 修改得 7，High 审查后由 Low 修改得 6。单页偏好不能预测审美能力。明确哪些暂缓功能仍需占位，用窄屏截图和真实点击验收。

## English

**Routine implementation.** Each configuration ran four tasks twice each, covering integration, stale callbacks after page reactivation, upload limits and cross-page selection with export. All passed. Astra 6.3 Low saved 42 seconds on average over Medium. For batch work, Sol High cost about 19% less than 6.3 Low and took 227 seconds longer. Four seconds between Low generations is too small to establish a speed advantage across environments.

**Increasing complexity.** Low passed all three explicit [six-check TTS runs](../#baseline-for-future-models) across SDK, worker, database and browser. One Medium implementation waited for complete audio. One Sol High implementation delivered bytes without timely playback. With a short brief and a separate planning step, neither Low nor Sol High delivered both early playback and reuse after reopening in any of three attempts each. Excluding one timed-out Sol snapshot leaves the conclusion unchanged. Unstated expectations were exploratory.

Specify the observable behavior. While the provider is still generating, playback must advance past 0.08 seconds within seven seconds of clicking. Reopen the editor and apply the original result. Kill and restart the service and verify completion under the same ID. If callers still disagree, ask Medium to trace each entry point and isolate a failing case. Delegate only when writes are independent and each part can be verified separately.

**Review.** Three historical issues were scored twice each. A click and a route listener issuing duplicate requests explained the entire gap. Low, Medium and High caught it zero, one and two times. Removing another item rescored after checking the build configuration leaves 2/4, 3/4 and 4/4. High missed an infinite retry on permanent errors that Low and Medium caught in TTS. Use one fresh Medium review by default. Go directly to High when failure is costly. Authorization and transaction guidance reflects risk judgment. Ask for the trigger, call path and wrong outcome. Verify each finding and retest normal behavior after fixing it.

**Workflow and visuals.** In [three workflow experiments](https://github.com/jizhi0v0/duo-updater/tree/main/bench/workflows), only 1/22 first-round runs delegated. Round two passed 18/18 automated checks at final handoff but only 3/18 strict judgments, or 4/18 allowing disputed rounding. Checking contracts early and late each scored 3/3 then 2/3 after boundary probes. Invest in counterexamples. On one additional page, one rater gave Low 6/10 before and after self-revision. Blind comparison of Low revisions after Medium and High review yielded 7 and 6 respectively. This measures one preference. Specify reserved space for deferred features, inspect narrow screenshots and test actual clicks.

## Data notes · 数据口径

- A–D = admin tasks in the order above. T = explicit, U = brief. Six behavior columns follow v1 order. Recorded results include fixture adjustments. 1/0 means yes/no. Blank means unscored. A–D 按上文顺序，T 明确题面，U 简报。六列行为按 v1 顺序，含夹具适配后的记录。1/0 表示是/否，空白未计分。
- Sum hits per model within each group. Small includes a clean control. Expanded and history repeat each diff twice. All missed one unspecified protocol literal twice. No overall precision estimate. 各组按模型累加命中次数。小改动含干净对照，完整与历史组各审两遍。完整组均漏掉未明示的协议字面值两次。无法估算总体精确率。
- USD estimates cover the measured session, excluding external acceptance and human work. Subscription usage unknown. Private fixtures omitted. Repeated runs measure variability on the same tasks. 美元为单次会话估价，不含外部验收和人工，未测订阅额度。未公开私有夹具。同题重复仅反映波动。
