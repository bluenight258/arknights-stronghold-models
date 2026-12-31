# alpha-ark-siracusa（叙拉古多乘区极速击杀专项 RL 训练）

> 仓库：[yzmyt123456/alpha-ark-siracusa](https://github.com/yzmyt123456/alpha-ark-siracusa) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [yzmyt123456/alpha-ark-siracusa](https://github.com/yzmyt123456/alpha-ark-siracusa) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Rust` |
| GitHub Stars / Forks | 0 / 0 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | 代码 GPL-3.0-or-later；派生权重沿用上游 CC BY-NC 4.0（严禁商用，详见 NOTICE.md） |
| 适配赛季与口径 | 卫戍协议：盟约 / 单人规程与四人联机终极模拟满员血池（V3_1_1，铃兰/贾维双策略） |
| 最近推送时间 | `2026-12-31` |
| 最新 Release | 暂无公开 Release |

## 项目简介

基于 AlphaArk 二次开发的叙拉古多乘区极速击杀专项强化学习仓库，面向四人联机终极模拟满员血池（poolHpN[3]，32M–56M HP）与单人规程，支持铃兰与贾维混训并公开多版本检查点。

## 模型架构与训练方法

- **模型/系统架构**：沿用 AlphaArk 69 张量 4,355,592 字节注意力经济网络结构（sira_abyss/checkpoints/*/net_latest + net_latest.json），并在 Rust sh_env 中移植贝洛内 S1、斥罪 S1、锏 S1 等定制技能与后置对位逻辑。
- **训练/优化方案**：采用高玩策略老师（Grandmaster Teacher v2.1/v2.2）行为克隆冷启动 + 可衰减涌现引导的 PPO 强化学习，支持 SH_STRICT_BANS=0（跨 Ban 强开核心盟约）与 ECON_AUTO_FACE=1（常规回合铃兰/塞雷娅自动面向高价值叠层目标）。
- **接口与输入输出协议**：仓库 sira_abyss/checkpoints/ 直接托管 13+ 里程碑版本 .pt 与 4,355,592 B 推理文件 net_latest（含 rtx5080_v2_s3 综合最强版与 rtx5080_v3_4p_autof 四人纯速杀最新版），配套 bench.json / bench.md 评测基线。

## 关键亮点与实证记录

- 完整记录 13+ 版本训练里程碑（sira_abyss/MILESTONES.md）与统一评测脚本，在 Rust 引擎实装贝洛内/斥罪/锏一技能、跨 Ban 强开（SH_STRICT_BANS=0）及自动对位（ECON_AUTO_FACE=1）。
- 作者标注当前综合最强版本 rtx5080_v2_s3（v0.85）在 1x 单人基准达 FA 80.5%–82.5% / HC 37.5%–50.0%，四人终极模拟达 FA 1.7% / HC 1.7%（114.1 秒）；2026-12-31 最新迭代 rtx5080_v3_4p_autof（v0.92）专注四人终极模拟纯速杀。

## 权重、Release 与外部资源链接

- [仓库内置分版本检查点与评测目录 sira_abyss/checkpoints/](https://github.com/yzmyt123456/alpha-ark-siracusa/tree/main/sira_abyss/checkpoints)

## 仓库关键训练/模型文件线索

- `engine/Cargo.toml`
- `engine/src/econ/policy.rs`
- `engine/src/sim/content/kits/batch_a/supports.rs`
- `engine/tests/support`
- `engine/tests/support/mod.rs`
- `engine/tests/training_rules.rs`
- `engine/tools/bench_teach.sh`
- `sira_abyss/cfg/bench_sira.py`
- `sira_abyss/cfg/train_stage.sh`
- `sira_abyss/checkpoints/abyss2p_sira/bench.json`
- `sira_abyss/checkpoints/abyss2p_sira/bench.md`
- `sira_abyss/checkpoints/abyss2p_sira/net_latest.pt`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
