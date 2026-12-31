# Arknights-Stronghold-Rust（独立高性能 Rust 1–4 席模拟器核心）

> 仓库：[134820134820/Arknights-Stronghold-Rust](https://github.com/134820134820/Arknights-Stronghold-Rust) · 分类：高速 RL 仿真环境与测评基础设施 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [134820134820/Arknights-Stronghold-Rust](https://github.com/134820134820/Arknights-Stronghold-Rust) |
| 分类 | 高速 RL 仿真环境与测评基础设施 |
| 主要语言 | `Rust` |
| GitHub Stars / Forks | 6 / 2 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | 代码 GPL-3.0-or-later（外部赛季数据包版权归原权利人，仅限学习与个人非商业使用） |
| 适配赛季与口径 | 卫戍协议：盟约 / 规程（act3autochess@V3_1_1 / 2.8.01，单人规程 + 四人同盟） |
| 最近推送时间 | `2026-12-30` |
| 最新 Release | [v0.3.4](https://github.com/134820134820/Arknights-Stronghold-Rust/releases/tag/v0.3.4)（2026-12-30） |

## 项目简介

专为批量对局推演、站位搜索与 RL 训练打造的纯 Rust 战斗与完整 1–4 席状态机核心，支持确定性 30/20 FPS 仿真与内存快照分叉。

## 模型架构与训练方法

- **模型/系统架构**：纯 Rust 多 Crate 工作区（crates/battle 等），暴露 JSON Lines 整局接口与外部决策暂停/恢复协议。
- **训练/优化方案**：无内置训练器，定位为可自由对接任意规则策略、树搜索或深度强化学习框架的高速底层仿真核心。
- **接口与输入输出协议**：Rust 库接口 + 外部 JSON Lines 协议，Releases 持续维护赛季数据包（如 2026-12-30 发布的 v0.3.4 及 act3autochess-v3_1_1-data-r8.tar.gz）。

## 关键亮点与实证记录

- 针对实机机制做了大量独立核对与边界修正，v0.3.4 累计补齐 900+ 项面向国服 2.8.01 的战斗、联机与经济规则修正，支持 1–4 席完整对局合法动作校验与零拷贝思路快照分叉。

## 权重、Release 与外部资源链接

- **Release [v0.3.4](https://github.com/134820134820/Arknights-Stronghold-Rust/releases/tag/v0.3.4)**（2026-12-30）
  - [`act3autochess-v3_1_1-data-r8.tar.gz`](https://github.com/134820134820/Arknights-Stronghold-Rust/releases/download/v0.3.4/act3autochess-v3_1_1-data-r8.tar.gz)（1.59 MB）
- **Release [v0.3.3](https://github.com/134820134820/Arknights-Stronghold-Rust/releases/tag/v0.3.3)**（2026-12-26）
  - [`act3autochess-v3_1_1-data-r6.tar.gz`](https://github.com/134820134820/Arknights-Stronghold-Rust/releases/download/v0.3.3/act3autochess-v3_1_1-data-r6.tar.gz)（1.64 MB）
- **Release [v0.3.2](https://github.com/134820134820/Arknights-Stronghold-Rust/releases/tag/v0.3.2)**（2026-12-24）
  - [`act3autochess-v3_1_1-data-r5.tar.gz`](https://github.com/134820134820/Arknights-Stronghold-Rust/releases/download/v0.3.2/act3autochess-v3_1_1-data-r5.tar.gz)（1.64 MB）

## 仓库关键训练/模型文件线索

- `Cargo.toml`
- `crates/battle/Cargo.toml`
- `crates/battle/tests/cases/bench_entry.rs`
- `crates/battle/tests/cases/module_support.rs`
- `crates/battle/tests/cases/roster_talent_bench.rs`
- `crates/battle/tests/cases/v3_weightless.rs`
- `crates/battle/tests/support`
- `crates/battle/tests/support/attack_field.rs`
- `crates/battle/tests/support/cast_field.rs`
- `crates/battle/tests/support/combat_events.rs`
- `crates/battle/tests/support/damage_field.rs`
- `crates/battle/tests/support/equipment_field.rs`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
