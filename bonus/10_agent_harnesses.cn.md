# [图解智能体运行框架](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)（第 7、8 章的拓展阅读）

第 7、8 章演示了如何用工具、记忆和推理与行动（ReAct）等循环机制扩展大语言模型的能力。读完这些章节和《[图解大语言模型智能体](9_agents.cn.md)》后，自然会想到一个问题。怎样才能把一个基础大语言模型变成能够投入实际使用的编程智能体或个人助理？

《[图解智能体运行框架](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)》探讨了**模型权重**与**智能体运行框架**（Agent Harness）之间的分工。前者对应无状态的大语言模型本身，后者涵盖围绕模型构建的各项功能，包括构造提示词、执行工具、管理会话和落实安全约束。

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"><img src="../images/bonus_harnesses1.png" width="60%" alt="模型权重与智能体运行框架共同构成智能体"></a>

指南用 30 多幅原创图解深入分析了四个开源智能体运行框架的源代码，展示了为什么同一个大语言模型放进不同框架后，会变成截然不同的智能体。

* **Pi** 提供精简的终端编程体验。
* **OpenCode** 采用客户端和服务器架构，支持子智能体。
* **Hermes** 支持自主学习技能和持久记忆。
* **OpenClaw** 提供持续运行的多渠道网关和定时心跳机制。

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"><img src="../images/bonus_harnesses2.png" width="50%" alt="四个开源智能体运行框架的比较"></a>

指南还比较了这些框架在上下文压缩、会话持久化、精细化工具设计、规划模式、子智能体委派和长期记忆方面的做法，帮助你理解每种架构背后的取舍。

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"><img src="../images/bonus_harnesses3.png" width="60%" alt="智能体运行框架的适用场景与主要取舍"></a>

这篇图解将第 7、8 章中关于记忆、工具使用和 ReAct 的核心概念与实际开源系统联系起来，帮助你选择或设计自己的智能体运行框架。
