# [图解混合专家模型](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mixture-of-experts)（第 3 章的拓展阅读）

第 3 章介绍了传统 Transformer 解码器的基础知识和工作原理，还涉及高效注意力、位置嵌入的最新进展等进阶主题。

近年来，混合专家模型越来越受关注，书中没有详细讨论它。这种方法通过引入多个各有所长的子网络，也就是“专家”，来增强 Transformer 解码器。

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mixture-of-experts"><img alt="图解混合专家模型插图 1" src="../images/bonus_moe.png" width="50%" height="50%"></a>

《[图解混合专家模型（MoE）](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mixture-of-experts)》展示了 MoE 模型如何根据输入动态选择最合适的专家，从而更高效地处理多种语言任务。

文章还把讨论延伸到了视觉语言模型。

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mixture-of-experts"><img alt="图解混合专家模型插图 2" src="../images/bonus_vmoe.png" width="50%" height="50%"></a>

结合第 3 章讲解的解码器基础知识，你很快就能掌握混合专家模型。它看起来复杂，实际运用起来却很直观。
