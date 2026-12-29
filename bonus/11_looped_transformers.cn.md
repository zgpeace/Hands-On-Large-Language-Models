# [图解循环 Transformer](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers)（第 3、12 章的拓展阅读）

第 3 章带我们深入了解标准的纯解码器 Transformer 大语言模型。每个词元依次通过一组解码器层，每层都有独立的权重，词元只经过每层一次。过去，提升大语言模型性能通常有两种途径。一种是堆叠更多权重独立的层，这需要更多显存。另一种是在推理时生成更长的推理链。

《[图解循环 Transformer](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers)》用 30 多幅原创图解介绍了第三种方法。循环 Transformer 将层堆栈分为**前奏**（Prelude）、**核心**（Core）和**尾声**（Coda）三个部分。核心部分使用同一组权重反复执行多次。

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers"><img src="../images/bonus_looped1.png" width="60%" alt="循环 Transformer 展开前后的前奏、核心和尾声"></a>

通过反复使用同一组解码器权重，模型可以在固定的序列长度下逐步改善隐藏状态。这种**潜在空间推理**能够增加模型的有效深度和推理时的计算量，同时保持参数占用的内存不变。

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers"><img src="../images/bonus_looped2.png" width="60%" alt="思维链、潜在空间推理和循环 Transformer 的比较"></a>

简单地重复执行解码器层，可能很快就会让隐藏状态偏离原有分布。指南详细解释了现代架构如何在多次循环中保持激活值稳定。例如，**Inkling 2 Mini** 通过重新引入前奏部分的输出，并结合带有秩为 64 的门控机制的块注意力残差来实现这一点。**GLM-5.4** 则为每个词元设置更新门。

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers"><img src="../images/bonus_looped3.png" width="60%" alt="前奏锚点、Inkling 2 Mini 的秩 64 门控和 GLM-5.4 更新门的比较"></a>

指南还深入探讨了循环机制在实际应用中的主要瓶颈之一，即**键值缓存**（KV cache）。它展示了如何通过局部与全局注意力比例为 5∶1 的混合注意力，以及结合局部滑动窗口的共享全局缓存，控制长上下文的内存占用。

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers"><img src="../images/bonus_looped4.png" width="60%" alt="简单循环、Inkling 2 Mini 和 GLM-5.4 的键值缓存策略对比"></a>

这篇图解结合了第 3 章的 Transformer 解码器和键值缓存基础知识，以及第 12 章关于扩展模型能力的思路，让你直观地了解如何通过增加循环深度来提升大语言模型的能力。
