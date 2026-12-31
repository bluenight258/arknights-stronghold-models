# 明日方舟「卫戍协议」开源 AI 模型与训练项目索引

> 最后自动巡检时间：`2026-12-31T02:02:38Z` · 收录有效项目：**26** 个 · 机读清单：[projects.json](projects.json) · [云端权重本地接入指南](LOCAL_INTEGRATION_GUIDE.md) · [权重清单](weights_manifest.json) · [返回模型库首页](../README.md)

本目录持续追踪 GitHub 与模型托管平台上与《明日方舟》「卫戍协议（Stronghold Protocol / Garrison）」相关的 **AI 模型训练框架、公开权重、高速强化学习仿真环境、视觉识别模型与模型实机推理生态**。

按照本模型库约定，本目录**仅维护结构化索引、技术资料卡与原始权重直链，不直接搬运或存储任何第三方权重文件、动态库或游戏原始素材**；使用或二次开发前请务必核对原项目代码许可证与权重非商用声明。

## 分类速览

| 分类 | 数量 | 说明 |
|---|---:|---|
| [强化学习决策模型与训练框架](#rl-training) | 12 | 直接面向卫戍协议对局运营、站位或协同目标的模型架构与训练流水线。 |
| [高速 RL 仿真环境与测评基础设施](#rl-env-sim) | 4 | 提供 Rust/PyO3 Gym 环境、高速战斗模拟、轨迹诊断或统一测评回放的底座项目。 |
| [实机视觉识别与辅助模型](#vision-aux-model) | 1 | 面向实机画面感知的专用分类/检测神经网络模型及其权重说明。 |
| [模型实机推理与多大脑生态](#runtime-agent) | 9 | 集成或调用上述模型/策略的实机运行时、离线训练工作台、MCP 接口与规则基线对手。 |

<a id="rl-training"></a>
## 强化学习决策模型与训练框架

直接面向卫戍协议对局运营、站位或协同目标的模型架构与训练流水线。

| 项目仓库 | 简介与路线 | 权重/资源 | 代码许可 | 最近更新 | 资料卡 |
|---|---|---|---|---|---|
| [Archettto/alpha-ark](https://github.com/Archettto/alpha-ark) | 卫戍协议：盟约（规程 20 与四人联机）标杆强化学习项目，内置 Rust 高速对局/战斗引擎 sh_env、6 层… | 有公开权重/包（[v0.4.0](https://github.com/Archettto/alpha-ark/releases/tag/v0.4.0)） | `GPL-3.0` | `2026-12-30` | [详情](projects/archettto--alpha-ark.md) |
| [yzmyt123456/alpha-ark-siracusa](https://github.com/yzmyt123456/alpha-ark-siracusa) | 基于 AlphaArk 二次开发的叙拉古多乘区极速击杀专项强化学习仓库，面向四人联机终极模拟满员血池（poolHp… | 有公开权重/包（[外部托管](https://github.com/yzmyt123456/alpha-ark-siracusa/tree/main/sira_abyss/checkpoints)） | `GPL-3.0` | `2026-12-31` | [详情](projects/yzmyt123456--alpha-ark-siracusa.md) |
| [JayziLi/siracusa-ai](https://github.com/JayziLi/siracusa-ai) | 基于 AlphaArk 起步并深度演进的单人规程 20 强化学习项目，仓库直接公开叙拉古 V23（模拟 94.2%… | 有公开权重/包（[外部托管](https://github.com/JayziLi/siracusa-ai/tree/main/model)） | `GPL-3.0` | `2026-12-27` | [详情](projects/jayzili--siracusa-ai.md) |
| [jiyideshenke/alpha-ark-cond](https://github.com/jiyideshenke/alpha-ark-cond) | 基于 AlphaArk v0.3.1 扩展的通用条件策略网络，单网络适配 60 个开局策略 × 5 套技能/模组 … | 有公开权重/包（[econ-v0.3.1-cond](https://github.com/jiyideshenke/alpha-ark-cond/releases/tag/econ-v0.3.1-cond)） | `GPL-3.0` | `2026-12-23` | [详情](projects/jiyideshenke--alpha-ark-cond.md) |
| [bluenight258/arknights-stronghold-ai](https://github.com/bluenight258/arknights-stronghold-ai) | 本模型库配套主仓库，集成 AlphaArk 实机适配、MetaV3/血狼版/V4 特化模型训练、多盟约分支训练与 … | 有公开权重/包（[v0.8.41-2.8.01](https://github.com/bluenight258/arknights-stronghold-ai/releases/tag/v0.8.41-2.8.01)） | `AGPL-3.0` | `2026-12-30` | [详情](projects/bluenight258--arknights-stronghold-ai.md) |
| [bmryggdrasil/AlphaStronghold](https://github.com/bmryggdrasil/AlphaStronghold) | 独立设计的双脑解耦协同进化强化学习框架，采用非对称实体 Transformer 与 PPO + Same-Snap… | 有公开权重/包（[v1.0.0](https://github.com/bmryggdrasil/AlphaStronghold/releases/tag/v1.0.0)） | `MIT` | `2026-12-14` | [详情](projects/bmryggdrasil--alphastronghold.md) |
| [Stardust-minus/Stronghold-RL](https://github.com/Stardust-minus/Stronghold-RL) | 面向同人网页复刻版 AI 席位的端到端强化学习框架，包含环境、PPO 训练器、研究失败记录及零 GPU 纯 Jav… | 有公开权重/包（[v1.0.0](https://github.com/Stardust-minus/Stronghold-RL/releases/tag/v1.0.0)） | `GPL-3.0` | `2026-11-28` | [详情](projects/stardust-minus--stronghold-rl.md) |
| [CarlosDJY/garrison-rl](https://github.com/CarlosDJY/garrison-rl) | 基于 Stronghold-Protocol 离线模拟器训练规程 1–20 单人模式调度中心运营决策（买、卖、刷、… | 有公开权重/包（[v0.1](https://github.com/CarlosDJY/garrison-rl/releases/tag/v0.1)） | `GPL-3.0` | `2026-11-22` | [详情](projects/carlosdjy--garrison-rl.md) |
| [UnknownGlyph/GarrisonFarm](https://github.com/UnknownGlyph/GarrisonFarm) | 早期知名卫戍协议工具与规程强化学习实验仓库，包含 garrison_sim 模拟器桥接、BC/PPO 训练脚本、p… | 有公开权重/包（[v1.3](https://github.com/UnknownGlyph/GarrisonFarm/releases/tag/v1.3)） | `未声明` | `2026-11-17` | [详情](projects/unknownglyph--garrisonfarm.md) |
| [moranfanhua/stronghold-protocol-rl](https://github.com/moranfanhua/stronghold-protocol-rl) | 不依赖同人复刻模拟器的真机强化学习与离线模仿学习框架，结合 MAA 录制与主播实战录像抽帧构建三段式训练闭环。 | 仅代码/框架 | `未声明` | `2026-11-30` | [详情](projects/moranfanhua--stronghold-protocol-rl.md) |
| [QETarbon475-bit/alpha-ark-coop-ttk](https://github.com/QETarbon475-bit/alpha-ark-coop-ttk) | 基于 AlphaArk v0.3.1 的四人联合模拟（终极模拟）定向实验分支，尝试以隐秘 Boss 击杀时间（TT… | 仅代码/框架 | `GPL-3.0` | `2026-12-30` | [详情](projects/qetarbon475-bit--alpha-ark-coop-ttk.md) |
| [starrrin/alpha-ark](https://github.com/starrrin/alpha-ark) | 相对上游 Archettto/alpha-ark 拥有 5 条实质性原创提交的活跃修改分支，扩展了多策略支持与联机… | 仅代码/框架 | `GPL-3.0` | `2026-12-19` | [详情](projects/starrrin--alpha-ark.md) |

<a id="rl-env-sim"></a>
## 高速 RL 仿真环境与测评基础设施

提供 Rust/PyO3 Gym 环境、高速战斗模拟、轨迹诊断或统一测评回放的底座项目。

| 项目仓库 | 简介与路线 | 权重/资源 | 代码许可 | 最近更新 | 资料卡 |
|---|---|---|---|---|---|
| [ArkStrongholdRL/ArkGuardRL-Core](https://github.com/ArkStrongholdRL/ArkGuardRL-Core) | 面向卫戍协议单人规程 20（V3_1_2）的高性能 Gymnasium 强化学习环境，由 Rust 执行完整对局与… | 仅代码/框架（[v0.5.2](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/tag/v0.5.2)） | `GPL-3.0` | `2026-12-30` | [详情](projects/arkstrongholdrl--arkguardrl-core.md) |
| [134820134820/Arknights-Stronghold-Rust](https://github.com/134820134820/Arknights-Stronghold-Rust) | 专为批量对局推演、站位搜索与 RL 训练打造的纯 Rust 战斗与完整 1–4 席状态机核心，支持确定性 30/2… | 仅代码/框架（[v0.3.4](https://github.com/134820134820/Arknights-Stronghold-Rust/releases/tag/v0.3.4)） | `GPL-3.0` | `2026-12-30` | [详情](projects/134820134820--arknights-stronghold-rust.md) |
| [ArkStrongholdRL/ArkGuardRL-Viewer](https://github.com/ArkStrongholdRL/ArkGuardRL-Viewer) | 卫戍协议强化学习实验的独立本地可视化工具，支持浏览状态轨迹 JSONL、诊断报告、逐轮站位/装备/盟约变化并回放原… | 仅代码/框架 | `GPL-3.0` | `2026-11-12` | [详情](projects/arkstrongholdrl--arkguardrl-viewer.md) |
| [LittleDrinks/arknights](https://github.com/LittleDrinks/arknights) | 面向卫戍协议 Agent 研究的可复现评测框架，提供统一玩家同步接口 play(game)、多人伙伴基准套件、真人… | 仅代码/框架 | `GPL-3.0` | `2026-12-04` | [详情](projects/littledrinks--arknights.md) |

<a id="vision-aux-model"></a>
## 实机视觉识别与辅助模型

面向实机画面感知的专用分类/检测神经网络模型及其权重说明。

| 项目仓库 | 简介与路线 | 权重/资源 | 代码许可 | 最近更新 | 资料卡 |
|---|---|---|---|---|---|
| [ArkStrongholdRL/ArkHarness-ShopRecognition](https://github.com/ArkStrongholdRL/ArkHarness-ShopRecognition) | 专为卫戍协议普通商店与免费奖励卡面设计的神经网络图像分类模型，直接输出 203 类干员/物品 logits，降低纯… | 有公开权重/包（[外部托管](https://modelscope.cn/models/HarcoChen/ArkHarness-ShopRecognition)） | `Apache-2.0 (README/ModelScope)` | `2026-12-15` | [详情](projects/arkstrongholdrl--arkharness-shoprecognition.md) |

<a id="runtime-agent"></a>
## 模型实机推理与多大脑生态

集成或调用上述模型/策略的实机运行时、离线训练工作台、MCP 接口与规则基线对手。

| 项目仓库 | 简介与路线 | 权重/资源 | 代码许可 | 最近更新 | 资料卡 |
|---|---|---|---|---|---|
| [ArkStrongholdRL/ArkHarness](https://github.com/ArkStrongholdRL/ArkHarness) | 跨平台（Windows/macOS）卫戍协议自动化框架，内置 ONNX 版 AlphaArk、Siracusa V… | 有公开权重/包（[v0.7.0](https://github.com/ArkStrongholdRL/ArkHarness/releases/tag/v0.7.0)） | `GPL-3.0` | `2026-12-30` | [详情](projects/arkstrongholdrl--arkharness.md) |
| [Soapman233/Ark-auto](https://github.com/Soapman233/Ark-auto) | Windows 原生 WPF 卫戍协议桌面助手，融合 15 套流派知识库、离线对局策略训练面板（webtrain）… | 仅代码/框架 | `未声明` | `2026-12-30` | [详情](projects/soapman233--ark-auto.md) |
| [bombomdragon/arknights-stronghold-hub](https://github.com/bombomdragon/arknights-stronghold-hub) | 支持 macOS/Windows/Linux 的多大脑可插拔实机作战台，整合 AlphaArk v0.3.0 本地… | 仅代码/框架 | `未声明` | `2026-12-18` | [详情](projects/bombomdragon--arknights-stronghold-hub.md) |
| [yuzelingsha/stronghold-mcp](https://github.com/yuzelingsha/stronghold-mcp) | 标准 Model Context Protocol（MCP）服务端，让大模型 Agent 以普通玩家身份直连 St… | 仅代码/框架 | `MIT` | `2026-12-26` | [详情](projects/yuzelingsha--stronghold-mcp.md) |
| [HankDUMPLINGZhong/Stronghold-Protocol-AI](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI) | 为同人网页复刻版打造的纯本地规则 + 战斗预演具名 AI 队友（祖玛玛/阿尔图罗/拉维妮娅），无需 LLM 或 G… | 仅代码/框架（[zumama-v0.2.1](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/tag/zumama-v0.2.1)） | `GPL-3.0` | `2026-11-02` | [详情](projects/hankdumplingzhong--stronghold-protocol-ai.md) |
| [CuteFu/arknights-stronghold-protocol-toolkit](https://github.com/CuteFu/arknights-stronghold-protocol-toolkit) | 面向卫戍协议单人模拟的 Python AI 接入工具包，提供本地 MCP stdio 服务、Codex Skill… | 仅代码/框架 | `MIT` | `2026-12-10` | [详情](projects/cutefu--arknights-stronghold-protocol-toolkit.md) |
| [ArkStrongholdRL/ark-play-core](https://github.com/ArkStrongholdRL/ark-play-core) | ArkStrongholdRL 官方维护的共享原生 /ws 对局客户端内核，为 DSH 与 Codex 卫戍协议插… | 仅代码/框架 | `GPL-3.0` | `2026-12-26` | [详情](projects/arkstrongholdrl--ark-play-core.md) |
| [cygkk1122/ArkBridge-Public](https://github.com/cygkk1122/ArkBridge-Public) | 基于 MaaCore v6.22.0、OCR 与局部图像识别的 Windows / MuMu 实机桥接框架，把卫戍… | 仅代码/框架 | `未声明` | `2026-12-28` | [详情](projects/cygkk1122--arkbridge-public.md) |
| [montongyu/StrongholdHub](https://github.com/montongyu/StrongholdHub) | 面向《明日方舟》卫戍协议的 Windows x64 桌面工作台，集成实时只读监听、对局回放、战前推演、商店规划、自… | 仅代码/框架（[hub-preview-3](https://github.com/montongyu/StrongholdHub/releases/tag/hub-preview-3)） | `GPL-3.0` | `2026-12-30` | [详情](projects/montongyu--strongholdhub.md) |

## 巡检收录标准与排除原则

- **纳入范围**：公开可访问的卫戍协议强化学习/模仿学习/监督学习训练代码、公开发布的模型权重、面向 RL 的高速仿真环境与评测基线、实机专用视觉识别模型，以及实质性集成上述模型的推理框架。
- **自动排除**：相对上游无原创提交的纯镜像 Fork、非开源/不可访问仓库、纯数值计算器/纯战绩看板/无模型训练模块的辅助插件。
- **更新机制**：通过每日定时自动巡检扫描 GitHub 新项目、活跃派生分支与新 Release 资产；发现实质增量时自动提交新分支与 Pull Request，由仓库维护者审阅后合并。
