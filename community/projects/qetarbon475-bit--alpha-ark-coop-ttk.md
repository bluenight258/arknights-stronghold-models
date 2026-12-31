# alpha-ark-coop-ttk（四人联机隐秘 Boss 速杀 PPO 实验）

> 仓库：[QETarbon475-bit/alpha-ark-coop-ttk](https://github.com/QETarbon475-bit/alpha-ark-coop-ttk) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [QETarbon475-bit/alpha-ark-coop-ttk](https://github.com/QETarbon475-bit/alpha-ark-coop-ttk) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Rust` |
| GitHub Stars / Forks | 0 / 0 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | 代码 GPL-3.0；仓库不含权重（需沿用上游 CC BY-NC 4.0 v0.3.1 权重） |
| 适配赛季与口径 | 卫戍协议：盟约 / 四人联合模拟·终极模拟 |
| 最近推送时间 | `2026-12-30` |
| 最新 Release | 暂无公开 Release |

## 项目简介

基于 AlphaArk v0.3.1 的四人联合模拟（终极模拟）定向实验分支，尝试以隐秘 Boss 击杀时间（TTK）和伤害占比为奖励微调 PPO。

## 模型架构与训练方法

- **模型/系统架构**：沿用 AlphaArk v0.3.1 经济网络与站位推理，新增 training/coop_ttk/ 四人联机评估与 PPO 训练脚本。
- **训练/优化方案**：在网页复刻版四人局（1 席模型 + 3 席服务器自带 AI）中进行 200 局 TTK/伤害占比奖励 PPO 微调，并支持攻略探索先验 guide.json。
- **接口与输入输出协议**：通过 training/coop_ttk/coop_ttk.mjs 与 gen_servers.sh 对接网页复刻版。

## 关键亮点与实证记录

- 极具参考价值的负结果公开实验：作者在 RESULT.md 中坦诚汇报 200 局微调后击杀时间未超越 v0.3.1 原版权重，避免后来者重复踩坑。
- 2026-12-29 至 2026-12-30 持续补充面向 ArkHarness 的复奏攻略提示词，并新增多人联机 band_truelove 插件适配。

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- `engine/Cargo.toml`
- `engine/src/econ/policy.rs`
- `engine/src/sim/content/kits/batch_a/supports.rs`
- `engine/tests/training_rules.rs`
- `engine/tools/bench_teach.sh`
- `training`
- `training/coop_ttk`
- `training/coop_ttk/ArkHarness复奏口令.md`
- `training/coop_ttk/RESULT.md`
- `training/coop_ttk/arkharness_plugin`
- `training/coop_ttk/arkharness_plugin/fuzou.json`
- `training/coop_ttk/arkharness_plugin/fuzou.py`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
