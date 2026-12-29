# [图解 DeepSeek-R1](https://newsletter.languagemodels.co/p/the-illustrated-deepseek-r1/)（第 12 章的拓展阅读）

第 12 章介绍了构建和微调模型的常用技术，包括语言建模、监督微调和偏好微调。本章主要讨论非推理模型，并演示如何自己动手微调模型。

DeepSeek-R1 的发布出人意料。这款开放权重的推理大语言模型能与 OpenAI 的 o1 模型媲美，产生了巨大影响。

《[图解 DeepSeek-R1](https://newsletter.languagemodels.co/p/the-illustrated-deepseek-r1/)》介绍了这个模型及其训练过程，逐步讲解团队如何让模型具备如此出色的能力。

有趣的是，模型采用基于规则的验证器来检查推理结果是否符合特定标准，例如检查生成的代码能否实际编译通过。

<a href="https://newsletter.languagemodels.co/p/the-illustrated-deepseek-r1/"><img alt="图解 DeepSeek-R1插图 1" src="../images/bonus_deepseek1.png" width="70%" height="70%"></a>

模型采用[混合专家架构](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mixture-of-experts)，规模相当大。它有 256 个专家，每次激活其中 8 个。

<a href="https://newsletter.languagemodels.co/p/the-illustrated-deepseek-r1/"><img alt="图解 DeepSeek-R1插图 2" src="../images/bonus_deepseek2.png" width="70%" height="70%"></a>
