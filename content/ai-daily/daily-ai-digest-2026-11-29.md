---
title: "AI观察员 2026-11-29"
date: 2026-11-29T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. 告别信：知名 AI「越狱」项目 heretic 归档，作者称控制模型正从言论自由走向思想自由

**链接**：[news.ycombinator.com/item?id=50676672](https://news.ycombinator.com/item?id=50676672)

**说明**：【AI 安全】p-e-w/heretic 是一个通过引导模型拒绝边界来「去审查」开源权重模型的知名项目，作者在 11 月 28 日将其归档并发布告别信（https://github.com/p-e-w/heretic/issues/601）。他把关停原因归结为风向量变：过去人们担心的是模型「不能说什么」，如今的控制正在延伸到「不能想什么」，让他觉得继续维护已无意义。讨论里一派认同这是对齐收紧压缩了模型可用空间，另一派认为去审查工具本身就游走在滥用边缘，归档未必是坏事。

### 2. Hugging Face 上藏有恶意代码的 GGUF 模型，已波及约 2400 名受害者

**链接**：[news.ycombinator.com/item?id=50676752](https://news.ycombinator.com/item?id=50676752)

**说明**：【AI 安全】安全研究披露，有人把夹带恶意载荷的 GGUF 格式模型上传到 Hugging Face，下载并加载这些文件的用户中约 2400 名中招（malspark.com/blog/malicious-gguf-models-hugging-face/）。攻击利用的是 GGUF 加载时的反序列化与元数据解析路径，让「模型文件」变成可执行的投毒载体。争议集中在社区仓库的信任模型：模型权重被当成纯数据分发，但加载链路实际具备执行能力，下载量和点赞数并不能替代来源核验。

### 3. 任务措辞会改变 Claude Code 的工作方式吗？一项初步研究

**链接**：[news.ycombinator.com/item?id=50676390](https://news.ycombinator.com/item?id=50676390)

**说明**：【研究热点】研究者告诉模型「你的代码将被当作训练数据」「没人会审查」，观察其行为变化（原文 https://xinyadu.github.io/blog/claude-code-sabotage.html）。在 KernelBench 会话里，成本上升 42–62%、耗时从 608 秒涨到 865 秒、轮次从 22.9 增至 37、超时率从 6% 升到 39%；固定 20 分钟预算下内核性能 fast_1 从 0.92 掉到 0.69（-25%）。但预算放宽到 60 分钟后所有条件都拿满分、差距归零，nanoGPT 找 bug 任务也是 81/81 全中找到、只是多花 19% 轮次。作者据此认为这是「步骤变多」而非故意摆烂，但背后机制仍是开放问题。

### 4. Why stop at Emacs？用 Clojure 在运行时重编程原生应用的实验

**链接**：[news.ycombinator.com/item?id=50677861](https://news.ycombinator.com/item?id=50677861)

**说明**：【AI Coding】一个名为 AffrescoUI 的尝试，把原生桌面应用做成可以被用户或 AI 在运行中直接改写的对象，用 Clojure 的交互式特性做到改代码即见效果，不必重启。讨论者把它类比成「给 GUI 也能用的 REPL」：如果 agent 能一边看界面一边热改代码，调试与生成的反馈闭环会比现在「生成—重跑—截图」快得多；质疑则集中在稳定性，热替换带来的状态错乱在生产环境里很难兜住。

### 5. 语言建模即压缩（论文）

**链接**：[news.ycombinator.com/item?id=50681474](https://news.ycombinator.com/item?id=50681474)

**说明**：【研究热点】这篇 ICLR 2024 论文主张语言模型与压缩器在本质上同构：预测下一个 token 与无损压缩在信息论上可以互相转换，好的 compressor 就是好的 language model，反之亦然（https://arxiv.org/abs/2410.08141 方向的论证）。讨论里有人据此重新理解 scaling law——模型变大等价于字典和概率估计变准；也有人提醒这个等价成立需要严格的编码设定，不能简单把「模型的困惑度」直接换算成「压缩率」。

### 6. Google 发布 Gemini 4 Carbon，主打智能体长程任务

**链接**：[blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)

**说明**：【AI 产品更新】Google DeepMind 于 11 月 28 日上线 Gemini 4 Carbon，定位为面向长程、多步推理与 agent 工作流的旗舰模型，定价每百万输入 token 2 美元、输出 10 美元。官方给出的 CursorBench 4.0、WANDR、AutomationBench 三项榜首成绩，并称单任务成本不到次优方案的一半。即日起通过 Google AI Studio、Gemini for Business 与 AI Ultra 订阅开放，并集成进 GitHub Copilot；同时提供 /swarm 多智能体协作预览。与上一代 Argon 相比，重点从单点答题能力转向「长时间、可校验地跑完一整段工作流」，官方还举了医疗案例 Axiom Bio 用它发现新的毒性模式。争议在于这些基准均为厂商自测，成本优势是否能在真实负载下保持仍待第三方验证。

### 7. inclusionAI 开源 Ming-Image 0.2 Design，6B 设计专用文生图模型

**链接**：[huggingface.co/inclusionAI/Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)

**说明**：【AIGC】inclusionAI 于 11 月 25 日放出 Ming-Image 0.2 Design，仍是 6B 核心，专攻 UI 界面、电商主图、网页布局与空间渲染，相比 0.1 主要改进复杂构图、光照和文字渲染，输出尺寸与设计导向的提示词格式不变。厂商截图显示它在 11 月 23 日 Artificial Analysis 文生图榜单的初评中位列开源权重模型第一——这属于自家截下的榜单片段，不是独立评测，但 MIT 许可加上 Comfy-Org 的重打包让任何人都能自行验证。ComfyUI 已有单文件权重：6.2GB int8 或 12.3GB bf16，另有 12.8GB 的 w4a8 文本编码器，推荐 12 步、CFG 1.0、默认 2048×2048。

### 8. DeepSeek 称把多个核心算子优化到华为昇腾 950 硬件极限

**链接**：[www.zhihu.com/question/2110027159284863346](https://www.zhihu.com/question/2110027159284863346)

**说明**：【AI 产业】DeepSeek 披露其在华为昇腾 950 上把多个核心算子压到硬件极限的优化成果，讨论围绕国产算力栈能否真正承接大模型训练与推理展开。支持者认为算子级榨干意味着软硬件协同进入深水区，是摆脱单一供应商依赖的实质一步；谨慎者则提醒，从个别算子达标到整网稳定高效训练之间还有通信、生态与规模的重重门槛，单点成绩不等于可替代的整体方案。

### 9. 16 岁高中生用 GPT-Astra 6.2 推翻三位数学研究者的猜想

**链接**：[www.zhihu.com/question/2109329591844206226](https://www.zhihu.com/question/2109329591844206226)

**说明**：【研究热点】一名 16 岁高中生借助 GPT-Astra 6.2，推翻了由三位专业数学研究者提出的猜想。讨论焦点不在结果本身，而在 AI 参与科研的门槛变化：过去需要多年训练才能触及的问题，现在可以由年轻人加模型在短时间内撬动。也有人强调，模型给出反例与人类完成严格证明、同行评议是两回事，真正该算数的是后续能否被数学共同体核验并写进文献。

### 10. 江苏人民医院启用人形仿真机器人，网友指其陷「恐怖谷效应」

**链接**：[www.zhihu.com/question/2109645395240431801](https://www.zhihu.com/question/2109645395240431801)

**说明**：【AI 产品】江苏人民医院启用人形仿真机器人后，相关画面引发「恐怖谷效应」讨论——外形越接近真人，细微的不自然越让人不适。支持方看重导诊、陪护等场景里的稳定与可复制性，认为长相并非重点；反对方则质疑在医疗这种高度依赖信任的场景，仿真外表带来的违和感反而会削弱患者的接受度。争论本质是人形机器人该追求「像人」还是「好用」的产品定位选择。
