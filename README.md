# AI Agent 落地 · FDE · 模型评测

悉尼大学计算机科学硕士（数据科学与人工智能方向，2027 届）。曾在腾讯云任解决方案架构实习生，独立开发一个售前 Agent 应用的前后端，并完成部署与交接。

**求职方向**：Agent 应用开发 / FDE（现场部署工程师）/ AI 研究与评测

**[作品集网站](https://gloriatan.github.io)**：项目详情、可操作的演示与评测结果

## 代表项目

### 售前 Agent｜[在线演示](https://gloriatan.github.io/presales-agent/) · [展示版代码](https://github.com/gloriatan/presales-agent)
企业内部应用，已部署并交接。公开的是使用示例数据的展示版。

- **问题**：售前备料要在多个知识库之间来回找。难点不只是找得到，还要判断资料适不适合眼前的客户、有没有依据。
- **方案**：独立开发前后端，把零散的业务知识整理成结构化数据；先筛选适用性，再用平台的向量召回回答开放问题，并接入工具调用与已有身份系统。
- **关键取舍**：客户条件由人选定，不让模型猜；缺少关键依据时限制推荐并提示待核，避免把未核实的内容当成承诺；智能体运行与召回复用现有平台，开发集中在业务知识和使用流程。
- **价值**：把选方案、查依据、准备讲解和找演示放进同一个工作台，换沟通对象时可以沿用已选条件调整讲法。
- **技术**：RAG · Tool Calling · FastAPI · Docker

### 视觉模型微调与轻量化部署评测｜[代码与实验记录](https://github.com/gloriatan/pathmnist-vit-lora)
- **问题**：参数高效微调能否接近全量微调，量化部署会损失多少精度。
- **微调**：相同数据划分与预训练模型下，LoRA 仅训练 1.36% 参数，Macro-F1 0.964；全量微调 0.968（两者训练轮数与学习率不同；自定义数据划分，非官方测试集，不与公开榜单比较）。
- **部署**：INT8 量化后体积由 86.8 MB 降至 22.4 MB，Macro-F1 仅降 0.003；但单张 CPU 延迟由 5.86 ms 升至 7.05 ms，说明量化不必然提速。
- **技术**：Vision Transformer · LoRA · ONNX Runtime 动态量化

### 分布式商城｜小组项目，负责消息可靠性
- **问题**：全局保序下，单条消息失败可能阻塞其他订单。
- **工作**：实现 outbox / inbox 收发记录与幂等去重，将全局保序改为订单内保序，提供失败消息重投接口；另负责转账退款与配送阶段处理。
- **技术**：Java · Spring Boot · JMS

## 其他实践
- **AIGC 开源动态简报**（[网站](https://aigc-signal.pages.dev) · [代码](https://github.com/gloriatan/aigc-signal)）：每周两次自动抓取 GitHub 新动态并部署，原始响应留存可追溯，失败时保留上一期。
- **[面试题生成工作流评测](https://gloriatan.github.io/interview-eval/)**：5 组合成输入的新旧版对照，偏题由 3 道降至 0 道，编造由 3 条降至 2 条（由 AI 执行与评分，小样本，不足以证明编造减少）。
- **[个人知识库原型](https://gloriatan.github.io/knowledge-notebook/)**：完成产品定义、信息架构、分享权限设计与交互原型（AI 辅助实现页面）。
- **[动漫圣地巡礼规划](https://github.com/gloriatan/Anime-pilgrimage-planner)**：按城市、旅行风格和作品生成分日路线与预算，规则引擎实现，附测试（Python · Flask）。

## 技术栈
**AI**：RAG · Agent / Tool Calling · LoRA · 模型评测 · ONNX Runtime
**工程**：Python · FastAPI · Java · Spring Boot · Docker
