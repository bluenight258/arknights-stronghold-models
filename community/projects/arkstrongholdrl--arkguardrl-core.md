# ArkGuardRL-Core（Rust/PyO3 Gymnasium 强化学习环境内核）

> 仓库：[ArkStrongholdRL/ArkGuardRL-Core](https://github.com/ArkStrongholdRL/ArkGuardRL-Core) · 分类：高速 RL 仿真环境与测评基础设施 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [ArkStrongholdRL/ArkGuardRL-Core](https://github.com/ArkStrongholdRL/ArkGuardRL-Core) |
| 分类 | 高速 RL 仿真环境与测评基础设施 |
| 主要语言 | `Rust` |
| GitHub Stars / Forks | 2 / 0 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | 代码 GPL-3.0（不含游戏数据；默认布阵若用 AlphaArk 摆位权重需遵循其非商用许可） |
| 适配赛季与口径 | 卫戍协议：盟约 / 单人规程 20（act3autochess@V3_1_2，mode_single_20） |
| 最近推送时间 | `2026-12-30` |
| 最新 Release | [v0.5.2](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/tag/v0.5.2)（2026-12-30） |

## 项目简介

面向卫戍协议单人规程 20（V3_1_2）的高性能 Gymnasium 强化学习环境，由 Rust 执行完整对局与特征核、PyO3 暴露 Python 决策接口。

## 模型架构与训练方法

- **模型/系统架构**：Rust 核心引擎（crates/act3）+ PyO3 原生 Python 扩展（arkguardrl_core），支持任意决策点 save/load 状态分叉与自定义开局。
- **训练/优化方案**：作为 RL 训练与策略研究底座，提供标准 reset/step 接口、候选动作下标与内置/外部站位切换（可选加载 placement-v0.2.0.genrs）。
- **接口与输入输出协议**：Python Act3Env(data) API，Release 直接发布 Linux / macOS / Windows 预编译 .whl 安装包。

## 关键亮点与实证记录

- 截至 2026-12-30 已迭代至 v0.5.2：默认摆位器从 V2 升级至 V3、修复实机召唤物与装备状态同步并新增 LiveEngine.benchmark 基准接口，延续同步 Stronghold Protocol r130 / V3_1_2 与单人 15–19 级倍率表，跨平台预编译 wheel 开箱即用。
- 其 README 提及的配套策略研究仓库 HarcoChen/ArkGuardRL 目前尚未公开。

## 权重、Release 与外部资源链接

- **Release [v0.5.2](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/tag/v0.5.2)**（2026-12-30）
  - [`arkguardrl_core-0.5.2-cp310-abi3-linux_x86_64.whl`](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/download/v0.5.2/arkguardrl_core-0.5.2-cp310-abi3-linux_x86_64.whl)（6.41 MB）
  - [`arkguardrl_core-0.5.2-cp310-abi3-win_amd64.whl`](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/download/v0.5.2/arkguardrl_core-0.5.2-cp310-abi3-win_amd64.whl)（6.36 MB）
- **Release [v0.5.1](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/tag/v0.5.1)**（2026-12-29）
  - [`arkguardrl_core-0.5.1-cp310-abi3-linux_x86_64.whl`](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/download/v0.5.1/arkguardrl_core-0.5.1-cp310-abi3-linux_x86_64.whl)（6.25 MB）
  - [`arkguardrl_core-0.5.1-cp310-abi3-macosx_11_0_universal2.whl`](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/download/v0.5.1/arkguardrl_core-0.5.1-cp310-abi3-macosx_11_0_universal2.whl)（5.71 MB）
  - [`arkguardrl_core-0.5.1-cp310-abi3-win_amd64.whl`](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/download/v0.5.1/arkguardrl_core-0.5.1-cp310-abi3-win_amd64.whl)（6.24 MB）
- **Release [v0.5.0](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/tag/v0.5.0)**（2026-12-29）
  - [`arkguardrl_core-0.5.0-cp310-abi3-linux_x86_64.whl`](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/download/v0.5.0/arkguardrl_core-0.5.0-cp310-abi3-linux_x86_64.whl)（6.23 MB）
  - [`arkguardrl_core-0.5.0-cp310-abi3-macosx_11_0_universal2.whl`](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/download/v0.5.0/arkguardrl_core-0.5.0-cp310-abi3-macosx_11_0_universal2.whl)（5.64 MB）
  - [`arkguardrl_core-0.5.0-cp310-abi3-win_amd64.whl`](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/download/v0.5.0/arkguardrl_core-0.5.0-cp310-abi3-win_amd64.whl)（6.21 MB）

## 仓库关键训练/模型文件线索

- `Cargo.toml`
- `crates/act3-python/Cargo.toml`
- `crates/act3/Cargo.toml`
- `crates/act3/src/band/battle_support.rs`
- `crates/act3/src/band/support.rs`
- `crates/act3/src/econ/policy.rs`
- `crates/act3/src/gen/native/formation/policy.rs`
- `crates/act3/src/live/bench.rs`
- `crates/act3/src/sim/content/kits/batch_a/supports.rs`
- `docs/stronghold-bench.md`
- `tests/bench_suite.py`
- `tools/stronghold_bench.py`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
