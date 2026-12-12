# Browser implementation and review

[中文](README.zh-CN.md) · [Home](../../README.md)

[GPT-6.3 Astra](../README.md)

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
