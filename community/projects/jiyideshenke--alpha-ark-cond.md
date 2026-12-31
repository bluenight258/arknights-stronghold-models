# AlphaArk 通用条件模型（3000 条件单网络）

> 仓库：[jiyideshenke/alpha-ark-cond](https://github.com/jiyideshenke/alpha-ark-cond) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [jiyideshenke/alpha-ark-cond](https://github.com/jiyideshenke/alpha-ark-cond) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Rust` |
| GitHub Stars / Forks | 2 / 0 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | CC BY-NC 4.0（严禁商用） |
| 适配赛季与口径 | 卫戍协议：盟约 / 规程（V3_1_1，支持多 loadout 配置） |
| 最近推送时间 | `2026-12-23` |
| 最新 Release | [econ-v0.3.1-cond](https://github.com/jiyideshenke/alpha-ark-cond/releases/tag/econ-v0.3.1-cond)（2026-12-23） |

## 项目简介

基于 AlphaArk v0.3.1 扩展的通用条件策略网络，单网络适配 60 个开局策略 × 5 套技能/模组 loadout × 10 个核心盟约组。

## 模型架构与训练方法

- **模型/系统架构**：条件化注意力经济网络（6.18 MB 推理文件 cur / 6.21 MB PyTorch net_*.pt）+ 上游 placement-v0.2.0.genrs。
- **训练/优化方案**：在官方 econ-v0.3.1 / v0.3.0 上引入策略、loadout 与核心盟约条件 token 继续 PPO 训练（附 MODEL.md 与验收脚本）。
- **接口与输入输出协议**：自包含 Rust v0.3.1 运行时、条件 token 规范（MODEL.md）、PC/手机客户端脚本及带 SHA256SUMS 的 Release 权重。

## 关键亮点与实证记录

- 突破上游原版固定策略与写死技能的限制，覆盖 3000 种策略/技能/盟约条件组合。
- Releases 完整提供 econ-v0.3.1-cond（net_254.pt + cur）与历史 econ-v0.3.0-cond / kl05-final 权重及训练状态 state.pt。

## 权重、Release 与外部资源链接

- **Release [econ-v0.3.1-cond](https://github.com/jiyideshenke/alpha-ark-cond/releases/tag/econ-v0.3.1-cond)**（2026-12-23）
  - [`cur`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.1-cond/cur)（6.18 MB）
  - [`cur.json`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.1-cond/cur.json)（2 KB）
  - [`MODEL_CARD.md`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.1-cond/MODEL_CARD.md)（3 KB）
  - [`net_254.pt`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.1-cond/net_254.pt)（6.21 MB）
  - [`placement-v0.2.0.genrs`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.1-cond/placement-v0.2.0.genrs)（9.12 MB）
  - [`SHA256SUMS.txt`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.1-cond/SHA256SUMS.txt)（1 KB）
- **Release [econ-v0.3.0-cond](https://github.com/jiyideshenke/alpha-ark-cond/releases/tag/econ-v0.3.0-cond)**（2026-12-23）
  - [`cur`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.0-cond/cur)（6.18 MB）
  - [`cur.json`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.0-cond/cur.json)（2 KB）
  - [`net_007.pt`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.0-cond/net_007.pt)（6.21 MB）
  - [`placement-v0.1.0.genrs`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.0-cond/placement-v0.1.0.genrs)（8.65 MB）
  - [`SHA256SUMS.txt`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.0-cond/SHA256SUMS.txt)（1 KB）
  - [`state.pt`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/econ-v0.3.0-cond/state.pt)（18.61 MB）
- **Release [kl05-final](https://github.com/jiyideshenke/alpha-ark-cond/releases/tag/kl05-final)**（2026-12-19）
  - [`cur`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/kl05-final/cur)（6.18 MB）
  - [`cur.json`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/kl05-final/cur.json)（2 KB）
  - [`net_007.pt`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/kl05-final/net_007.pt)（6.21 MB）
  - [`placement-v0.1.0.genrs`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/kl05-final/placement-v0.1.0.genrs)（8.65 MB）
  - [`state.pt`](https://github.com/jiyideshenke/alpha-ark-cond/releases/download/kl05-final/state.pt)（18.61 MB）

## 仓库关键训练/模型文件线索

- `MODEL.md`
- `client/scripts/import-model.mjs`
- `client/src/host/model-registry.mjs`
- `engine/Cargo.toml`
- `engine/src/econ/policy.rs`
- `engine/src/sim/content/kits/batch_a/supports.rs`
- `engine/tests/training_rules.rs`
- `engine/tools/bench_teach.sh`
- `models`
- `models/econ-v0.3.0-cond`
- `models/econ-v0.3.0-cond/SHA256SUMS`
- `models/econ-v0.3.0-cond/cur`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
