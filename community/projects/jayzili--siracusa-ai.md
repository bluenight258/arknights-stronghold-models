# Siracusa AI（铃兰叙拉古 V23 与维多利亚 V1 双路线 RL 模型）

> 仓库：[JayziLi/siracusa-ai](https://github.com/JayziLi/siracusa-ai) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [JayziLi/siracusa-ai](https://github.com/JayziLi/siracusa-ai) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Rust` |
| GitHub Stars / Forks | 4 / 0 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | 代码 GPL-3.0-or-later；模型权重与对局记录 CC BY-NC 4.0（严禁商用；游戏素材版权归原权利人） |
| 适配赛季与口径 | 卫戍协议：盟约 / 单人规程 20（叙拉古铃兰开局 + 维多利亚变形者集群/单自选莫菲丝） |
| 最近推送时间 | `2026-12-27` |
| 最新 Release | 暂无公开 Release |

## 项目简介

基于 AlphaArk 起步并深度演进的单人规程 20 强化学习项目，仓库直接公开叙拉古 V23（模拟 94.2%）与维多利亚 V1（模拟 96.1%）两套模型权重、定制 Rust 引擎、CUDA 加速 PPO 训练管线与实机接入程序。

## 模型架构与训练方法

- **模型/系统架构**：三层 Transformer 注意力经济决策网络（siracusa-v23.bin/.pt、victoria-v1.bin/.pt，CPU 毫秒级推理）+ 独立摆位生成器（gen3.genrs、told1.genrs、vic1.genrs、lead2.pt）。
- **训练/优化方案**：从 AlphaArk 公开模型冷启动，在定制 Rust 引擎 ops15_env 与 CUDA 加速更新器（training/scripts/ops15/rust_gain/update_v2/update.cu）中大规模 PPO 自博弈（单轮训练规模达 61 万局）；维多利亚路线普通回合额外支持 4 路站位战斗预演。
- **接口与输入输出协议**：仓库 model/ 目录直接托管 .bin / .json / .pt / .genrs 权重；模拟端通过 play.py + ops15_env 运行；实机端 live/ 通过只读模拟器进程内存感知局面（不注入，附账号风险提示）并支持 Windows MuMu 1920×1080。

## 关键亮点与实证记录

- 叙拉古 V23 在模拟引擎 24,576 个未见开局中胜率达 94.2%（简介基准 8,192 局 93.3%）；实机小样本试跑 5/5 通关，最高 707 层 20 秒击破核心「胄」。
- 维多利亚 V1（变形者集群 + 单自选莫菲丝，约四成 R15 局将莫菲丝转奥术）在 4,096 个未见开局中拿下隐秘核心胜率达 96.1%（无 4 路站位预演为 94.5%，击破核心约 40 秒），目前仅限模拟器运行。
- 完整公开训练脚本（含 update.cu）、Rust 模拟引擎、权重文件与实测对局证据目录（evidence/）。

## 权重、Release 与外部资源链接

- [仓库内置模型权重目录 model/（siracusa-v23 / victoria-v1 / placement）](https://github.com/JayziLi/siracusa-ai/tree/main/model)

## 仓库关键训练/模型文件线索

- `engine/Cargo.toml`
- `engine/src/bin/battle_bench.rs`
- `engine/src/econ/policy.rs`
- `engine/src/sim/content/kits/batch_a/supports.rs`
- `engine/vendor/serde_json/Cargo.toml`
- `live/garrison_live/policy_bridge.py`
- `live/model.json`
- `live/scripts/ops15/live/model_worker.py`
- `model`
- `model/placement`
- `model/placement/gen3.genrs`
- `model/placement/gen3.pt`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
