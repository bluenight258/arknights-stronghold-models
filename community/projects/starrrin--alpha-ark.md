# starrrin/alpha-ark（AlphaArk 多人协同奖励与扩展策略分支）

> 仓库：[starrrin/alpha-ark](https://github.com/starrrin/alpha-ark) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [starrrin/alpha-ark](https://github.com/starrrin/alpha-ark) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Rust` |
| GitHub Stars / Forks | 0 / 0 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | 代码 GPL-3.0；目前暂无独立发布的权重 Release |
| 适配赛季与口径 | 卫戍协议：盟约（单人/多人协同策略实验） |
| 最近推送时间 | `2026-12-19` |
| 最新 Release | 暂无公开 Release |

- **上游派生关系**：派生自 `Archettto/alpha-ark`（实测领先上游 **5** 个原创提交）。

## 项目简介

相对上游 Archettto/alpha-ark 拥有 5 条实质性原创提交的活跃修改分支，扩展了多策略支持与联机 R14 伤害占比/战前叠层奖励设计。

## 模型架构与训练方法

- **模型/系统架构**：基于 AlphaArk Rust 引擎与 PyTorch PPO 训练管线，扩展 band_damaztic、band_transfer、band_mess 与自定义 COOP_BANDS。
- **训练/优化方案**：在多人协同训练脚手架（coop_watch.py / real_reward.py）中加入 R14 伤害占比与 Boss 战前叠层塑形奖励。
- **接口与输入输出协议**：与上游 AlphaArk Rust/Python 管线兼容。

## 关键亮点与实证记录

- 已核验相对上游领先 5 个原创提交（覆盖 Rust 引擎新策略移植与协同奖励塑形），适合做联机多策略训练参考。

### 已核验的原创提交摘要

- `2bfb9c4`（2026-12-17）：Port band_damaztic, band_transfer, band_mess and custom COOP_BANDS
- `84c6c73`（2026-12-17）：Fix Rust borrow in cands.rs and CmdTarget import in command.rs tests
- `ded5a7a`（2026-12-18）：Resolve dynamic band names in coop_watch.py
- `9654795`（2026-12-18）：Support R14 damage share and pre-boss layer reward in coop real_reward.py
- `9957016`（2026-12-19）：Support co-op SH_BAN_W diversity curriculum and boss Top-3 operator broadcast reward

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- `engine/Cargo.toml`
- `engine/src/econ/policy.rs`
- `engine/src/sim/content/kits/batch_a/supports.rs`
- `engine/tools/bench_teach.sh`
- `training`
- `training/demo`
- `training/demo/upeval.mjs`
- `training/demo/upeval.sh`
- `training/demo/upeval_ai.mjs`
- `training/demo/upeval_rustref.sh`
- `training/demo/upeval_stats.py`
- `training/econ`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
