---
layout: post
title: DeepSeek Looped 技术实测
categories: [AI]
---

最近流行的 Looped 技术，很多大 V 说可以增强 DeepSeek 的智力，我测试了，思考时间确实可以减少 22％。

但是智商没有这些大 V 说的那么神，LiveCodeBench 测试只相对于原生版本多做对一道题。

代价却是单流解码能力从 169 TPS 骤降到 140 TPS。

这个买卖不划算，我花了 48 小时的 Token 帮大家祛魅了。

Looped 技术本质是用多花点算力时间来换更深的虚拟层数和推理深度，这种技术还是模型原生训练好，后天强制加只会增加潜在的不稳定性。
