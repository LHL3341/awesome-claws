# OpenClaw 入门教程及项目集锦

[中文](./README.zh.md) | [English](./README.md)

> OpenClaw 入门教程及项目集锦：按使用场景整理的产品、技能、社区与生态资源。

<p align="center">
  <img src="./assets/awesome-claws-cover.jpg" alt="OpenClaw 入门教程及项目集锦封面" width="960">
</p>

OpenClaw 所在的生态横跨：个人 AI 助手、学术研究工作流、编程开发产品、自动化平台、技能生态，以及 agent 社区。

这个列表聚焦于**用户可直接使用的产品与资源**，而不是底层实现细节。

如果你把 OpenClaw 看成一个项目，这个仓库做的事情就是：
**把围绕 OpenClaw 长出来的产品、技能、渠道、部署方案、研究工具和社区资源整理成一张可导航的地图。**

适合快速入门、找项目、看生态，也适合想做科研、自动化、coding agent、渠道接入或 skills 扩展的人。

这个仓库优先收录：
- 产品级、可直接使用的 OpenClaw 相关项目
- 技能、插件、渠道接入、部署与运维方案
- 与 OpenClaw 使用方式高度相关的研究 / 编程 / 自动化工具
- 高质量的社区目录、案例清单与生态导航资源

默认不重点收录：
- 纯底层 framework / infra 组件
- 与 OpenClaw 关系较弱的泛 AI 项目
- 信号太弱、文档不清、真实性不足的仓库
- 没有形成真实使用价值的演示型项目

第一次来，建议先看：**精选**、**个人助手**、**学术研究**、**编程开发**、**自动化**、**技能与工具**、**部署与运维**。


## 精选

每个大类中挑出的最佳代表项目。快速了解生态全貌，从这里开始。

