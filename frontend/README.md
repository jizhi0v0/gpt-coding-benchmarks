# Browser implementation and review · 前端实现与审查

[English](#english) · [中文](#中文)

## English

**Functional acceptance.** Each configuration passed 4/4 runs across two tasks with two fresh sessions per task. One exercised stale asynchronous results, the other selection and export. The latter checked the downloaded content but bypassed an obstruction through DOM clicks. Neither task established visual fidelity.

| Configuration | Coding · seconds / USD | Independent review · hits | Review · seconds / USD |
|---|---:|---:|---:|
| GPT-6.2 Astra Low | 87.1 / 0.366 | 4/6 | 96 / 0.673 |
| GPT-6.3 Astra Low | 100.4 / 0.341 | 4/6 | 85 / 0.558 |
| GPT-6.3 Astra Medium | 147.4 / 0.509 | 5/6 | 116 / 0.929 |
| GPT-6.3 Astra High | 285.9 / 1.022 | 6/6 | 239 / 2.117 |
| GPT-6.2 Sol High | 353.6 / 0.399 | 4/6 | 236 / 0.507 |

Means per run include implementation self-checks or the separate read-only review, respectively. USD values are API-equivalent estimates. Subscription consumption was not measured. Review used two historical changes with three reference issues, each assessed twice. One issue was rescored consistently after correcting the expected behavior. Excluding it gives 2/4, 2/4, 3/4, 4/4 and 2/4 in table order. The difference came from one duplicate operation across event sources. Precision remains unknown.

**Separate visual check.** GPT-6.3 Astra Low and Medium each produced one first draft using the same reference image and synthetic data. Neither saw a live preview. We rendered both externally at the reference width and a specified narrower width with no second reference image. At ten text anchors, mean center displacement was 0.78 vs 0.70 CSS pixels at the original size and 4.91 vs 4.58 at the narrower size. One lower row shifted by about 29 vs 34 pixels. Both entered and exited fullscreen by pointer at the narrower size. Low took 109 seconds and Medium 164. These descriptive measurements cover one layout. They cannot predict human revision counts.

Start routine implementation with Low. Consider Medium for independent review and High for interacting asynchronous state. Compare rendered views and test actual clicks before delivery.

## 中文

**功能验收。** 两道题分别涉及异步旧结果与选择导出，每题每组两个新会话，各组均通过 4/4。导出题核对了下载内容，但使用 DOM 点击绕过了遮挡。两题都无法判断视觉还原度。

表格依次为开发平均秒数与理论美元成本、独立审查命中次数、审查平均秒数与理论美元成本。开发含自测，只读审查单列。费用按 API 估算，未测订阅额度。审查使用两份历史改动，三个参考问题各评两次。其中一项修正预期行为后统一重评。去掉这一项，按表格顺序分别为 2/4、2/4、3/4、4/4、2/4。差异来自一个多事件源重复操作问题，无法确定完整精确率。

**单独视觉检查。** GPT-6.3 Astra Low 和 Medium 各用相同参照图与合成数据做了一份首版，均未看到实时预览。统一外部渲染，除原尺寸外还指定了较窄尺寸，未提供第二张参照图。十处文本中心平均偏移在原尺寸为 0.78 和 0.70 CSS 像素，窄尺寸为 4.91 和 4.58。靠下的一行分别偏移约 29 和 34 像素。窄尺寸下两者都能用指针点击进入及退出全屏。Low 用时 109 秒，Medium 164 秒。只有一种布局，描述性指标不能预测人工返工次数。

日常实现可先用 Low，独立审查考虑 Medium，多处异步状态相互影响时考虑 High。交付前对照渲染图，并用真实点击验证。
