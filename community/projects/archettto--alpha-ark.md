# AlphaArk（上游核心 RL 引擎与双网络训练）

> 仓库：[Archettto/alpha-ark](https://github.com/Archettto/alpha-ark) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [Archettto/alpha-ark](https://github.com/Archettto/alpha-ark) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Rust` |
| GitHub Stars / Forks | 80 / 11 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | CC BY-NC 4.0（严禁商用） |
| 适配赛季与口径 | 卫戍协议：盟约 / 单人规程 20 与四人联机（V3_1_1 实机敌人增益口径） |
| 最近推送时间 | `2026-12-30` |
| 最新 Release | [v0.4.0](https://github.com/Archettto/alpha-ark/releases/tag/v0.4.0)（2026-12-30） |

## 项目简介

卫戍协议：盟约（规程 20 与四人联机）标杆强化学习项目，内置 Rust 高速对局/战斗引擎 sh_env、6 层注意力经济网络（PPO）与统一单网生成式站位模型。

## 模型架构与训练方法

- **模型/系统架构**：6 层注意力经济网络（econ-v0.4.0，约 6.79 MB；旧版 v0.3.2 约 4.15 MB）+ 统一单网生成式站位模型（placement-v0.3.0.genrs，GenRS5，约 9.12 MB，直接读取真实敌方路径与召唤物）+ 叠层规划表（layer-table-solo/coop）+ 可选 trial / search 搜索。
- **训练/优化方案**：Rust 多线程高速仿真采样（PPO 真实战斗含隐藏核心分支）+ 站位生成器先模仿学习再真实战斗 RL 微调；v0.4.0 新增叠层计划与休整末干员切换决策。
- **接口与输入输出协议**：原生 Rust sh_env（CPU 推理或独立 GPU 推理服务，v0.4.0 需搭配更新后的引擎协议 engine/FRONTEND.md），经济权重为二进制 econ-v0.4.0 / v0.3.2，站位权重为 .genrs，配套 solo/coop 层数表与 SHA256SUMS。

## 关键亮点与实证记录

- 2026-12-30 发布重大版本 v0.4.0：经济网升级至 6 层并引入叠层计划与休整末干员切换，站位网合并为读取真实敌人路径与召唤物的单一模型 placement-v0.3.0.genrs（GenRS5），支持可选 trial 预演与 search 搜索；四人联机隐秘核心通关率从 59.5% 提升至 71.4%（开启 trial 达 74.5%，开启 search 达 83.0%）。
- 目前社区应用最广泛的 AlphaArk 架构上游，v0.3.2（69 张量 4,355,592 B）与 v0.4.0（6 层 7,116,816 B）均提供完整 SHA256SUMS 校验。
- 本模型库多个实机变体及主程序 0.8.41 统一 CPU 引擎均基于其 Rust 引擎与权重格式演进扩展。

## 权重、Release 与外部资源链接

- **Release [v0.4.0](https://github.com/Archettto/alpha-ark/releases/tag/v0.4.0)**（2026-12-30）
  - [`econ-v0.4.0`](https://github.com/Archettto/alpha-ark/releases/download/v0.4.0/econ-v0.4.0)（6.79 MB）
  - [`econ-v0.4.0.json`](https://github.com/Archettto/alpha-ark/releases/download/v0.4.0/econ-v0.4.0.json)（4 KB）
  - [`layer-table-coop-v0.4.0.json`](https://github.com/Archettto/alpha-ark/releases/download/v0.4.0/layer-table-coop-v0.4.0.json)（0.47 MB）
  - [`layer-table-solo-v0.4.0.json`](https://github.com/Archettto/alpha-ark/releases/download/v0.4.0/layer-table-solo-v0.4.0.json)（0.47 MB）
  - [`placement-v0.3.0.genrs`](https://github.com/Archettto/alpha-ark/releases/download/v0.4.0/placement-v0.3.0.genrs)（9.12 MB）
  - [`SHA256SUMS`](https://github.com/Archettto/alpha-ark/releases/download/v0.4.0/SHA256SUMS)（1 KB）
- **Release [v0.3.2](https://github.com/Archettto/alpha-ark/releases/tag/v0.3.2)**（2026-12-23）
  - [`econ-v0.3.2`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.2/econ-v0.3.2)（4.15 MB）
  - [`econ-v0.3.2.json`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.2/econ-v0.3.2.json)（2 KB）
  - [`econ-v0.3.2.pt`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.2/econ-v0.3.2.pt)（4.18 MB）
  - [`placement-v0.2.0.genrs`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.2/placement-v0.2.0.genrs)（9.12 MB）
  - [`placement-v0.2.0.pt`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.2/placement-v0.2.0.pt)（8.80 MB）
  - [`SHA256SUMS`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.2/SHA256SUMS)（1 KB）
- **Release [v0.3.1](https://github.com/Archettto/alpha-ark/releases/tag/v0.3.1)**（2026-12-19）
  - [`econ-v0.3.1`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.1/econ-v0.3.1)（4.15 MB）
  - [`econ-v0.3.1.json`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.1/econ-v0.3.1.json)（2 KB）
  - [`econ-v0.3.1.pt`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.1/econ-v0.3.1.pt)（4.18 MB）
  - [`placement-v0.2.0.genrs`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.1/placement-v0.2.0.genrs)（9.12 MB）
  - [`placement-v0.2.0.pt`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.1/placement-v0.2.0.pt)（8.80 MB）
  - [`SHA256SUMS`](https://github.com/Archettto/alpha-ark/releases/download/v0.3.1/SHA256SUMS)（1 KB）

## 仓库关键训练/模型文件线索

- `engine/Cargo.toml`
- `engine/src/econ/policy.rs`
- `engine/src/sim/content/kits/batch_a/supports.rs`
- `engine/tests/support`
- `engine/tests/support/mod.rs`
- `engine/tests/training_rules.rs`
- `engine/tools/bench_teach.sh`
- `training`
- `training/demo`
- `training/demo/upeval.mjs`
- `training/demo/upeval.sh`
- `training/demo/upeval_ai.mjs`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
