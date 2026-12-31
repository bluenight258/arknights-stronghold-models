# Arknights Stronghold AI（本模型库对应主程序与 RL 训练框架）

> 仓库：[bluenight258/arknights-stronghold-ai](https://github.com/bluenight258/arknights-stronghold-ai) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [bluenight258/arknights-stronghold-ai](https://github.com/bluenight258/arknights-stronghold-ai) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 35 / 6 |
| 代码许可证 | `AGPL-3.0` |
| 模型/权重许可说明 | 模型权重按本库 Releases 与 NOTICE.md（CC BY-NC 4.0 / 非商用）分发 |
| 适配赛季与口径 | 卫戍协议：盟约 / 规程 2.8.01（V3_1_1，单人/联机共享模型选择） |
| 最近推送时间 | `2026-12-30` |
| 最新 Release | [v0.8.41-2.8.01](https://github.com/bluenight258/arknights-stronghold-ai/releases/tag/v0.8.41-2.8.01)（2026-12-30） |

## 项目简介

本模型库配套主仓库，集成 AlphaArk 实机适配、MetaV3/血狼版/V4 特化模型训练、多盟约分支训练与 MaaFramework/PySide6 实机工作台。

## 模型架构与训练方法

- **模型/系统架构**：统一原生 CPU 引擎（bin/stronghold_engine_cpu.exe + engine_profiles.json 开关）+ AlphaArk 0.4.0（6 层经济 + placement-v0.3.0.genrs 单进程双模）+ MetaV3-Split D2 / Rain 0.4.0 / 血狼 / 兜底 / 条件 / 叙拉古 / 维多利亚原生配置 + Garrison SP3 / AlphaStronghold v440 ONNX 经济重排器 +「啊噗噜派 0.6」战斗决策器。
- **训练/优化方案**：基于定制 Rust sh_env 的离线 PPO 强化学习、多策略兜底/速杀/高叠层/V4 阿米娅与复奏特化训练、独立经济/摆位权重库及买卖/装备实机回执闭环。
- **接口与输入输出协议**：实机端通过 model_library.py 与可选 GitHub 镜像（STRONGHOLD_GH_PROXY）读取本仓库 v5/catalog.json（保留 catalog.json / v4/ 兼容）与 community/ 清单校验并安装纯权重数据包。

## 关键亮点与实证记录

- 本仓库（arknights-stronghold-models）的直接主程序与训练代码上游。
- v0.8.41-2.8.01（2026-12-30）已原生接入 AlphaArk 0.4.0 与 Rain 0.4.0、补全 60 个策略主动技能与买卖/装备实机回执、集成「啊噗噜派 0.6」战斗顾问与可选 GitHub 下载镜像（STRONGHOLD_GH_PROXY），便携包（583 MB）预装 MetaV3-Split D2、AlphaArk 0.4.0、Rain 0.4.0、叙拉古 V23 与维多利亚 V1 等多套开箱即用权重。

## 权重、Release 与外部资源链接

- [本仓库 R4 最新模型发布（v5 MetaV3-Split D2）](https://github.com/bluenight258/arknights-stronghold-models/releases/tag/models-v0.8.38-2.8.01-r4)
- [本仓库 R3 模型发布（V4 阿米娅 / 复奏）](https://github.com/bluenight258/arknights-stronghold-models/releases/tag/models-v0.8.37-2.8.01-r3)
- [本仓库 R2 基础组件发布（V8.3.5.4）](https://github.com/bluenight258/arknights-stronghold-models/releases/tag/models-v8.3.5.4-2.8.01-r2)
- **Release [v0.8.41-2.8.01](https://github.com/bluenight258/arknights-stronghold-ai/releases/tag/v0.8.41-2.8.01)**（2026-12-30）
  - [`StrongholdAI-V0.8.41-FullExperience-Portable-win64.zip`](https://github.com/bluenight258/arknights-stronghold-ai/releases/download/v0.8.41-2.8.01/StrongholdAI-V0.8.41-FullExperience-Portable-win64.zip)（556.08 MB）
  - [`StrongholdAI-V0.8.41-FullExperience-Portable-win64.zip.sha256`](https://github.com/bluenight258/arknights-stronghold-ai/releases/download/v0.8.41-2.8.01/StrongholdAI-V0.8.41-FullExperience-Portable-win64.zip.sha256)（1 KB）
  - [`StrongholdAI-V0.8.41-OnDemand-Setup-win64.exe.sha256`](https://github.com/bluenight258/arknights-stronghold-ai/releases/download/v0.8.41-2.8.01/StrongholdAI-V0.8.41-OnDemand-Setup-win64.exe.sha256)（1 KB）
- **Release [v0.8.39-2.8.01](https://github.com/bluenight258/arknights-stronghold-ai/releases/tag/v0.8.39-2.8.01)**（2026-12-30）
  - [`StrongholdAI-V0.8.39-FullExperience-Portable-win64.zip`](https://github.com/bluenight258/arknights-stronghold-ai/releases/download/v0.8.39-2.8.01/StrongholdAI-V0.8.39-FullExperience-Portable-win64.zip)（451.57 MB）
  - [`StrongholdAI-V0.8.39-FullExperience-Portable-win64.zip.sha256`](https://github.com/bluenight258/arknights-stronghold-ai/releases/download/v0.8.39-2.8.01/StrongholdAI-V0.8.39-FullExperience-Portable-win64.zip.sha256)（1 KB）
  - [`StrongholdAI-V0.8.39-OnDemand-Setup-win64.exe.sha256`](https://github.com/bluenight258/arknights-stronghold-ai/releases/download/v0.8.39-2.8.01/StrongholdAI-V0.8.39-OnDemand-Setup-win64.exe.sha256)（1 KB）
- **Release [v0.8.38-2.8.01](https://github.com/bluenight258/arknights-stronghold-ai/releases/tag/v0.8.38-2.8.01)**（2026-12-28）
  - [`StrongholdAI-V0.8.38-FullExperience-Portable-win64.zip`](https://github.com/bluenight258/arknights-stronghold-ai/releases/download/v0.8.38-2.8.01/StrongholdAI-V0.8.38-FullExperience-Portable-win64.zip)（949.64 MB）
  - [`StrongholdAI-V0.8.38-FullExperience-Portable-win64.zip.sha256`](https://github.com/bluenight258/arknights-stronghold-ai/releases/download/v0.8.38-2.8.01/StrongholdAI-V0.8.38-FullExperience-Portable-win64.zip.sha256)（1 KB）
  - [`StrongholdAI-V0.8.38-OnDemand-Setup-win64.exe.sha256`](https://github.com/bluenight258/arknights-stronghold-ai/releases/download/v0.8.38-2.8.01/StrongholdAI-V0.8.38-OnDemand-Setup-win64.exe.sha256)（1 KB）

## 仓库关键训练/模型文件线索

- `nana_placement/alphaark_bloodwolf/attn_model_ext.py`
- `nana_placement/alphaark_bloodwolf/build_p2_sh_env.py`
- `nana_placement/alphaark_bloodwolf/build_relocatable_sh_env.py`
- `nana_placement/alphaark_bloodwolf/eval_alphaark_bloodwolf.py`
- `nana_placement/alphaark_bloodwolf/eval_damaztic.py`
- `nana_placement/alphaark_bloodwolf/train_alphaark_bloodwolf.py`
- `nana_placement/alphaark_bloodwolf/train_damaztic.py`
- `nana_placement/alphaark_bloodwolf/train_lose_small_win_big.py`
- `nana_placement/alphaark_bloodwolf/train_speedkill.py`
- `nana_placement/alphaark_bloodwolf/train_superstack.py`
- `nana_placement/bench_diag_dev.py`
- `nana_placement/bench_harness.py`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