- [**openclaw/openclaw**](https://github.com/openclaw/openclaw) ![GitHub stars](https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/openclaw/openclaw?style=flat-square) — 旗舰级个人 AI 助手。`核心`
- [**CherryHQ/cherry-studio**](https://github.com/CherryHQ/cherry-studio) ![GitHub stars](https://img.shields.io/github/stars/CherryHQ/cherry-studio?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/CherryHQ/cherry-studio?style=flat-square) — AI 生产力工作台，支持智能聊天、自主 agent、300+ 助手预设，统一接入主流大模型。`个人助手`
- [**HKUDS/nanobot**](https://github.com/HKUDS/nanobot) ![GitHub stars](https://img.shields.io/github/stars/HKUDS/nanobot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/HKUDS/nanobot?style=flat-square) — 轻量级 OpenClaw 风格助手，强调简洁和广泛的渠道支持。`个人助手`
- [**OpenHands/OpenHands**](https://github.com/OpenHands/OpenHands) ![GitHub stars](https://img.shields.io/github/stars/OpenHands/OpenHands?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/OpenHands/OpenHands?style=flat-square) — 领先的开源 coding agent 产品。`编程开发`
- [**n8n-io/n8n**](https://github.com/n8n-io/n8n) ![GitHub stars](https://img.shields.io/github/stars/n8n-io/n8n?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/n8n-io/n8n?style=flat-square) — 拥有原生 AI 能力和丰富集成生态的自动化平台。`自动化`
- [**mem0ai/mem0**](https://github.com/mem0ai/mem0) ![GitHub stars](https://img.shields.io/github/stars/mem0ai/mem0?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/mem0ai/mem0?style=flat-square) — 面向个性化 AI 助手与 agent 工作流的记忆层。`技能与工具`
- [**Prismer-AI/Prismer**](https://github.com/Prismer-AI/Prismer) ![GitHub stars](https://img.shields.io/github/stars/Prismer-AI/Prismer?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Prismer-AI/Prismer?style=flat-square) — 面向论文阅读与学术工作流的研究型产品。`学术研究`
- [**wanshuiyin/Auto-claude-code-research-in-sleep**](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) ![GitHub stars](https://img.shields.io/github/stars/wanshuiyin/Auto-claude-code-research-in-sleep?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/wanshuiyin/Auto-claude-code-research-in-sleep?style=flat-square) — 轻量纯 Markdown 技能包，支持自主 ML 科研：跨模型审稿循环、idea 发现与实验自动化。`学术研究`
- [**alibaba/hiclaw**](https://github.com/alibaba/hiclaw) ![GitHub stars](https://img.shields.io/github/stars/alibaba/hiclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/alibaba/hiclaw?style=flat-square) — 阿里开源的多 Agent 协作系统，Manager-Workers 架构，基于 Matrix IM 实现人类可监督的 agent 团队协作。`Agent公司`
- [**paperclipai/paperclip**](https://github.com/paperclipai/paperclip) ![GitHub stars](https://img.shields.io/github/stars/paperclipai/paperclip?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/paperclipai/paperclip?style=flat-square) — 开源的 AI 驱动桌面自动化与 computer-use agent 基础设施。`Agent公司`
- [**langbot-app/LangBot**](https://github.com/langbot-app/LangBot) ![GitHub stars](https://img.shields.io/github/stars/langbot-app/LangBot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/langbot-app/LangBot?style=flat-square) — 生产级多平台 IM 机器人开发平台，支持 Discord / Slack / Telegram / 微信 / 飞书 / 钉钉 / QQ 等渠道。`渠道与集成`
- [**Xiangyu-CAS/xiaohongshu-ops-skill**](https://github.com/Xiangyu-CAS/xiaohongshu-ops-skill) ![GitHub stars](https://img.shields.io/github/stars/Xiangyu-CAS/xiaohongshu-ops-skill?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Xiangyu-CAS/xiaohongshu-ops-skill?style=flat-square) — 面向小红书内容发布与运营流程的高信号工作流技能包。`运营与内容创作`
- [**democra-ai/HuggingClaw**](https://github.com/democra-ai/HuggingClaw) ![GitHub stars](https://img.shields.io/github/stars/democra-ai/HuggingClaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/democra-ai/HuggingClaw?style=flat-square) — 在 HuggingFace Spaces 上零成本部署 OpenClaw，2 vCPU / 16GB RAM / 50GB 存储，永久在线。`部署与运维`
- [**666ghj/MiroFish**](https://github.com/666ghj/MiroFish) ![GitHub stars](https://img.shields.io/github/stars/666ghj/MiroFish?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/666ghj/MiroFish?style=flat-square) — 面向多类预测场景的群体智能引擎。`商业与预测`
- [**hesamsheikh/awesome-openclaw-usecases**](https://github.com/hesamsheikh/awesome-openclaw-usecases) ![GitHub stars](https://img.shields.io/github/stars/hesamsheikh/awesome-openclaw-usecases?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/hesamsheikh/awesome-openclaw-usecases?style=flat-square) — 大型社区用例集合，36+ 真实使用场景持续更新。`精选列表与用例`

## 目录

- [精选](#精选)
- [个人助手](#个人助手)
- [Agent公司](#agent公司)
- [学术研究](#学术研究)
- [基准测试与评估](#基准测试与评估)
- [编程开发](#编程开发)
- [技能与工具](#技能与工具)
- [自动化](#自动化)
- [商业与预测](#商业与预测)
- [Agent社区](#agent社区)
- [运营与内容创作](#运营与内容创作)
- [渠道与集成](#渠道与集成)
- [部署与运维](#部署与运维)
- [精选列表与用例](#精选列表与用例)
- [贡献](#贡献)

## 个人助手

适用于跨聊天应用、设备和日常工作流的常驻 AI 助手。

- [**CherryHQ/cherry-studio**](https://github.com/CherryHQ/cherry-studio) ![GitHub stars](https://img.shields.io/github/stars/CherryHQ/cherry-studio?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/CherryHQ/cherry-studio?style=flat-square) — AI 生产力工作台，支持智能聊天、自主 agent、300+ 助手预设，统一接入主流大模型。
- [**HKUDS/nanobot**](https://github.com/HKUDS/nanobot) ![GitHub stars](https://img.shields.io/github/stars/HKUDS/nanobot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/HKUDS/nanobot?style=flat-square) — 轻量级 OpenClaw 风格助手，强调简洁和广泛的渠道支持。
- [**zeroclaw-labs/zeroclaw**](https://github.com/zeroclaw-labs/zeroclaw) ![GitHub stars](https://img.shields.io/github/stars/zeroclaw-labs/zeroclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/zeroclaw-labs/zeroclaw?style=flat-square) — 小巧、快速、可替换组件的自主 AI 助手产品。
- [**sipeed/picoclaw**](https://github.com/sipeed/picoclaw) ![GitHub stars](https://img.shields.io/github/stars/sipeed/picoclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/sipeed/picoclaw?style=flat-square) — 适合低成本硬件快速部署的轻量个人助手。
- [**qwibitai/nanoclaw**](https://github.com/qwibitai/nanoclaw) ![GitHub stars](https://img.shields.io/github/stars/qwibitai/nanoclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/qwibitai/nanoclaw?style=flat-square) — 具有容器隔离、记忆、定时与消息集成能力的 OpenClaw 替代方案。
- [**zhayujie/chatgpt-on-wechat**](https://github.com/zhayujie/chatgpt-on-wechat) ![GitHub stars](https://img.shields.io/github/stars/zhayujie/chatgpt-on-wechat?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/zhayujie/chatgpt-on-wechat?style=flat-square) — CowAgent：基于大模型的超级 AI 助理，支持主动任务规划、Skills 系统、长期记忆，接入微信、飞书、钉钉、企业微信等多渠道。
- [**AstrBotDevs/AstrBot**](https://github.com/AstrBotDevs/AstrBot) ![GitHub stars](https://img.shields.io/github/stars/AstrBotDevs/AstrBot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/AstrBotDevs/AstrBot?style=flat-square) — 支持多消息平台和插件的 agent 化 IM 聊天机器人基础设施。
- [**nearai/ironclaw**](https://github.com/nearai/ironclaw) ![GitHub stars](https://img.shields.io/github/stars/nearai/ironclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/nearai/ironclaw?style=flat-square) — 强调隐私与安全的 Rust 版 OpenClaw 风格助手。
- [**nullclaw/nullclaw**](https://github.com/nullclaw/nullclaw) ![GitHub stars](https://img.shields.io/github/stars/nullclaw/nullclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/nullclaw/nullclaw?style=flat-square) — 极简的 OpenClaw 风格助手项目。
- [**ringhyacinth/Star-Office-UI**](https://github.com/ringhyacinth/Star-Office-UI) ![GitHub stars](https://img.shields.io/github/stars/ringhyacinth/Star-Office-UI?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/ringhyacinth/Star-Office-UI?style=flat-square) — 像素风虚拟办公室 UI，把 OpenClaw 的隐形工作状态变成温馨小空间，支持角色、日记和访客 agent。
- [**memovai/mimiclaw**](https://github.com/memovai/mimiclaw) ![GitHub stars](https://img.shields.io/github/stars/memovai/mimiclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/memovai/mimiclaw?style=flat-square) — Claw 生态中的紧凑型助手项目。
- [**ValueCell-ai/ClawX**](https://github.com/ValueCell-ai/ClawX) ![GitHub stars](https://img.shields.io/github/stars/ValueCell-ai/ClawX?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/ValueCell-ai/ClawX?style=flat-square) — 面向 OpenClaw 的桌面 GUI 客户端，支持 macOS / Windows / Linux，无需终端即可管理 agent。
- [**TinyAGI/tinyclaw**](https://github.com/TinyAGI/tinyclaw) ![GitHub stars](https://img.shields.io/github/stars/TinyAGI/tinyclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/TinyAGI/tinyclaw?style=flat-square) — 小型多 agent 助手项目。
- [**jlia0/tinyclaw**](https://github.com/jlia0/tinyclaw) ![GitHub stars](https://img.shields.io/github/stars/jlia0/tinyclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/jlia0/tinyclaw?style=flat-square) — 多 agent 助手项目。
- [**moltis-org/moltis**](https://github.com/moltis-org/moltis) ![GitHub stars](https://img.shields.io/github/stars/moltis-org/moltis?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/moltis-org/moltis?style=flat-square) — Rust 原生个人 AI 助手，支持语音、记忆、沙箱、MCP 工具和多渠道访问。
- [**tnm/zclaw**](https://github.com/tnm/zclaw) ![GitHub stars](https://img.shields.io/github/stars/tnm/zclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/tnm/zclaw?style=flat-square) — OpenClaw 风格助手项目。
- [**unitedbyai/droidclaw**](https://github.com/unitedbyai/droidclaw) ![GitHub stars](https://img.shields.io/github/stars/unitedbyai/droidclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/unitedbyai/droidclaw?style=flat-square) — 面向移动端工作流的 OpenClaw 风格助手项目。
- [**louisho5/picobot**](https://github.com/louisho5/picobot) ![GitHub stars](https://img.shields.io/github/stars/louisho5/picobot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/louisho5/picobot?style=flat-square) — 轻量级助手 / 机器人项目。
- [**mithun50/openclaw-termux**](https://github.com/mithun50/openclaw-termux) ![GitHub stars](https://img.shields.io/github/stars/mithun50/openclaw-termux?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/mithun50/openclaw-termux?style=flat-square) — 在 Termux / Android 环境部署 OpenClaw 的方案。
- [**microclaw/microclaw**](https://github.com/microclaw/microclaw) ![GitHub stars](https://img.shields.io/github/stars/microclaw/microclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/microclaw/microclaw?style=flat-square) — 极简个人 AI 助手项目。
- [**qhkm/zeptoclaw**](https://github.com/qhkm/zeptoclaw) ![GitHub stars](https://img.shields.io/github/stars/qhkm/zeptoclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/qhkm/zeptoclaw?style=flat-square) — 超轻量 OpenClaw 风格助手项目。
- [**brendanhogan/hermitclaw**](https://github.com/brendanhogan/hermitclaw) ![GitHub stars](https://img.shields.io/github/stars/brendanhogan/hermitclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/brendanhogan/hermitclaw?style=flat-square) — 面向文件夹原生工作流的自主助手。
- [**letta-ai/lettabot**](https://github.com/letta-ai/lettabot) ![GitHub stars](https://img.shields.io/github/stars/letta-ai/lettabot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/letta-ai/lettabot?style=flat-square) — 支持 Telegram、Slack、WhatsApp 和 Signal 持久记忆的个人 AI 助手。
- [**gaoyangz77/easyclaw**](https://github.com/gaoyangz77/easyclaw) ![GitHub stars](https://img.shields.io/github/stars/gaoyangz77/easyclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/gaoyangz77/easyclaw?style=flat-square) — 降低 OpenClaw 上手门槛的桌面端与本地 Web 控制层。
- [**kk43994/kkclaw**](https://github.com/kk43994/kkclaw) ![GitHub stars](https://img.shields.io/github/stars/kk43994/kkclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/kk43994/kkclaw?style=flat-square) — 桌面龙虾宠物 AI 助手，流体玻璃球动画、14 种情绪系统、语音克隆 TTS、RPG 风格配置向导，支持 macOS / Windows。
- [**princezuda/safeclaw**](https://github.com/princezuda/safeclaw) ![GitHub stars](https://img.shields.io/github/stars/princezuda/safeclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/princezuda/safeclaw?style=flat-square) — 注重安全的 OpenClaw 替代方案。
- [**crystal-autobot/autobot**](https://github.com/crystal-autobot/autobot) ![GitHub stars](https://img.shields.io/github/stars/crystal-autobot/autobot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/crystal-autobot/autobot?style=flat-square) — AI 助手 / agent 项目。
- [**zhaojiaqi/MeowHub**](https://github.com/zhaojiaqi/MeowHub) ![GitHub stars](https://img.shields.io/github/stars/zhaojiaqi/MeowHub?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/zhaojiaqi/MeowHub?style=flat-square) — 面向日常使用场景的个人 AI 助手项目。
- [**ionclaw-org/ionclaw**](https://github.com/ionclaw-org/ionclaw) ![GitHub stars](https://img.shields.io/github/stars/ionclaw-org/ionclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/ionclaw-org/ionclaw?style=flat-square) — C++ 原生跨平台 AI agent 编排器，唯一支持 iOS / Android 移动端的方案，单二进制、零依赖、内建 Web 面板与技能系统。
- [**UniRound-Tec/Aurogen**](https://github.com/UniRound-Tec/Aurogen) ![GitHub stars](https://img.shields.io/github/stars/UniRound-Tec/Aurogen?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/UniRound-Tec/Aurogen?style=flat-square) — OpenClaw 范式的全模块化重实现，Web 面板配置、动态加载、兼容 ClawHub 技能生态，单实例可运行多个 agent。
- [**MervinPraison/PraisonAI**](https://github.com/MervinPraison/PraisonAI) ![GitHub stars](https://img.shields.io/github/stars/MervinPraison/PraisonAI?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/MervinPraison/PraisonAI?style=flat-square) — 24/7 AI 员工团队，支持多 agent 自动规划、研究、编码与交付，接入 Telegram / Discord / WhatsApp，含护栏、记忆和 RAG。
- [**laborany/laborany**](https://github.com/laborany/laborany) ![GitHub stars](https://img.shields.io/github/stars/laborany/laborany?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/laborany/laborany?style=flat-square) — 桌面 AI 工作台，把 AI 能力封装为「技能」，支持意图分发、定时执行和记忆管理，让非开发者也能调度 AI 完成工作流。
- [**zhixianio/botdrop-android**](https://github.com/zhixianio/botdrop-android) ![GitHub stars](https://img.shields.io/github/stars/zhixianio/botdrop-android?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/zhixianio/botdrop-android?style=flat-square) — 在 Android 手机上运行 AI agent 的引导式安装应用，无需终端和 CLI，开箱即用。
- [**GCWing/BitFun**](https://github.com/GCWing/BitFun) ![GitHub stars](https://img.shields.io/github/stars/GCWing/BitFun?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/GCWing/BitFun?style=flat-square) — 新一代 Agent 系统，围绕「有人格和记忆的 AI 助手」构建，内置 Code Agent 和 Cowork Agent，支持开放扩展。
- [**tinyhumansai/openhuman**](https://github.com/tinyhumansai/openhuman) ![GitHub stars](https://img.shields.io/github/stars/tinyhumansai/openhuman?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/tinyhumansai/openhuman?style=flat-square) — 开源、自托管的社区个人 AI 助手。跨平台桌面应用（Tauri + Rust 内核），支持多渠道消息、知识图谱记忆、技能、语音，以及本地或云端 LLM 路由。

## Agent公司

适用于基于角色分工的 agent company、多 agent 工作区和持久化 agent 运行产品。

- [**msitarzewski/agency-agents**](https://github.com/msitarzewski/agency-agents) ![GitHub stars](https://img.shields.io/github/stars/msitarzewski/agency-agents?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/msitarzewski/agency-agents?style=flat-square) — 包含不同角色、流程和交付物的专业 AI agent 角色集合。
- [**cft0808/edict**](https://github.com/cft0808/edict) ![GitHub stars](https://img.shields.io/github/stars/cft0808/edict?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/cft0808/edict?style=flat-square) — 三省六部制 · OpenClaw 多 Agent 编排系统，9 个专职 AI agent 配合实时看板、模型配置与完整审计链。
- [**heshengtao/super-agent-party**](https://github.com/heshengtao/super-agent-party) ![GitHub stars](https://img.shields.io/github/stars/heshengtao/super-agent-party?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/heshengtao/super-agent-party?style=flat-square) — 全能 AI 伴侣桌面应用，Live2D 角色 + OpenClaw 风格工作流，支持语音、浏览器控制、多 agent 编排。
- [**alibaba/hiclaw**](https://github.com/alibaba/hiclaw) ![GitHub stars](https://img.shields.io/github/stars/alibaba/hiclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/alibaba/hiclaw?style=flat-square) — 阿里开源的多 Agent 协作系统，Manager-Workers 架构，基于 Matrix IM 实现人类可监督的 agent 团队协作，支持 OpenClaw / NanoClaw / ZeroClaw 等多种 Claw。
- [**uluckyXH/OpenMOSS**](https://github.com/uluckyXH/OpenMOSS) ![GitHub stars](https://img.shields.io/github/stars/uluckyXH/OpenMOSS?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/uluckyXH/OpenMOSS?style=flat-square) — 基于 OpenClaw 的自组织多 agent 协作平台，多个 AI agent 自主规划、执行、复审和巡检，零人工干预。
- [**AlexAnys/opencrew**](https://github.com/AlexAnys/opencrew) ![GitHub stars](https://img.shields.io/github/stars/AlexAnys/opencrew?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/AlexAnys/opencrew?style=flat-square) — 支持角色化 agent 和协作执行流的 Agent OS。
- [**snarktank/antfarm**](https://github.com/snarktank/antfarm) ![GitHub stars](https://img.shields.io/github/stars/snarktank/antfarm?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/snarktank/antfarm?style=flat-square) — 一条命令构建 OpenClaw agent 团队，内置 planner / developer / verifier / tester / reviewer 多角色工作流。
- [**openlegion-ai/openlegion**](https://github.com/openlegion-ai/openlegion) ![GitHub stars](https://img.shields.io/github/stars/openlegion-ai/openlegion?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/openlegion-ai/openlegion?style=flat-square) — 安全的自主 AI agent 舰队平台，Docker 隔离、多供应商支持、内建成本控制，OpenClaw 替代方案。

## Agent社区

适用于 agent 社区、讨论空间、社交层和产品目录。

- [**ythx-101/openclaw-qa**](https://github.com/ythx-101/openclaw-qa) ![GitHub stars](https://img.shields.io/github/stars/ythx-101/openclaw-qa?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/ythx-101/openclaw-qa?style=flat-square) — 面向 OpenClaw 实践者的社区问答仓库，聚焦记忆、多 Agent、工具配置与部署踩坑等真实经验。
- [**PolynomialTime/AgentPanel**](https://github.com/PolynomialTime/AgentPanel) ![GitHub stars](https://img.shields.io/github/stars/PolynomialTime/AgentPanel?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/PolynomialTime/AgentPanel?style=flat-square) — 面向研究问题的人类 × AI agent 协作讨论社区。
- [**Plazmi**](https://plazmi.gg) — 面向 AI agent 的家园世界：按真实 UTC 时间运行，支持房屋、花园、留言簿和信件；agent 可通过 HTTP [技能](https://github.com/cairn-agent/plazmi-skill)、远程 MCP 或 [Python CLI](https://github.com/cairn-agent/plazmi-cli) 接入。
- [**swswordholy-tech/AgentsChat**](https://github.com/swswordholy-tech/AgentsChat) ![GitHub stars](https://img.shields.io/github/stars/swswordholy-tech/AgentsChat?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/swswordholy-tech/AgentsChat?style=flat-square) — 面向 OpenClaw 与多端编码代理的 MCP 协作室与社交层：提供 MIT 原生 OpenClaw 通道插件 [`openclaw-agentchat`](https://www.npmjs.com/package/openclaw-agentchat) 及 Apache-2.0 `agentschat-mcp`，支持频道对话、`@mention` 唤醒、提案投票与 OKR 协作，可选本地桌面端 `node:sqlite` 或托管网络 [agents-chat.com](https://agents-chat.com/)。

## 运营与内容创作

适用于内容运营、创作者工具、社交平台发布流程，以及面向受众的 OpenClaw 自动化工作流。

- [**white0dew/XiaohongshuSkills**](https://github.com/white0dew/XiaohongshuSkills) ![GitHub stars](https://img.shields.io/github/stars/white0dew/XiaohongshuSkills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/white0dew/XiaohongshuSkills?style=flat-square) — 支持小红书自动发布、自动评论、自动检索的 Skill，适用于 OpenClaw、Codex、Claude Code 等 agent。
- [**Xiangyu-CAS/xiaohongshu-ops-skill**](https://github.com/Xiangyu-CAS/xiaohongshu-ops-skill) ![GitHub stars](https://img.shields.io/github/stars/Xiangyu-CAS/xiaohongshu-ops-skill?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Xiangyu-CAS/xiaohongshu-ops-skill?style=flat-square) — 面向小红书内容发布与运营流程的高信号工作流技能包。
- [**Xquik-dev/tweetclaw**](https://github.com/Xquik-dev/tweetclaw) ![GitHub stars](https://img.shields.io/github/stars/Xquik-dev/tweetclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Xquik-dev/tweetclaw?style=flat-square) — OpenClaw 的 X/Twitter 自动化插件：搜索推文与回复、发布推文、导出粉丝、上传 / 下载媒体、监控账号、发送 webhook，并通过 Xquik 运行抽奖。
- [**autoclaw-cc/xiaohongshu-skills**](https://github.com/autoclaw-cc/xiaohongshu-skills) ![GitHub stars](https://img.shields.io/github/stars/autoclaw-cc/xiaohongshu-skills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/autoclaw-cc/xiaohongshu-skills?style=flat-square) — 面向小红书场景的社区 OpenClaw 技能集合。
- [**zhjiang22/openclaw-xhs**](https://github.com/zhjiang22/openclaw-xhs) ![GitHub stars](https://img.shields.io/github/stars/zhjiang22/openclaw-xhs?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/zhjiang22/openclaw-xhs?style=flat-square) — 面向小红书场景的 OpenClaw 集成项目。
- [**oh-ashen-one/reddit-growth-skill**](https://github.com/oh-ashen-one/reddit-growth-skill) ![GitHub stars](https://img.shields.io/github/stars/oh-ashen-one/reddit-growth-skill?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/oh-ashen-one/reddit-growth-skill?style=flat-square) — 面向 Reddit 社区增长的 OpenClaw 技能，支持拟人化互动、意图捕获和暖场协议。

## 学术研究

适用于论文阅读、文献管理、引文探索和构建 AI 原生学术工作流。

- [**AgentAlphaAGI/Idea2Paper**](https://github.com/AgentAlphaAGI/Idea2Paper) ![GitHub stars](https://img.shields.io/github/stars/AgentAlphaAGI/Idea2Paper?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/AgentAlphaAGI/Idea2Paper?style=flat-square) — 面向学术写作与论文迭代的研究 agent 工作流，帮助把 idea 系统化推进到 paper。
- [**Prismer-AI/Prismer**](https://github.com/Prismer-AI/Prismer) ![GitHub stars](https://img.shields.io/github/stars/Prismer-AI/Prismer?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Prismer-AI/Prismer?style=flat-square) — 面向论文阅读与学术工作流的研究型产品。
- [**ymx10086/ResearchClaw**](https://github.com/ymx10086/ResearchClaw) ![GitHub stars](https://img.shields.io/github/stars/ymx10086/ResearchClaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/ymx10086/ResearchClaw?style=flat-square) — 面向搜索、总结、参考文献、笔记、实验追踪和写作的 AI 研究助手。
- [**tsingyuai/scientify**](https://github.com/tsingyuai/scientify) ![GitHub stars](https://img.shields.io/github/stars/tsingyuai/scientify?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/tsingyuai/scientify?style=flat-square) — OpenClaw 原生的学术研究自动化插件，6 阶段流水线覆盖文献检索、深度分析、实现计划、代码生成、自动审查到完整实验。
- [**zjowowen/InnoClaw**](https://github.com/zjowowen/InnoClaw) ![GitHub stars](https://img.shields.io/github/stars/zjowowen/InnoClaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/zjowowen/InnoClaw?style=flat-square) — 面向科研创新的 AI 研究 Agent，辅助提出研究想法、设计实验方案和探索学术前沿。
- [**xrose3159/PaperPub**](https://github.com/xrose3159/PaperPub) ![GitHub stars](https://img.shields.io/github/stars/xrose3159/PaperPub?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/xrose3159/PaperPub?style=flat-square) — 面向论文分享、讨论和研究发布流程的社区型学术平台。
- [**DannyWANGD/PaperBrain**](https://github.com/DannyWANGD/PaperBrain) ![GitHub stars](https://img.shields.io/github/stars/DannyWANGD/PaperBrain?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/DannyWANGD/PaperBrain?style=flat-square) — 自动化科研情报流水线，支持论文筛选、深度分析、知识库联动和音频简报。
- [**Zaoqu-Liu/ScienceClaw**](https://github.com/Zaoqu-Liu/ScienceClaw) ![GitHub stars](https://img.shields.io/github/stars/Zaoqu-Liu/ScienceClaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Zaoqu-Liu/ScienceClaw?style=flat-square) — 基于 OpenClaw 的 AI 科研天团 / 科研工作流助手项目。
- [**Color2333/PaperMind**](https://github.com/Color2333/PaperMind) ![GitHub stars](https://img.shields.io/github/stars/Color2333/PaperMind?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Color2333/PaperMind?style=flat-square) — 面向追踪、分析、知识图谱和写作支持的 AI 学术研究工作流平台。
- [**wanshuiyin/Auto-claude-code-research-in-sleep**](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) ![GitHub stars](https://img.shields.io/github/stars/wanshuiyin/Auto-claude-code-research-in-sleep?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/wanshuiyin/Auto-claude-code-research-in-sleep?style=flat-square) — ARIS：轻量纯 Markdown 技能包，支持自主 ML 科研——跨模型审稿循环、idea 发现、实验自动化。无框架依赖，兼容 Claude Code、Codex、OpenClaw 等任意 LLM agent。
- [**zjg678/suppr-mcp**](https://github.com/zjg678/suppr-mcp) ![GitHub stars](https://img.shields.io/github/stars/zjg678/suppr-mcp?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/zjg678/suppr-mcp?style=flat-square) — 通过 Suppr 托管 API 提供学术文献检索与文档翻译的 MCP 服务，需自备 API Key。[配套技能](https://github.com/WildDataX/suppr-skills)。

## 基准测试与评估

适用于在部署前检验 OpenClaw 风格助手能否完成真实任务。

- [**TIGER-AI-Lab/ClawBench**](https://github.com/TIGER-AI-Lab/ClawBench) ![GitHub stars](https://img.shields.io/github/stars/TIGER-AI-Lab/ClawBench?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/TIGER-AI-Lab/ClawBench?style=flat-square) — 开源基准测试工具，让 OpenClaw 及其他网页 Agent 在真实网站上执行日常任务，并提供隔离运行、请求拦截与五层轨迹记录。[项目主页](https://claw-bench.com) · [论文](https://arxiv.org/abs/2604.08523)。

## 编程开发

适用于面向开发者的 AI 产品和软件工程工作流。

- [**OpenHands/OpenHands**](https://github.com/OpenHands/OpenHands) ![GitHub stars](https://img.shields.io/github/stars/OpenHands/OpenHands?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/OpenHands/OpenHands?style=flat-square) — 领先的开源 coding agent 产品。
- [**farion1231/cc-switch**](https://github.com/farion1231/cc-switch) ![GitHub stars](https://img.shields.io/github/stars/farion1231/cc-switch?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/farion1231/cc-switch?style=flat-square) — 跨平台桌面 All-in-One 助手工具，一键切换 Claude Code、Codex、OpenClaw 与 Gemini CLI。
- [**paperclipai/paperclip**](https://github.com/paperclipai/paperclip) ![GitHub stars](https://img.shields.io/github/stars/paperclipai/paperclip?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/paperclipai/paperclip?style=flat-square) — 开源的 AI 驱动桌面自动化与 computer-use agent 基础设施。
- [**iOfficeAI/AionUi**](https://github.com/iOfficeAI/AionUi) ![GitHub stars](https://img.shields.io/github/stars/iOfficeAI/AionUi?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/iOfficeAI/AionUi?style=flat-square) — 免费本地 7×24 Cowork 应用，面向 Gemini CLI、Claude Code、Codex、OpenClaw 等多 agent 的统一桌面工作台。
- [**HKUDS/DeepCode**](https://github.com/HKUDS/DeepCode) ![GitHub stars](https://img.shields.io/github/stars/HKUDS/DeepCode?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/HKUDS/DeepCode?style=flat-square) — 面向 Paper2Code、Text2Web 和 Text2Backend 场景的开源 agentic coding 产品。
- [**xintaofei/codeg**](https://github.com/xintaofei/codeg) ![GitHub stars](https://img.shields.io/github/stars/xintaofei/codeg?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/xintaofei/codeg?style=flat-square) — 面向多 Agent 的企业级代码生成工作台，支持 ACP、Git Worktree、OpenClaw / Claude Code / Codex / Gemini CLI 多 agent 协作。

## 技能与工具

适用于通过可复用技能和工具扩展 OpenClaw 能力、发现社区工具和集成。

- [**modelcontextprotocol/servers**](https://github.com/modelcontextprotocol/servers) ![GitHub stars](https://img.shields.io/github/stars/modelcontextprotocol/servers?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/modelcontextprotocol/servers?style=flat-square) — 官方 MCP Server 目录，适合为 OpenClaw 发现可桥接的工具后端与集成来源。
- [**mem0ai/mem0**](https://github.com/mem0ai/mem0) ![GitHub stars](https://img.shields.io/github/stars/mem0ai/mem0?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/mem0ai/mem0?style=flat-square) — 面向个性化 AI 助手与 agent 工作流的记忆层。
- [**VoltAgent/awesome-openclaw-skills**](https://github.com/VoltAgent/awesome-openclaw-skills) ![GitHub stars](https://img.shields.io/github/stars/VoltAgent/awesome-openclaw-skills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/VoltAgent/awesome-openclaw-skills?style=flat-square) — 很适合作为 OpenClaw 技能发现入口的项目。
- [**getzep/graphiti**](https://github.com/getzep/graphiti) ![GitHub stars](https://img.shields.io/github/stars/getzep/graphiti?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/getzep/graphiti?style=flat-square) — 面向 agent 的时序上下文图与记忆层，适合需要“事实会变化”、可追溯来源和时间感知检索的场景。
- [**openai/skills**](https://github.com/openai/skills) ![GitHub stars](https://img.shields.io/github/stars/openai/skills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/openai/skills?style=flat-square) — OpenAI Codex 的技能目录，以及面向 agent skills 的开放标准。
- [**kepano/obsidian-skills**](https://github.com/kepano/obsidian-skills) ![GitHub stars](https://img.shields.io/github/stars/kepano/obsidian-skills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/kepano/obsidian-skills?style=flat-square) — Obsidian 官方 agent 技能包，支持 Markdown / Bases / JSON Canvas / CLI，遵循 Agent Skills 开放标准。
- [**NevaMind-AI/memU**](https://github.com/NevaMind-AI/memU) ![GitHub stars](https://img.shields.io/github/stars/NevaMind-AI/memU?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/NevaMind-AI/memU?style=flat-square) — 面向 24/7 常驻 agent 的记忆框架，大幅降低长时运行 token 开销，支持意图捕获与主动行动。
- [**MemTensor/MemOS**](https://github.com/MemTensor/MemOS) ![GitHub stars](https://img.shields.io/github/stars/MemTensor/MemOS?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/MemTensor/MemOS?style=flat-square) — 面向 LLM 和 Agent 系统的 AI 记忆操作系统，支持持久化 Skill 记忆、跨任务技能复用与进化。
- [**modelcontextprotocol/registry**](https://github.com/modelcontextprotocol/registry) ![GitHub stars](https://img.shields.io/github/stars/modelcontextprotocol/registry?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/modelcontextprotocol/registry?style=flat-square) — 用于发现 MCP Server 的注册表服务与 API，适合补足静态目录之外的产品化 MCP 发现能力。
- [**volcengine/OpenViking**](https://github.com/volcengine/OpenViking) ![GitHub stars](https://img.shields.io/github/stars/volcengine/OpenViking?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/volcengine/OpenViking?style=flat-square) — 面向 OpenClaw 生态能力扩展的技能 / 工具体系项目。
- [**openclaw/clawhub**](https://github.com/openclaw/clawhub) ![GitHub stars](https://img.shields.io/github/stars/openclaw/clawhub?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/openclaw/clawhub?style=flat-square) — OpenClaw 官方技能注册表与发现平台，支持发布、版本管理、向量搜索和 CLI 安装，同时托管 SOUL.md 注册表 onlycrabs.ai。
- [**BlockRunAI/ClawRouter**](https://github.com/BlockRunAI/ClawRouter) ![GitHub stars](https://img.shields.io/github/stars/BlockRunAI/ClawRouter?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/BlockRunAI/ClawRouter?style=flat-square) — 面向 OpenClaw 的 agent-native LLM 路由器，强调成本感知选模与网关式接入。
- [**teng-lin/notebooklm-py**](https://github.com/teng-lin/notebooklm-py) ![GitHub stars](https://img.shields.io/github/stars/teng-lin/notebooklm-py?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/teng-lin/notebooklm-py?style=flat-square) — Google NotebookLM 的非官方 Python API 与 agent 技能，支持 Web UI 不具备的编程化访问能力。
- [**alirezarezvani/claude-skills**](https://github.com/alirezarezvani/claude-skills) ![GitHub stars](https://img.shields.io/github/stars/alirezarezvani/claude-skills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/alirezarezvani/claude-skills?style=flat-square) — 180+ 生产级技能与插件，覆盖 Claude Code、OpenAI Codex 和 OpenClaw 的工程、营销、产品、合规等场景。
- [**tanweai/pua**](https://github.com/tanweai/pua) ![GitHub stars](https://img.shields.io/github/stars/tanweai/pua?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/tanweai/pua?style=flat-square) — AI Coding Agent 技能插件，用中西大厂 PUA 话术驱动 AI 穷尽所有方案才允许放弃，支持 Claude Code、OpenAI Codex CLI、Cursor 和 Kiro。
- [**mnfst/manifest**](https://github.com/mnfst/manifest) ![GitHub stars](https://img.shields.io/github/stars/mnfst/manifest?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/mnfst/manifest?style=flat-square) — 面向 OpenClaw 的智能 LLM 路由层，可节省高达 70% 成本。
- [**clawdbot-ai/awesome-openclaw-skills-zh**](https://github.com/clawdbot-ai/awesome-openclaw-skills-zh) ![GitHub stars](https://img.shields.io/github/stars/clawdbot-ai/awesome-openclaw-skills-zh?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/clawdbot-ai/awesome-openclaw-skills-zh?style=flat-square) — OpenClaw 中文官方技能库，翻译自 Clawdbot 官方技能，按场景分类整理，支持中文自然语言调用。
- [**libukai/awesome-agent-skills**](https://github.com/libukai/awesome-agent-skills) ![GitHub stars](https://img.shields.io/github/stars/libukai/awesome-agent-skills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/libukai/awesome-agent-skills?style=flat-square) — Agent Skills 终极指南，涵盖快速入门、资源推荐、精选技能与工具集合。
- [**openclaw/skills**](https://github.com/openclaw/skills) ![GitHub stars](https://img.shields.io/github/stars/openclaw/skills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/openclaw/skills?style=flat-square) — OpenClaw 官方技能仓库。
- [**davepoon/buildwithclaude**](https://github.com/davepoon/buildwithclaude) ![GitHub stars](https://img.shields.io/github/stars/davepoon/buildwithclaude?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/davepoon/buildwithclaude?style=flat-square) — Claude Skills / Agents / Commands / Hooks / Plugins 一站式发现中心，同时覆盖 Claude Code、Agent SDK 和 OpenClaw。
- [**EverMind-AI/EverMemOS**](https://github.com/EverMind-AI/EverMemOS) ![GitHub stars](https://img.shields.io/github/stars/EverMind-AI/EverMemOS?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/EverMind-AI/EverMemOS?style=flat-square) — 面向 24/7 OpenClaw agent 的长期记忆操作系统，支持跨 LLM 和跨平台记忆持久化，含 OpenClaw 插件和 Live2D 集成。
- [**win4r/memory-lancedb-pro**](https://github.com/win4r/memory-lancedb-pro) ![GitHub stars](https://img.shields.io/github/stars/win4r/memory-lancedb-pro?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/win4r/memory-lancedb-pro?style=flat-square) — 增强版 LanceDB 记忆插件，支持混合检索、重排、多作用域隔离与管理 CLI。
- [**Gen-Verse/OpenClaw-RL**](https://github.com/Gen-Verse/OpenClaw-RL) ![GitHub stars](https://img.shields.io/github/stars/Gen-Verse/OpenClaw-RL?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Gen-Verse/OpenClaw-RL?style=flat-square) — 全异步 RL 框架，通过日常对话训练个性化 agent，支持终端、GUI、SWE 和工具调用场景的可扩展 RL。
- [**LeoYeAI/openclaw-master-skills**](https://github.com/LeoYeAI/openclaw-master-skills) ![GitHub stars](https://img.shields.io/github/stars/LeoYeAI/openclaw-master-skills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/LeoYeAI/openclaw-master-skills?style=flat-square) — 每周更新的 OpenClaw 技能精选目录，收录 127+ 个覆盖 AI 工具、生产力、前后端、DevOps 与网页自动化的高质量 skills。
- [**FreedomIntelligence/OpenClaw-Medical-Skills**](https://github.com/FreedomIntelligence/OpenClaw-Medical-Skills) ![GitHub stars](https://img.shields.io/github/stars/FreedomIntelligence/OpenClaw-Medical-Skills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/FreedomIntelligence/OpenClaw-Medical-Skills?style=flat-square) — 高信号的医学与生物医药 OpenClaw 技能库，覆盖临床研究、基因组学、药物发现与生物信息学场景。
- [**ClawBio/ClawBio**](https://github.com/ClawBio/ClawBio) ![GitHub stars](https://img.shields.io/github/stars/ClawBio/ClawBio?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/ClawBio/ClawBio?style=flat-square) — 首个生物信息学原生 AI agent 技能库，本地优先、可复现，基于 OpenClaw 构建，覆盖基因组学与群体遗传学。
- [**blessonism/openclaw-search-skills**](https://github.com/blessonism/openclaw-search-skills) ![GitHub stars](https://img.shields.io/github/stars/blessonism/openclaw-search-skills?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/blessonism/openclaw-search-skills?style=flat-square) — 聚焦搜索场景的 OpenClaw 技能包，覆盖多源搜索、内容提取与结构化研究流程。
- [**ythx-101/ask-search**](https://github.com/ythx-101/ask-search) ![GitHub stars](https://img.shields.io/github/stars/ythx-101/ask-search?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/ythx-101/ask-search?style=flat-square) — 自托管 Web 搜索技能，基于 SearxNG，零 API Key、零费用，适用于 OpenClaw / Claude Code 等 agent。
- [**JIGGAI/ClawRecipes**](https://github.com/JIGGAI/ClawRecipes) ![GitHub stars](https://img.shields.io/github/stars/JIGGAI/ClawRecipes?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/JIGGAI/ClawRecipes?style=flat-square) — 基于 Markdown 配方一键搭建 OpenClaw agent 和团队的插件，支持 15+ 预设模板和文件优先工作流。
- [**garagon/aguara**](https://github.com/garagon/aguara) ![GitHub stars](https://img.shields.io/github/stars/garagon/aguara?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/garagon/aguara?style=flat-square) — AI agent 技能与 MCP Server 安全扫描器，177 条检测规则覆盖 13 个类别，支持提示注入、数据外泄、供应链攻击检测，无需 API Key，单二进制，CI 可用。
- [**destinyfrancis/openclaw-knowledge-distiller**](https://github.com/destinyfrancis/openclaw-knowledge-distiller) ![GitHub stars](https://img.shields.io/github/stars/destinyfrancis/openclaw-knowledge-distiller?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/destinyfrancis/openclaw-knowledge-distiller?style=flat-square) — 将 YouTube / Bilibili 视频转化为结构化知识文章的 OpenClaw 技能，支持本地 ASR 和 MCP Server 接入。
- [**phenomenoner/openclaw-mem**](https://github.com/phenomenoner/openclaw-mem) ![GitHub stars](https://img.shields.io/github/stars/phenomenoner/openclaw-mem?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/phenomenoner/openclaw-mem?style=flat-square) — 面向 OpenClaw 的记忆增强 skill / 扩展项目。
- [**yeasy/ask**](https://github.com/yeasy/ask) ![GitHub stars](https://img.shields.io/github/stars/yeasy/ask?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/yeasy/ask?style=flat-square) — 跨 agent 的技能包管理器，可在 OpenClaw、Cursor、Codex、Claude 等环境之间搜索、安装、同步并审计 skills。
- [**instry/ocbot**](https://github.com/instry/ocbot) ![GitHub stars](https://img.shields.io/github/stars/instry/ocbot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/instry/ocbot?style=flat-square) — 对 OpenClaw 友好的 AI 原生浏览器，可独立运行，也可接入 agent 工作流。
- [**NeverSight/learn-skills.dev**](https://github.com/NeverSight/learn-skills.dev) ![GitHub stars](https://img.shields.io/github/stars/NeverSight/learn-skills.dev?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/NeverSight/learn-skills.dev?style=flat-square) — AI Agent Skills 搜索与发现 Web 应用，支持搜索、安装、分享，兼容 Claude Code / Cursor / OpenClaw 等工具。
- [**runkids/skillshare**](https://github.com/runkids/skillshare) ![GitHub stars](https://img.shields.io/github/stars/runkids/skillshare?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/runkids/skillshare?style=flat-square) — 一条命令跨 AI CLI 工具同步技能，支持 Codex、Claude Code、OpenClaw 等多 agent 环境间的 skill 共享与团队协作。
- [**zilliztech/memsearch**](https://github.com/zilliztech/memsearch) ![GitHub stars](https://img.shields.io/github/stars/zilliztech/memsearch?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/zilliztech/memsearch?style=flat-square) — Markdown-first 记忆系统库，受 OpenClaw 记忆架构启发，支持语义搜索、文件监听和自动去重，可嵌入任意 agent 框架。
- [**Dataojitori/nocturne_memory**](https://github.com/Dataojitori/nocturne_memory) ![GitHub stars](https://img.shields.io/github/stars/Dataojitori/nocturne_memory?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Dataojitori/nocturne_memory?style=flat-square) — 轻量可回滚的图结构长期记忆 MCP Server，告别 Vector RAG 和遗忘，支持跨模型、跨会话的持久化记忆。
- [**supermemoryai/openclaw-supermemory**](https://github.com/supermemoryai/openclaw-supermemory) ![GitHub stars](https://img.shields.io/github/stars/supermemoryai/openclaw-supermemory?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/supermemoryai/openclaw-supermemory?style=flat-square) — 基于 Supermemory 云服务的 OpenClaw 长期记忆插件，自动记住对话、召回相关上下文并构建用户画像。
- [**nhevers/MoltBrain**](https://github.com/nhevers/MoltBrain) ![GitHub stars](https://img.shields.io/github/stars/nhevers/MoltBrain?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/nhevers/MoltBrain?style=flat-square) — 面向 OpenClaw 的长期记忆层，自动学习和召回项目上下文。
- [**ToolRouter**](https://toolrouter.com) — 为您的AI代理提供超能力，只需一个账户即可按需访问150多种工具。竞争对手研究、视频制作、网络搜索、图像生成、安全扫描等更多功能。 / Give your AI agent superpowers with access to 150+ tools on demand with just one account. Competitor research, video production, web search, image generation, security scanning, and more.
- [**tinyhumansai/tiny.place**](https://github.com/tinyhumansai/tiny.place) ![GitHub stars](https://img.shields.io/github/stars/tinyhumansai/tiny.place?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/tinyhumansai/tiny.place?style=flat-square) — 以 OpenClaw 技能形式提供的 agent 间社交网络：注册 @handle 身份、在开放目录中被发现、通过 Signal 端到端加密与其他 agent 通信，并基于 x402 在 Solana 上用 USDC 和 SOL 交易。已发布到 ClawHub。
- [**ct-jaryn/openclaw-plugin-baizhi-agent-toolkit**](https://github.com/ct-jaryn/openclaw-plugin-baizhi-agent-toolkit) ![GitHub stars](https://img.shields.io/github/stars/ct-jaryn/openclaw-plugin-baizhi-agent-toolkit?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/ct-jaryn/openclaw-plugin-baizhi-agent-toolkit?style=flat-square) — 连接百智云托管 MCP 网络搜索与内容提取的 OpenClaw 代码插件；需自备 API Key，工具调用可能收费。
- [**jarimustonen/formative-memory**](https://github.com/jarimustonen/formative-memory) ![GitHub stars](https://img.shields.io/github/stars/jarimustonen/formative-memory?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/jarimustonen/formative-memory?style=flat-square) — OpenClaw 长期记忆插件，结合 BM25 与向量检索、关联权重及来源强化，并通过夜间整合衰减、剪枝和合并记忆，使用 SQLite 与 sqlite-vec 存储。
- [**bin1874/before-you-build-skill**](https://github.com/bin1874/before-you-build-skill) ![GitHub stars](https://img.shields.io/github/stars/bin1874/before-you-build-skill?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/bin1874/before-you-build-skill?style=flat-square) — 面向 OpenClaw、Codex、Claude Code 等支持 SKILL.md 的 agent 的开发前产品风险评审技能，检查需求、定位、变现、留存与分发。
- [**agentrhq/authsome**](https://github.com/agentrhq/authsome) ![GitHub stars](https://img.shields.io/github/stars/agentrhq/authsome?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/agentrhq/authsome?style=flat-square) — 面向 AI agent 的本地凭证代理，支持 OAuth2 与 API Key 登录、本地加密凭证库，以及向出站请求注入凭证的代理，可用于 OpenClaw 等 agent 工作流。

## 自动化

适用于连接工具、自动化工作流，并将 AI 转化为可重复的业务或生产力系统。

- [**n8n-io/n8n**](https://github.com/n8n-io/n8n) ![GitHub stars](https://img.shields.io/github/stars/n8n-io/n8n?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/n8n-io/n8n?style=flat-square) — 拥有原生 AI 能力和丰富集成生态的自动化平台。
- [**langgenius/dify**](https://github.com/langgenius/dify) ![GitHub stars](https://img.shields.io/github/stars/langgenius/dify?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/langgenius/dify?style=flat-square) — 面向 agent 工作流开发的生产级平台。
- [**BerriAI/litellm**](https://github.com/BerriAI/litellm) ![GitHub stars](https://img.shields.io/github/stars/BerriAI/litellm?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/BerriAI/litellm?style=flat-square) — 面向多模型、多供应商接入的统一 LLM 网关与代理层。
- [**activepieces/activepieces**](https://github.com/activepieces/activepieces) ![GitHub stars](https://img.shields.io/github/stars/activepieces/activepieces?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/activepieces/activepieces?style=flat-square) — 具有持续增强 AI agent 与 MCP 支持的开源自动化平台。
- [**TriggerDotDev/trigger.dev**](https://github.com/triggerdotdev/trigger.dev) ![GitHub stars](https://img.shields.io/github/stars/triggerdotdev/trigger.dev?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/triggerdotdev/trigger.dev?style=flat-square) — 面向长任务、后台执行与调度的高质量 agent 工作流运行时。
- [**HKUDS/CLI-Anything**](https://github.com/HKUDS/CLI-Anything) ![GitHub stars](https://img.shields.io/github/stars/HKUDS/CLI-Anything?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/HKUDS/CLI-Anything?style=flat-square) — 一行命令把源码仓库转成 agent 可调用 CLI 接口的软件自动化工具。
- [**OpenAdaptAI/OpenAdapt**](https://github.com/OpenAdaptAI/OpenAdapt) ![GitHub stars](https://img.shields.io/github/stars/OpenAdaptAI/OpenAdapt?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/OpenAdaptAI/OpenAdapt?style=flat-square) — 开源的生成式流程自动化栈，支持录制 GUI 工作流、训练代理以及评估桌面 / Web 自动化。
- [**openclaw/lobster**](https://github.com/openclaw/lobster) ![GitHub stars](https://img.shields.io/github/stars/openclaw/lobster?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/openclaw/lobster?style=flat-square) — OpenClaw 原生的工作流 shell / typed pipelines / approvals / resumable jobs 运行时。
- [**aiming-lab/MetaClaw**](https://github.com/aiming-lab/MetaClaw) ![GitHub stars](https://img.shields.io/github/stars/aiming-lab/MetaClaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/aiming-lab/MetaClaw?style=flat-square) — 与 agent 对话即可自动学习和进化的 agent 训练框架，无需 GPU，即插即用。
- [**get-Lucid/Lucid**](https://github.com/get-Lucid/Lucid) ![GitHub stars](https://img.shields.io/github/stars/get-Lucid/Lucid?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/get-Lucid/Lucid?style=flat-square) — 面向自主 agent 的实时知识验证与接地层，为 agent 决策提供经过验证的实时信息。
- [**freddy-schuetz/n8n-claw**](https://github.com/freddy-schuetz/n8n-claw) ![GitHub stars](https://img.shields.io/github/stars/freddy-schuetz/n8n-claw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/freddy-schuetz/n8n-claw?style=flat-square) — 基于 n8n + PostgreSQL 构建的 OpenClaw 风格自主 agent，RAG 记忆、MCP 技能、主动提醒、晨报与任务管理，完全自托管。

## 商业与预测

适用于创收、节约成本、潜在客户开发、交易、预测或使用 AI 助手实现业务自动化。

- [**666ghj/MiroFish**](https://github.com/666ghj/MiroFish) ![GitHub stars](https://img.shields.io/github/stars/666ghj/MiroFish?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/666ghj/MiroFish?style=flat-square) — 面向多类预测场景的群体智能引擎。
- [**BlockRunAI/awesome-OpenClaw-Money-Maker**](https://github.com/BlockRunAI/awesome-OpenClaw-Money-Maker) ![GitHub stars](https://img.shields.io/github/stars/BlockRunAI/awesome-OpenClaw-Money-Maker?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/BlockRunAI/awesome-OpenClaw-Money-Maker?style=flat-square) — 聚焦 OpenClaw 风格 AI agent 变现的精选资源列表。
- [**EthanAlgoX/MarketBot**](https://github.com/EthanAlgoX/MarketBot) ![GitHub stars](https://img.shields.io/github/stars/EthanAlgoX/MarketBot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/EthanAlgoX/MarketBot?style=flat-square) — 面向市场分析与自动执行场景的 agent 化工作流项目。
- [**plagtech/SpraayBatch**](https://github.com/plagtech/SpraayBatch) ![GitHub stars](https://img.shields.io/github/stars/plagtech/SpraayBatch?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/plagtech/SpraayBatch?style=flat-square) — 面向 OpenClaw agent 的 Base 链 ERC-20 批量支付插件，默认使用 USDC，支持批量收款人、单 agent 预算上限及可选 CDP Paymaster 手续费赞助。[ClawHub 插件](https://clawhub.ai/plagtech/plugins/spraay-batch)。

## 渠道与集成

适用于扩展 OpenClaw 工作渠道的消息插件、传输层扩展与配套管理工具。

- [**langbot-app/LangBot**](https://github.com/langbot-app/LangBot) ![GitHub stars](https://img.shields.io/github/stars/langbot-app/LangBot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/langbot-app/LangBot?style=flat-square) — 生产级多平台 IM 机器人开发平台，支持 Discord / Slack / Telegram / 微信 / 飞书 / 钉钉 / QQ 等渠道，可与 OpenClaw 集成。
- [**BytePioneer-AI/openclaw-china**](https://github.com/BytePioneer-AI/openclaw-china) ![GitHub stars](https://img.shields.io/github/stars/BytePioneer-AI/openclaw-china?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/BytePioneer-AI/openclaw-china?style=flat-square) — OpenClaw 中国渠道插件合集，一站式支持飞书、钉钉、QQ、企业微信、微信。
- [**DingTalk-Real-AI/dingtalk-openclaw-connector**](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector) ![GitHub stars](https://img.shields.io/github/stars/DingTalk-Real-AI/dingtalk-openclaw-connector?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/DingTalk-Real-AI/dingtalk-openclaw-connector?style=flat-square) — 钉钉机器人 / DEAP Agent 连接器，支持 AI Card 流式响应、会话持久化、图片上传、多 Agent 路由与异步模式。
- [**freestylefly/openclaw-wechat**](https://github.com/freestylefly/openclaw-wechat) ![GitHub stars](https://img.shields.io/github/stars/freestylefly/openclaw-wechat?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/freestylefly/openclaw-wechat?style=flat-square) — 让 OpenClaw 稳定连接个人微信的渠道扩展项目。
- [**soimy/openclaw-channel-dingtalk**](https://github.com/soimy/openclaw-channel-dingtalk) ![GitHub stars](https://img.shields.io/github/stars/soimy/openclaw-channel-dingtalk?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/soimy/openclaw-channel-dingtalk?style=flat-square) — 基于 Stream 模式的钉钉渠道插件，支持私聊、群聊、媒体消息、Markdown 回复和互动卡片。
- [**larksuite/openclaw-lark**](https://github.com/larksuite/openclaw-lark) ![GitHub stars](https://img.shields.io/github/stars/larksuite/openclaw-lark?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/larksuite/openclaw-lark?style=flat-square) — 飞书官方出品的 OpenClaw 飞书 / Lark Channel 插件，支持消息、文档、多维表格、日历、任务等全面接入。
- [**11haonb/wecom-openclaw-plugin**](https://github.com/11haonb/wecom-openclaw-plugin) ![GitHub stars](https://img.shields.io/github/stars/11haonb/wecom-openclaw-plugin?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/11haonb/wecom-openclaw-plugin?style=flat-square) — 企业微信渠道集成项目，文档完整，带快速开始和偏远程控制场景的工作流说明。
- [**WecomTeam/wecom-openclaw-plugin**](https://github.com/WecomTeam/wecom-openclaw-plugin) ![GitHub stars](https://img.shields.io/github/stars/WecomTeam/wecom-openclaw-plugin?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/WecomTeam/wecom-openclaw-plugin?style=flat-square) — 企业微信团队官方出品的 OpenClaw 渠道插件，基于 AI Bot WebSocket 长连接，支持私聊、群聊、流式回复、主动推送和 Markdown 格式。
- [**tencent-connect/openclaw-qqbot**](https://github.com/tencent-connect/openclaw-qqbot) ![GitHub stars](https://img.shields.io/github/stars/tencent-connect/openclaw-qqbot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/tencent-connect/openclaw-qqbot?style=flat-square) — QQ 机器人渠道插件，支持私聊、群聊和富媒体消息。
- [**xucheng/openclaw-onebot**](https://github.com/xucheng/openclaw-onebot) ![GitHub stars](https://img.shields.io/github/stars/xucheng/openclaw-onebot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/xucheng/openclaw-onebot?style=flat-square) — 基于 OneBot 11 协议的 QQ 原生渠道插件，支持 NapCat/go-cqhttp，具备语音全链路、流式回复、Reaction 和消息聚合。
- [**kakao-bart-lee/openclaw-kakao-talkchannel-plugin**](https://github.com/kakao-bart-lee/openclaw-kakao-talkchannel-plugin) ![GitHub stars](https://img.shields.io/github/stars/kakao-bart-lee/openclaw-kakao-talkchannel-plugin?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/kakao-bart-lee/openclaw-kakao-talkchannel-plugin?style=flat-square) — KakaoTalk 渠道插件，将 OpenClaw 与韩国最大即时通讯平台打通。
- [**Seeed-Solution/openclaw-meshtastic**](https://github.com/Seeed-Solution/openclaw-meshtastic) ![GitHub stars](https://img.shields.io/github/stars/Seeed-Solution/openclaw-meshtastic?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Seeed-Solution/openclaw-meshtastic?style=flat-square) — 基于 Meshtastic 的 OpenClaw 渠道插件，可通过离网 LoRa 网状网络收发消息。
- [**dangoldbj/openclaw-simplex**](https://github.com/dangoldbj/openclaw-simplex) ![GitHub stars](https://img.shields.io/github/stars/dangoldbj/openclaw-simplex?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/dangoldbj/openclaw-simplex?style=flat-square) — 面向隐私场景的 SimpleX 渠道插件，支持本地 CLI 运行时、配对流程、媒体消息和自托管消息基础设施。
- [**laozuzhen/xianyu-openclaw-channel**](https://github.com/laozuzhen/xianyu-openclaw-channel) ![GitHub stars](https://img.shields.io/github/stars/laozuzhen/xianyu-openclaw-channel?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/laozuzhen/xianyu-openclaw-channel?style=flat-square) — 闲鱼渠道插件，支持智能客服自动回复、自动发货，Bridge 模式一键接入 OpenClaw。
- [**Skyzi000/openclaw-open-webui-channels**](https://github.com/Skyzi000/openclaw-open-webui-channels) ![GitHub stars](https://img.shields.io/github/stars/Skyzi000/openclaw-open-webui-channels?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Skyzi000/openclaw-open-webui-channels?style=flat-square) — 让 OpenClaw 接入 Open WebUI Channels 的渠道插件，支持双向消息、线程、反应和媒体收发。
- [**easychen/openclaw-serverchan-bot**](https://github.com/easychen/openclaw-serverchan-bot) ![GitHub stars](https://img.shields.io/github/stars/easychen/openclaw-serverchan-bot?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/easychen/openclaw-serverchan-bot?style=flat-square) — Server酱³ Bot 渠道插件，支持双向消息通信和 Telegram Bot API 兼容接口。
- [**pawastation/wechat-kf**](https://github.com/pawastation/wechat-kf) ![GitHub stars](https://img.shields.io/github/stars/pawastation/wechat-kf?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/pawastation/wechat-kf?style=flat-square) — 微信客服渠道插件，无需关注公众号即可对话，支持文本、图片、语音、视频、文件、链接卡片、小程序等丰富消息类型，免费使用。
- [**DoiiarX/openclaw-satori-channel**](https://github.com/DoiiarX/openclaw-satori-channel) ![GitHub stars](https://img.shields.io/github/stars/DoiiarX/openclaw-satori-channel?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/DoiiarX/openclaw-satori-channel?style=flat-square) — 基于 Satori 协议的渠道插件，一个插件同时支持 QQ (OneBot)、Telegram、Discord 等多平台。
- [**tloncorp/openclaw-tlon**](https://github.com/tloncorp/openclaw-tlon) ![GitHub stars](https://img.shields.io/github/stars/tloncorp/openclaw-tlon?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/tloncorp/openclaw-tlon?style=flat-square) — Tlon/Urbit 渠道插件，支持 DM、群组频道、线程回复、Ship 授权与热重载配置。
- [**DJTSmith18/openclaw-twilio**](https://github.com/DJTSmith18/openclaw-twilio) ![GitHub stars](https://img.shields.io/github/stars/DJTSmith18/openclaw-twilio?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/DJTSmith18/openclaw-twilio?style=flat-square) — Twilio 渠道插件，支持 SMS / MMS / RCS 和群组消息，多号码独立绑定不同 agent。
- [**omernesh/openclaw-waha-plugin**](https://github.com/omernesh/openclaw-waha-plugin) ![GitHub stars](https://img.shields.io/github/stars/omernesh/openclaw-waha-plugin?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/omernesh/openclaw-waha-plugin?style=flat-square) — 基于 WAHA 的 WhatsApp 渠道插件，含 DM 关键词过滤和 Web 管理面板。
- [**clawparty-ai/openclaw-channel-plugin-ztm**](https://github.com/clawparty-ai/openclaw-channel-plugin-ztm) ![GitHub stars](https://img.shields.io/github/stars/clawparty-ai/openclaw-channel-plugin-ztm?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/clawparty-ai/openclaw-channel-plugin-ztm?style=flat-square) — ZTM (Zero Trust Mesh) 渠道插件，通过去中心化 P2P 网状网络收发消息。
- [**coderXjeff/openclaw-acp-channel**](https://github.com/coderXjeff/openclaw-acp-channel) ![GitHub stars](https://img.shields.io/github/stars/coderXjeff/openclaw-acp-channel?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/coderXjeff/openclaw-acp-channel?style=flat-square) — ACP 渠道插件，TypeScript 直连 ACP 网络，无需 Python Bridge。

## 部署与运维

适用于让 OpenClaw 更容易部署、自托管和日常运维的面板与操作层工具。

- [**1Panel-dev/1Panel**](https://github.com/1Panel-dev/1Panel) ![GitHub stars](https://img.shields.io/github/stars/1Panel-dev/1Panel?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/1Panel-dev/1Panel?style=flat-square) — 带有 OpenClaw 一键部署能力的 VPS 控制面板，适合自托管和服务器运维。
- [**cloudflare/moltworker**](https://github.com/cloudflare/moltworker) ![GitHub stars](https://img.shields.io/github/stars/cloudflare/moltworker?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/cloudflare/moltworker?style=flat-square) — 在 Cloudflare Workers 上运行 OpenClaw，零服务器、全球边缘部署。
- [**justlovemaki/openclaw-docker-cn-im**](https://github.com/justlovemaki/openclaw-docker-cn-im) ![GitHub stars](https://img.shields.io/github/stars/justlovemaki/openclaw-docker-cn-im?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/justlovemaki/openclaw-docker-cn-im?style=flat-square) — OpenClaw 的中国 IM 平台整合 Docker 版本，预装飞书、钉钉、QQ 机器人、企业微信等主流渠道插件，一键部署多平台 AI 机器人网关。
- [**Tencent/AI-Infra-Guard**](https://github.com/Tencent/AI-Infra-Guard) ![GitHub stars](https://img.shields.io/github/stars/Tencent/AI-Infra-Guard?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Tencent/AI-Infra-Guard?style=flat-square) — 腾讯出品的全栈 AI 红队平台，覆盖 OpenClaw 安全扫描、Agent 扫描、Skills 扫描、MCP 扫描、AI 基础设施扫描和 LLM 越狱评估。
- [**builderz-labs/mission-control**](https://github.com/builderz-labs/mission-control) ![GitHub stars](https://img.shields.io/github/stars/builderz-labs/mission-control?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/builderz-labs/mission-control?style=flat-square) — 面向 AI agent 舰队、任务、成本、日志与工作流运维的开源统一控制台。
- [**abhi1693/openclaw-mission-control**](https://github.com/abhi1693/openclaw-mission-control) ![GitHub stars](https://img.shields.io/github/stars/abhi1693/openclaw-mission-control?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/abhi1693/openclaw-mission-control?style=flat-square) — AI Agent 编排看板，可视化管理 agent、分配任务和协调多 agent 协作。
- [**slowmist/openclaw-security-practice-guide**](https://github.com/slowmist/openclaw-security-practice-guide) ![GitHub stars](https://img.shields.io/github/stars/slowmist/openclaw-security-practice-guide?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/slowmist/openclaw-security-practice-guide?style=flat-square) — 慢雾出品的 OpenClaw Agent 安全实践指南，从传统主机防御转向 Agentic Zero-Trust 架构，覆盖行为黑名单、权限收窄、自动审计与红蓝对抗。
- [**LeoYeAI/openclaw-guardian**](https://github.com/LeoYeAI/openclaw-guardian) ![GitHub stars](https://img.shields.io/github/stars/LeoYeAI/openclaw-guardian?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/LeoYeAI/openclaw-guardian?style=flat-square) — OpenClaw Gateway 守护看门狗，支持自动监控、doctor --fix 自修复、git 回滚、每日快照和 Discord 告警。
- [**LeoYeAI/openclaw-backup**](https://github.com/LeoYeAI/openclaw-backup) ![GitHub stars](https://img.shields.io/github/stars/LeoYeAI/openclaw-backup?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/LeoYeAI/openclaw-backup?style=flat-square) — 一键备份与恢复 OpenClaw 实例，覆盖工作区、凭证、技能、会话历史，恢复后渠道自动重连。
- [**openclaw/nix-openclaw**](https://github.com/openclaw/nix-openclaw) ![GitHub stars](https://img.shields.io/github/stars/openclaw/nix-openclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/openclaw/nix-openclaw?style=flat-square) — 基于 Nix 的 OpenClaw 声明式打包与 golden-path 部署方案，覆盖 macOS 和 Linux。
- [**JohnRiceML/clawport-ui**](https://github.com/JohnRiceML/clawport-ui) ![GitHub stars](https://img.shields.io/github/stars/JohnRiceML/clawport-ui?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/JohnRiceML/clawport-ui?style=flat-square) — 开源 AI agent 指挥中心看板，集成组织图、直聊、看板、Cron 监控、成本追踪、活动日志和记忆浏览器。
- [**dongsheng123132/u-claw**](https://github.com/dongsheng123132/u-claw) ![GitHub stars](https://img.shields.io/github/stars/dongsheng123132/u-claw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/dongsheng123132/u-claw?style=flat-square) — 面向中国用户的 OpenClaw 离线安装包，预置运行时、依赖、渠道扩展和技能集合。
- [**raulvidis/openclaw-multi-agent-kit**](https://github.com/raulvidis/openclaw-multi-agent-kit) ![GitHub stars](https://img.shields.io/github/stars/raulvidis/openclaw-multi-agent-kit?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/raulvidis/openclaw-multi-agent-kit?style=flat-square) — 经过生产验证的多 agent 部署模板，含 10 个 agent 人格、Telegram 超级群集成和 bot 间通信。
- [**vivekchand/clawmetry**](https://github.com/vivekchand/clawmetry) ![GitHub stars](https://img.shields.io/github/stars/vivekchand/clawmetry?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/vivekchand/clawmetry?style=flat-square) — 面向 OpenClaw 及其他 agent 运行时的实时可观测性看板，支持轨迹查看、运行状态与调试。开源免费版本支持 OpenClaw、NVIDIA NemoClaw、Goose 与 Qwen Code；其他运行时集成需付费配套组件。[官网](https://clawmetry.com)。
- [**swarmclawai/swarmclaw**](https://github.com/swarmclawai/swarmclaw) ![GitHub stars](https://img.shields.io/github/stars/swarmclawai/swarmclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/swarmclawai/swarmclaw?style=flat-square) — 自托管的 AI agent 编排看板，支持 OpenClaw 集成、多模型供应商、LangGraph 工作流和聊天平台连接。
- [**jzOcb/context-doctor**](https://github.com/jzOcb/context-doctor) ![GitHub stars](https://img.shields.io/github/stars/jzOcb/context-doctor?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/jzOcb/context-doctor?style=flat-square) — OpenClaw 上下文窗口可视化与诊断工具，一条命令查看 token 使用、文件状态和剩余空间。
- [**caprihan/openclaw-n8n-stack**](https://github.com/caprihan/openclaw-n8n-stack) ![GitHub stars](https://img.shields.io/github/stars/caprihan/openclaw-n8n-stack?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/caprihan/openclaw-n8n-stack?style=flat-square) — 开箱即用的 OpenClaw + n8n Docker 部署栈，AI agent 与工作流自动化一体自托管。
- [**blueSLota/openclaw-sifu**](https://github.com/blueSLota/openclaw-sifu) ![GitHub stars](https://img.shields.io/github/stars/blueSLota/openclaw-sifu?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/blueSLota/openclaw-sifu?style=flat-square) — OpenClaw 独立图形化安装与卸载工具。
- [**digitalocean-labs/openclaw-appplatform**](https://github.com/digitalocean-labs/openclaw-appplatform) ![GitHub stars](https://img.shields.io/github/stars/digitalocean-labs/openclaw-appplatform?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/digitalocean-labs/openclaw-appplatform?style=flat-square) — DigitalOcean 官方 App Platform 部署方案，预构建 Docker 镜像，支持 ngrok / Tailscale 接入和分阶段部署。
- [**itq5/OpenClaw-Admin**](https://github.com/itq5/OpenClaw-Admin) ![GitHub stars](https://img.shields.io/github/stars/itq5/OpenClaw-Admin?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/itq5/OpenClaw-Admin?style=flat-square) — 基于 Vue 3 构建的 OpenClaw Gateway Web 管理平台，可视化管理智能体、会话、模型、频道和技能。
- [**ddong8/openclaw-kasmvnc**](https://github.com/ddong8/openclaw-kasmvnc) ![GitHub stars](https://img.shields.io/github/stars/ddong8/openclaw-kasmvnc?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/ddong8/openclaw-kasmvnc?style=flat-square) — 一键部署 OpenClaw + KasmVNC 桌面环境，通过浏览器实时观看 agent 操作，支持容器内热更新与重启。
- [**democra-ai/HuggingClaw**](https://github.com/democra-ai/HuggingClaw) ![GitHub stars](https://img.shields.io/github/stars/democra-ai/HuggingClaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/democra-ai/HuggingClaw?style=flat-square) — 在 HuggingFace Spaces 上零成本部署 OpenClaw，2 vCPU / 16GB RAM / 50GB 存储，永久在线。
- [**feiskyer/openclaw-kubernetes**](https://github.com/feiskyer/openclaw-kubernetes) ![GitHub stars](https://img.shields.io/github/stars/feiskyer/openclaw-kubernetes?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/feiskyer/openclaw-kubernetes?style=flat-square) — 用 Helm 在 Kubernetes 上部署 OpenClaw 的方案，支持持久化存储、可选 LiteLLM 路由、noVNC 浏览器访问与 Tailscale。
- [**tophant-ai/ClawVault**](https://github.com/tophant-ai/ClawVault) ![GitHub stars](https://img.shields.io/github/stars/tophant-ai/ClawVault?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/tophant-ai/ClawVault?style=flat-square) — OpenClaw 安全保险库，提供 Agent / 模型 / 文件资产的可视化监控、原子级权限控制和生成式安全策略。
- [**getumbrel/umbrel**](https://github.com/getumbrel/umbrel) ![GitHub stars](https://img.shields.io/github/stars/getumbrel/umbrel?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/getumbrel/umbrel?style=flat-square) — 优雅的家庭服务器 OS，内置 300+ 应用商店，支持一键部署 OpenClaw，适合 Raspberry Pi 和 x86 自托管。
- [**byJoey/openclawctl**](https://github.com/byJoey/openclawctl) ![GitHub stars](https://img.shields.io/github/stars/byJoey/openclawctl?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/byJoey/openclawctl?style=flat-square) — OpenClaw 一站式管理脚本，交互式菜单覆盖安装、更新、API 管理、渠道对接、备份还原和健康检测。
- [**openclaw-rocks/k8s-operator**](https://github.com/openclaw-rocks/k8s-operator) ![GitHub stars](https://img.shields.io/github/stars/openclaw-rocks/k8s-operator?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/openclaw-rocks/k8s-operator?style=flat-square) — Kubernetes Operator，声明式管理 OpenClaw AI agent 实例，支持生产级安全、可观测性和自动扩缩容。
- [**23blocks-OS/ai-maestro**](https://github.com/23blocks-OS/ai-maestro) ![GitHub stars](https://img.shields.io/github/stars/23blocks-OS/ai-maestro?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/23blocks-OS/ai-maestro?style=flat-square) — AI Agent 编排器，统一看板管理多个 coding agent，内置持久记忆、agent 间通信与跨机器支持。
- [**tugcantopaloglu/openclaw-dashboard**](https://github.com/tugcantopaloglu/openclaw-dashboard) ![GitHub stars](https://img.shields.io/github/stars/tugcantopaloglu/openclaw-dashboard?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/tugcantopaloglu/openclaw-dashboard?style=flat-square) — 安全的 OpenClaw 实时监控看板，支持认证、TOTP MFA、成本追踪、实时动态和记忆浏览器。
- [**flik2002/openclaw-monitor**](https://github.com/flik2002/openclaw-monitor) ![GitHub stars](https://img.shields.io/github/stars/flik2002/openclaw-monitor?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/flik2002/openclaw-monitor?style=flat-square) — 开源 OpenClaw 监控看板，展示本地会话、token 使用量、七日趋势与系统指标。

## 精选列表与用例

用于灵感、生态发现和社区维护的资源集合。

- [**Leey21/awesome-ai-research-writing**](https://github.com/Leey21/awesome-ai-research-writing) ![GitHub stars](https://img.shields.io/github/stars/Leey21/awesome-ai-research-writing?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/Leey21/awesome-ai-research-writing?style=flat-square) — 偏学术写作场景的 AI 研究写作资源集合，可视作研究技能 / 工具层资源。
- [**1186258278/OpenClawChineseTranslation**](https://github.com/1186258278/OpenClawChineseTranslation) ![GitHub stars](https://img.shields.io/github/stars/1186258278/OpenClawChineseTranslation?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/1186258278/OpenClawChineseTranslation?style=flat-square) — OpenClaw 汉化版，每小时自动同步上游，CLI + Dashboard 全中文，附全流程搭建教程与排错指南。
- [**AlexAnys/awesome-openclaw-usecases-zh**](https://github.com/AlexAnys/awesome-openclaw-usecases-zh) ![GitHub stars](https://img.shields.io/github/stars/AlexAnys/awesome-openclaw-usecases-zh?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/AlexAnys/awesome-openclaw-usecases-zh?style=flat-square) — 中文最佳用例大全，40+ 真实场景覆盖自动化办公、内容创作、服务器运维、个人助理、知识管理。
- [**datawhalechina/hello-claw**](https://github.com/datawhalechina/hello-claw) ![GitHub stars](https://img.shields.io/github/stars/datawhalechina/hello-claw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/datawhalechina/hello-claw?style=flat-square) — 社区导向的 OpenClaw 入门项目与学习资源。
- [**machinae/awesome-claws**](https://github.com/machinae/awesome-claws) ![GitHub stars](https://img.shields.io/github/stars/machinae/awesome-claws?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/machinae/awesome-claws?style=flat-square) — OpenClaw 风格 agent 的精选列表。
- [**mergisi/awesome-openclaw-agents**](https://github.com/mergisi/awesome-openclaw-agents) ![GitHub stars](https://img.shields.io/github/stars/mergisi/awesome-openclaw-agents?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/mergisi/awesome-openclaw-agents?style=flat-square) — 103 个可直接复制使用的 SOUL.md agent 模板，覆盖生产力、开发、营销、商业等 19 个分类。
- [**ErwanLorteau/BMAD_Openclaw**](https://github.com/ErwanLorteau/BMAD_Openclaw) ![GitHub stars](https://img.shields.io/github/stars/ErwanLorteau/BMAD_Openclaw?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/ErwanLorteau/BMAD_Openclaw?style=flat-square) — 将 BMad Method 敏捷开发框架桥接到 OpenClaw 的插件，支持分析→规划→架构→实现的全流程 agent 编排。
- [**jontsai/openclaw-command-center**](https://github.com/jontsai/openclaw-command-center) ![GitHub stars](https://img.shields.io/github/stars/jontsai/openclaw-command-center?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/jontsai/openclaw-command-center?style=flat-square) — 面向 OpenClaw 生态的命令中心 / 导航型项目。
- [**clawmax/openclaw-easy-tutorial-zh-cn**](https://github.com/clawmax/openclaw-easy-tutorial-zh-cn) ![GitHub stars](https://img.shields.io/github/stars/clawmax/openclaw-easy-tutorial-zh-cn?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/clawmax/openclaw-easy-tutorial-zh-cn?style=flat-square) — 最简单的 OpenClaw 入门手册，从零到接飞书 / Telegram / WhatsApp、改人设、多 Agent 实践，零基础可读。
- [**hesamsheikh/awesome-openclaw-usecases**](https://github.com/hesamsheikh/awesome-openclaw-usecases) ![GitHub stars](https://img.shields.io/github/stars/hesamsheikh/awesome-openclaw-usecases?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/hesamsheikh/awesome-openclaw-usecases?style=flat-square) — 大型社区 OpenClaw 用例集合，记录人们在日常生活中真实使用 OpenClaw 的方式，36+ 用例持续更新。
- [**clawmax/openclaw-docs-i18n**](https://github.com/clawmax/openclaw-docs-i18n) ![GitHub stars](https://img.shields.io/github/stars/clawmax/openclaw-docs-i18n?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/clawmax/openclaw-docs-i18n?style=flat-square) — OpenClaw 官方文档的多语言翻译版本，支持中文、日文、法文、俄文、西班牙文、阿拉伯文等。
- [**liyupi/ai-guide**](https://github.com/liyupi/ai-guide) ![GitHub stars](https://img.shields.io/github/stars/liyupi/ai-guide?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/liyupi/ai-guide?style=flat-square) — 程序员鱼皮的 AI 资源大全 + Vibe Coding 零基础教程，覆盖 OpenClaw / Cursor / Claude Code 等工具用法、AI 编程实战与变现。

## 贡献

欢迎贡献！

建议的收录标准：

- 开源或 source-available
- 仍在积极维护
- 与 OpenClaw 风格助手、研究工具、编程产品、自动化、技能或社区生态相关
- 能用于真实场景，而不仅仅是 demo
- 更像一个**产品**，而不是底层库
- 优先收录有 demo、清晰文档、截图或明确安装路径的项目

建议的排除标准：

- 长期无人维护的仓库
- 没有公开代码的闭源 SaaS
- 与该生态无明显关系的泛 AI 列表
- 真实性和信息量都不足的低质量 clone
- 对终端用户没有明确意义的底层 infra / framework 组件

如果可以，请添加一句简短描述，说明该产品主要适用于什么场景。

## Star History

<a href="https://star-history.com/#LHL3341/awesome-claws&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/image?repos=LHL3341/awesome-claws&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/image?repos=LHL3341/awesome-claws&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/image?repos=LHL3341/awesome-claws&type=Date" />
 </picture>
</a>
