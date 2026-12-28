---
title: "AI观察员 2026-12-28"
date: 2026-12-28T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. 清华团队首次做出 37、38 步 SHA-512 实用碰撞：从理论到 2^52 次压缩

**链接**：[eprint.iacr.org/2026/3595](https://eprint.iacr.org/2026/3595)

**说明**：【AI 安全】清华大学袁思同、于洪波在 Cryptology ePrint Archive 发表论文 2026/3595：首次给出 37 步与 38 步 SHA-512 的「实用」标准 IV 碰撞，并改进了 39 步的理论攻击。此前实用碰撞只到 36 步，37/38/39 步的理论复杂度分别为 2^75.2、2^99、约 2^101 次压缩；新方法把 37 步降到 2^52.39、38 步降到 2^53.58 次压缩（靠新的消息差分结构、基于 SAT 的特征搜索和消息修改算法）。SHA-512 完整为 80 步，安全余量在缩小。

### 2. 谷歌 DeepMind 给 Gemini 加「密码分析防护」：禁用它帮助削弱常用加密

**链接**：[deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)

**说明**：【AI 安全】Google DeepMind 宣布为 Gemini 设置专门的 cryptanalysis safeguards：生成式 AI 禁止使用政策明确写入「不得用模型削弱被广泛使用的加密算法」；防护正在最新代号 Carbon、Neon 的模型上线。背景是 12 月 2 日 NSA/CISA 与白宫发出加快迁移到后量子加密的指引，DeepMind 等八家 AI 实验室承诺支持。防御性工作仍允许：迁移代码到后量子算法、安全审计，以及用 AlphaProof Code 对 Signal 协议的验证。争议在于误伤：帖子的评论数多于点赞数。

### 3. 一份 503 分的长文指控前沿实验室「抽梯子」：以安全之名，行封锁对手之实

**链接**：[joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/)

**说明**：【AI 安全】Josh Strange 的长文在 Hacker News 拿到 503 分、210 条评论。他列举：Anthropic 无任何解释地封掉了 agent 对 Amazon 的访问；模型拒绝帮忙做 LLM 预训练；所谓 safeguards 阻止你找自己代码里的 bug；最新的公告相当于禁止预训练。他的结论是「知识就是力量，几家私营公司想独吞」。他并未全盘否定安全论证，但反对少数公司充当裁决者——这是写给前沿 API 开发者的一份平台规则风险清单。

### 4. 日本 2026 年度词是「ぎゅられる」：形容被 AI 挤掉工作

**链接**：[nippon.com/en/articles/-/58275](https://www.nippon.com/en/articles/-/58275)

**说明**：【AI 产业】日本词典出版社三省堂把「ぎゅられる（gyurareru）」选为 2026 年年度词，意思是「被 AI 胜过、取代或挤到一边」。这个词在职场里谈论被 AI 取代的人时被广泛使用。同日 HN 另一条报道：中国五年内砍掉 12000 多个学位点，绝大多数是人文社科，转而扶持 AI、机器人、无人机与量子计算——被 AI 取代的叙事正成为各国政策语言的一部分。

### 5. 知乎热议：DeepSeek Harness 0.4.0 首个候选版本发布，新增会话全文搜索

**链接**：[zhihu.com/question/2120502745593671812](https://www.zhihu.com/question/2120502745593671812)

**说明**：【AI 产品更新】知乎热榜讨论称，DeepSeek Harness 0.4.0 首个候选版本（RC）已发布，新增会话全文搜索等功能。帖子围绕本地 agent 运行框架的新版本展开，讨论重点是新版本改动是否稳定、值不值得升级尝鲜。

### 6. 知乎热议：网传英伟达 2027 年 2 月开售 RTX6090，配 32GB 显存

**链接**：[zhihu.com/question/2119562842533795017](https://www.zhihu.com/question/2119562842533795017)

**说明**：【AI 产品】知乎热榜讨论：网传英伟达将于 2027 年 2 月开售 RTX 6090，配备 32GB 显存。网友在讨论大显存对本地跑大模型的吸引力，以及是否值得为 32GB 显存升级显卡。

### 7. 知乎热议：Hermes 联创指控 Anthropic 强迫员工认同理念

**链接**：[zhihu.com/question/2119714449825321273](https://www.zhihu.com/question/2119714449825321273)

**说明**：【AI 安全】知乎热榜提问：Hermes 联创指控 Anthropic 强迫员工认同其理念，称其像「极权邪教」，不认同就会被踢出去。讨论集中在 AI 公司内部的文化与价值观管理边界。

### 8. 知乎热议：Mercor 将于 12 月底停止向中国销售专家制作的 AI 训练数据

**链接**：[zhihu.com/question/2119759308506260113](https://www.zhihu.com/question/2119759308506260113)

**说明**：【AI 产业】知乎热榜提问：如何评价 Mercor 将于 12 月底停止向中国销售由专家制作的 AI 训练数据？讨论涉及数据出口限制、AI 训练数据供应链，以及国内模型的训练数据来源是否会受影响。

### 9. 知乎热议：黑客借助 AI 攻击多家银企直联支付账户，有企业被盗百万元

**链接**：[zhihu.com/question/2120432258137976834](https://www.zhihu.com/question/2120432258137976834)

**说明**：【AI 安全】知乎热榜讨论：黑客借助 AI 攻击多家企业的银企直联支付账户，有企业被盗百万元。网友关注企业安全防护体系还能不能应对这种新型攻击。

### 10. 知乎热议：学生党无力支付 token 费用怎么办？

**链接**：[zhihu.com/question/2078470854380471687](https://www.zhihu.com/question/2078470854380471687)

**说明**：【AI 产品】知乎热榜讨论：学生党无力支付 token 费用怎么办？话题围绕大模型 API 的订阅与定价展开——有没有更便宜的模型、免费额度怎么用、官方优惠怎么领。
