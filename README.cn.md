# 大语言模型实战（Hands-On Large Language Models）

[English](README.md) · [得到电子书《图解大模型》](https://www.dedao.cn/ebook/detail?id=bODoM61kAj9Rql84gzG5nVNZopXKY3DqZPAwJLrBmEDv2QPMOyx7a6e1dbPQj2Zd) · [第 1 章学习博客](https://zgpeace.github.io/articles/llm-01/) · [项目梳理](项目梳理.md) · [安装指南](.setup/README.cn.md) · [Mac 依赖适配](.setup/macos.cn.md) · [拓展阅读](bonus/README.cn.md)

<a href="https://www.linkedin.com/in/jalammar/"><img alt="关注 Jay" src="https://img.shields.io/badge/Follow%20Jay-blue.svg?logo=linkedin"></a>
<a href="https://www.linkedin.com/in/mgrootendorst/"><img alt="关注 Maarten" src="https://img.shields.io/badge/Follow%20Maarten-blue.svg?logo=linkedin"></a>
<a href="https://www.deeplearning.ai/short-courses/how-transformer-llms-work/?utm_campaign=handsonllm-launch&utm_medium=partner"><img alt="DeepLearning.AI 配套课程" src="https://img.shields.io/badge/DeepLearning.AI%20Course-NEW!-&labelColor=black&color=red.svg?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAuMDAwMzY1MjgxIC0wLjAwMDE0MDE0MiAzMy4yOSAzMy4xNSI+Cgk8cGF0aCBkPSJNMTYuNjQzIDMzLjE0NWMtMy4yOTIgMC02LjUxLS45NzItOS4yNDYtMi43OTNhMTYuNTg4IDE2LjU4OCAwIDAxLTYuMTMtNy40MzhBMTYuNTA3IDE2LjUwNyAwIDAxLjMyIDEzLjM0YTE2LjU1IDE2LjU1IDAgMDE0LjU1NS04LjQ4NUExNi42NjUgMTYuNjY1IDAgMDExMy4zOTYuMzE4YTE2LjcxIDE2LjcxIDAgMDE5LjYxNi45NDQgMTYuNjI4IDE2LjYyOCAwIDAxNy40NyA2LjEwMyAxNi41MjIgMTYuNTIyIDAgMDEyLjgwNCA5LjIwN2MwIDQuMzk2LTEuNzUzIDguNjEtNC44NzQgMTEuNzE5YTE2LjY4IDE2LjY4IDAgMDEtMTEuNzY5IDQuODU0em0uMTI1LTYuNjI4YzYuOTA2IDAgMTIuNTE3LTUuNjk4IDEyLjUxNy0xMi43MyAwLTcuMDMtNS42MS0xMi43MjUtMTIuNTE3LTEyLjcyNS02LjkwNiAwLTEyLjUxNyA1LjY5OC0xMi41MTcgMTIuNzI1IDAgNy4wMjcgNS42MTEgMTIuNzMgMTIuNTE3IDEyLjczem0tLjEyNS0yLjkxOGMtNi4yODkgMC0xMS4zODYtNC45MjUtMTEuMzg2LTExLjAwMkM1LjI1NyA2LjUyIDEwLjM2IDEuNTkgMTYuNjQzIDEuNTljNi4yODQgMCAxMS4zODYgNC45MyAxMS4zODYgMTEuMDA3cy01LjA5NyAxMS4wMDItMTEuMzg2IDExLjAwMnptLS4yNDItNC41MDhjNC43NyAwIDguNjMzLTMuNjc5IDguNjMzLTguMjE4IDAtNC41MzgtMy44ODUtOC4yMjEtOC42MzMtOC4yMjEtNC43NDcgMC04LjYzMiAzLjY3OS04LjYzMiA4LjIyMSAwIDQuNTQzIDMuODg1IDguMjE4IDguNjMyIDguMjE4eiIgZmlsbD0iI0ZENEE2MSIvPgo8L3N2Zz4="></a>

欢迎！本仓库收录了 [Jay Alammar](https://www.linkedin.com/in/jalammar/) 和 [Maarten Grootendorst](https://www.linkedin.com/in/mgrootendorst/) 合著的《[Hands-On Large Language Models](https://www.amazon.com/Hands-Large-Language-Models-Understanding/dp/1098150961)》中所有示例的代码。我们给这本书起了个有趣的别名。

<p align="center"><b><i>“图解大语言模型”</i></b></p>

全书通过**近 300 幅专门绘制的插图**，带你学习使用大语言模型所需的实用工具和核心概念。

<a href="https://www.amazon.com/Hands-Large-Language-Models-Understanding/dp/1098150961"><img alt="书籍封面" src="images/book_cover.png" width="50%" ></a>

<br>

你可以通过以下渠道获取本书。

* [得到电子书《图解大模型：生成式 AI 原理与实战》](https://www.dedao.cn/ebook/detail?id=bODoM61kAj9Rql84gzG5nVNZopXKY3DqZPAwJLrBmEDv2QPMOyx7a6e1dbPQj2Zd)
* [Amazon](https://www.amazon.com/Hands-Large-Language-Models-Understanding/dp/1098150961)
* [Shroff Publishers（印度）](https://www.shroffpublishers.com/books/computer-science/large-language-models/9789355425522/)
* [O'Reilly](https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/)
* [Kindle](https://www.amazon.com/Hands-Large-Language-Models-Alammar-ebook/dp/B0DGZ46G88/ref=tmm_kin_swatch_0?_encoding=UTF8&qid=&sr=)
* [Barnes and Noble](https://www.barnesandnoble.com/w/hands-on-large-language-models-jay-alammar/1145185960)
* [Goodreads](https://www.goodreads.com/book/show/210408850-hands-on-large-language-models)

## 目录

我们建议在 Google Colab 上运行所有示例，这样配置环境最简单。Google Colab 提供免费的 T4 GPU，显存为 16 GB。我们主要在 Colab 上开发和测试这些示例，因此在这里运行通常最稳定。其他云平台也可以使用。

| 章节 | Notebook |
|---|---|
| [第 1 章　语言模型入门](chapter01/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter01/Chapter%201%20-%20Introduction%20to%20Language%20Models.ipynb) |
| [第 2 章　词元（Token）与嵌入向量](chapter02/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter02/Chapter%202%20-%20Tokens%20and%20Token%20Embeddings.ipynb) |
| [第 3 章　深入理解 Transformer 大语言模型](chapter03/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter03/Chapter%203%20-%20Looking%20Inside%20LLMs.ipynb) |
| [第 4 章　文本分类](chapter04/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter04/Chapter%204%20-%20Text%20Classification.ipynb) |
| [第 5 章　文本聚类与主题建模](chapter05/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter05/Chapter%205%20-%20Text%20Clustering%20and%20Topic%20Modeling.ipynb) |
| [第 6 章　提示工程](chapter06/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter06/Chapter%206%20-%20Prompt%20Engineering.ipynb) |
| [第 7 章　高级文本生成技术与工具](chapter07/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter07/Chapter%207%20-%20Advanced%20Text%20Generation%20Techniques%20and%20Tools.ipynb) |
| [第 8 章　语义搜索与检索增强生成（RAG）](chapter08/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter08/Chapter%208%20-%20Semantic%20Search.ipynb) |
| [第 9 章　多模态大语言模型](chapter09/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter09/Chapter%209%20-%20Multimodal%20Large%20Language%20Models.ipynb) |
| [第 10 章　构建文本嵌入模型](chapter10/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter10/Chapter%2010%20-%20Creating%20Text%20Embedding%20Models.ipynb) |
| [第 11 章　微调表示模型以完成分类任务](chapter11/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter11/Chapter%2011%20-%20Fine-Tuning%20BERT.ipynb) |
| [第 12 章　微调生成模型](chapter12/README.cn.md) | [![在 Colab 中打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zgpeace/Hands-On-Large-Language-Models/blob/main/chapter12/Chapter%2012%20-%20Fine-tuning%20Generation%20Models.ipynb) |

> [!TIP]
> Apple Silicon Mac 首次配置时，在仓库根目录运行 `conda env create -f environment.macos.yml`。已有环境请参阅 [macOS 安装说明](.setup/macos.cn.md)。
>
> 在本地安装所有软件包，请参阅[快速入门](.setup/README.cn.md)。如需了解如何搭建环境、安装 Conda 和 PyTorch，请参阅 [Conda 完整指南](.setup/conda/README.cn.md)。
> 操作系统、Python 版本和依赖包的差异可能让运行结果略有不同。
> 总体结果应与书中的示例接近。


## 读者评价

> *“Jay 和 Maarten 在新书中延续了他们一贯的风格，用精美的图解和独到的见解讲清复杂的主题。书中还配有可运行的代码、时间线和关键论文的参考资料。对于想了解大语言模型构建方法的人来说，这是一本很有价值的书。”*
>
> **Andrew Ng（吴恩达）**， [DeepLearning.AI](https://www.deeplearning.ai/) 创始人

---

> *“这本书出色地介绍了语言模型及其在行业中的实际应用。它用大量图解讲解语言模型在生成、表示和检索方面的应用，帮助读者快速理解、使用和改进大语言模型。强烈推荐！”*
>
> **Nils Reimers**，Cohere 机器学习总监，[sentence-transformers](https://github.com/UKPLab/sentence-transformers) 创作者

---

> *“我想不出此刻还有哪本书比这本更值得读。每一页都让我学到在语言模型时代取得成功所必需的知识。”*
>
> **Josh Starmer** - [StatQuest](https://www.youtube.com/channel/UCtYLUTtgS3k1Fg4y5tAhLbw)

---
> *“如果你想全面了解大语言模型，这本书就是你要找的。Jay 和 Maarten 带你从零开始，逐步掌握大语言模型的发展历史和最新进展。直观的讲解、生动的实际案例、清晰的图示和完整的编程实验，让 Transformer 模型、分词器、语义搜索、RAG 等前沿技术的复杂原理一目了然。对最新人工智能技术感兴趣的人都值得一读！”*
> "*If you’re looking to get up to speed in everything regarding LLMs, look no further! In this wonderful book, Jay and Maarten will take you from zero to expert in the history and latest advances in large language models. With very intuitive explanations, great real-life examples, clear illustrations, and comprehensive code labs, this book lifts the curtain on the complexities of transformer models, tokenizers, semantic search, RAG, and many other cutting-edge technologies. A must read for anyone interested in the latest AI technology!*"
>
> **Luis Serrano 博士**，[Serrano Academy](https://www.youtube.com/@SerranoAcademy) 创始人兼首席执行官

---

> *“《Hands-On Large Language Models》用清晰的讲解和实用的例子，帮助读者看清人工智能热潮背后的技术。书中有丰富的图表和直观的插图，完整的实例和代码把其他书中抽象的概念讲得具体可感。本书从简单的入门知识讲起，逐渐拓宽范围。读到最后几章，你就能有信心地微调和构建自己的大语言模型了。”*
>
> **Leland McInnes**，Tutte 数学与计算研究所研究员，[UMAP](https://github.com/lmcinnes/umap) 和 [HDBSCAN](https://github.com/scikit-learn-contrib/hdbscan) 创作者

---

## [拓展阅读](bonus/README.cn.md)

我们尽量在书中容纳更多知识，同时让读者读起来轻松。即便写了 400 页，仍有许多值得探索的内容！

我们会继续推出免费的图解指南，补充书中的内容，深入探讨更多[新主题](bonus/README.cn.md)。

| [图解量化](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization) | [图解 Mamba](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mamba-and-state) | [图解混合专家模型](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mixture-of-experts) |
|:---:|:---:|:---:|
| [<img src="images/quant.png" width="300" alt="图解量化">](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization) | [<img src="images/mamba.png" width="300" alt="图解 Mamba">](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mamba-and-state) | [<img src="images/moe.png" width="300" alt="图解混合专家模型">](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mixture-of-experts) |
| **[图解 Stable Diffusion](https://jalammar.github.io/illustrated-stable-diffusion/)** | **[图解推理大语言模型](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-reasoning-llms)** | **[图解 DeepSeek-R1](https://newsletter.languagemodels.co/p/the-illustrated-deepseek-r1)** |
| [<img src="images/diffusion.png" width="300" alt="图解 Stable Diffusion">](https://jalammar.github.io/illustrated-stable-diffusion/) | [<img src="images/reasoning.png" width="300" alt="图解推理大语言模型">](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-reasoning-llms) | [<img src="images/deepseek.png" width="300" alt="图解 DeepSeek-R1">](https://newsletter.languagemodels.co/p/the-illustrated-deepseek-r1) |
| **[图解大语言模型智能体](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-llm-agents)** | **[图解智能体运行框架](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)** | **[图解循环 Transformer](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers)** |
| [<img src="images/agents.png" width="300" alt="图解大语言模型智能体">](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-llm-agents) | [<img src="images/agent_harnesses.png" width="300" alt="图解智能体运行框架">](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) | [<img src="images/looped_transformers.png" width="300" alt="图解循环 Transformer">](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers) |

## 引用

如果本书对你的研究有帮助，欢迎在研究成果中引用本书。

```
@book{hands-on-llms-book,
  author       = {Jay Alammar and Maarten Grootendorst},
  title        = {Hands-On Large Language Models},
  publisher    = {O'Reilly},
  year         = {2024},
  isbn         = {978-1098150969},
  url          = {https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/},
  github       = {https://github.com/HandsOnLLM/Hands-On-Large-Language-Models}
}
```
