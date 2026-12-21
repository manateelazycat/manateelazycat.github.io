---
layout: post
title: SoloSpec VS DSpine
categories: [AI]
---

昨天看到英伟达发布了 SoloSpec，号称和 DFlash2 的对标性能是 3.6 VS 2.5

今天早上拿着 SoloSpec 和 DSpine 对比了一下，SoloSpec 的草稿接受率比 DSpine 高 18%

但是 DSpine 每步读 1 遍 27B + 4GB 草稿仅 79 ms；而 Two-Pass SoloSpec 每轮要读 2 遍完整 27B 权重 + 2 遍 BF16 lm_head，单轮高达 170 ms（2.16×）

所以，在 Qwen 3.8 27B 模型下，DSpine 依然是最佳的草稿模型，SoloSpec 的性能还不如 DSpine
