# [图解 Stable Diffusion](https://jalammar.github.io/illustrated-stable-diffusion/)（第 9 章的拓展阅读）

第 9 章介绍了视觉 Transformer（ViT），并探讨如何用 CLIP 对文本和图像进行联合建模。我们演示了如何用 CLIP 将图像引入文本模型，让模型既能对文本进行“推理”，也能对图像进行“推理”。

也可以反过来用 CLIP 将文本引入视觉模型，让输入的文字指导模型生成图像。

《[图解 Stable Diffusion](https://jalammar.github.io/illustrated-stable-diffusion/)》延续了书中直观的图解风格，讲解 CLIP 在稳定扩散模型中的作用。

<a href="https://jalammar.github.io/illustrated-stable-diffusion/"><img alt="图解 Stable Diffusion插图 1" src="../images/bonus_sd.png" width="50%" height="50%"></a>

指南进一步展示了 Stable Diffusion 的内部工作原理，说明它如何结合 CLIP 与先进的扩散模型，根据文本提示生成高质量图像。

<a href="https://jalammar.github.io/illustrated-stable-diffusion/"><img alt="图解 Stable Diffusion插图 2" src="../images/bonus_sd1.png" width="50%" height="50%"></a>

本书主要讲解文本生成，而生成图像的过程与之有许多相通之处。随着越来越多的架构、技术和方法应用于不同领域和模态，这篇指南为第 9 章提供了很好的补充。
