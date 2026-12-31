# GarrisonFarm（极速模拟刷角标与规程 RL 实机实验）

> 仓库：[UnknownGlyph/GarrisonFarm](https://github.com/UnknownGlyph/GarrisonFarm) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [UnknownGlyph/GarrisonFarm](https://github.com/UnknownGlyph/GarrisonFarm) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 11 / 1 |
| 代码许可证 | `NONE` |
| 模型/权重许可说明 | 未声明开源许可证（无 LICENSE 文件，引用或复用代码/权重前请务必确认授权） |
| 适配赛季与口径 | 卫戍协议：规程（含极速模拟与规程 5/20 实验） |
| 最近推送时间 | `2026-11-17` |
| 最新 Release | [v1.3](https://github.com/UnknownGlyph/GarrisonFarm/releases/tag/v1.3)（2026-11-16） |

> [!WARNING]
> 该仓库目前未包含开源许可证文件（`NONE`）。根据默认著作权法，未经作者明确授权请勿直接打包分发其源码或模型文件，本库仅作索引与技术档案记录。

## 项目简介

早期知名卫戍协议工具与规程强化学习实验仓库，包含 garrison_sim 模拟器桥接、BC/PPO 训练脚本、ppo_019 权重与实机接入脚本 rl_live.py。

## 模型架构与训练方法

- **模型/系统架构**：轻量 PyTorch 策略网络（gfpolicy.py / ppo_019.pt），负责休整期买/卖/刷/升决策并配合站位桥。
- **训练/优化方案**：基于 Stronghold-Protocol 的行为克隆与 PPO 强化学习实验（garrison_sim/rl/ppo.py），附详细中文设计说明与实测复盘。
- **接口与输入输出协议**：仓库内置 models/ppo_019(.pt/.json) 及说明，实机端配合 MAA 与 PaddleOCR（社区另有 CUDA / DirectML OCR 加速衍生版）。

## 关键亮点与实证记录

- AlphaArk 等上游仓库也曾参考其 garrison_sim 环境设计；文档坦诚记录了实机 Boss 通过率低与 OCR 误差等问题。
- 衍生 OCR 加速构建参考：Eugerine/GarrisonFarm-GPU（CUDA）、testpaper007/GarrisonFarm-GPU（DirectML）、TUYIlucky/GarrisonFarm-GPU-Any（DirectML + MuMu 原生截图）。

## 权重、Release 与外部资源链接

- **Release [v1.3](https://github.com/UnknownGlyph/GarrisonFarm/releases/tag/v1.3)**（2026-11-16）
  - [`GarrisonFarm1.3.zip`](https://github.com/UnknownGlyph/GarrisonFarm/releases/download/v1.3/GarrisonFarm1.3.zip)（133.34 MB）
- **Release [v1.2](https://github.com/UnknownGlyph/GarrisonFarm/releases/tag/v1.2)**（2026-11-16）
  - [`GarrisonFarm1.2.zip`](https://github.com/UnknownGlyph/GarrisonFarm/releases/download/v1.2/GarrisonFarm1.2.zip)（92.87 MB）

## 仓库关键训练/模型文件线索

- `garrison_sim/offline_eval.mjs`
- `garrison_sim/results/json-mode_single_5-9000000-300.bc_eval.json`
- `garrison_sim/results/json-mode_single_9-9000000-300.bc_eval.json`
- `garrison_sim/results/l20eval_arms.json`
- `garrison_sim/results/ppo-l20-training.txt`
- `garrison_sim/results/ppo-training.txt`
- `garrison_sim/results/ppo_arms.json`
- `garrison_sim/rl/gfpolicy.py`
- `garrison_sim/rl/ppo.py`
- `garrison_sim/train.mjs`
- `models`
- `models/README.md`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
