# garrison-rl（卫戍协议：规程单人运营策略 PPO 实验）

> 仓库：[CarlosDJY/garrison-rl](https://github.com/CarlosDJY/garrison-rl) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [CarlosDJY/garrison-rl](https://github.com/CarlosDJY/garrison-rl) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 6 / 1 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | GPL-3.0（仅含训练与环境桥接代码，不含游戏数据） |
| 适配赛季与口径 | 卫戍协议：规程（单人模式规程 1–20） |
| 最近推送时间 | `2026-11-22` |
| 最新 Release | [v0.1](https://github.com/CarlosDJY/garrison-rl/releases/tag/v0.1)（2026-11-20） |

## 项目简介

基于 Stronghold-Protocol 离线模拟器训练规程 1–20 单人模式调度中心运营决策（买、卖、刷、升、晋升与装备购买）的 PyTorch RL 实验。

## 模型架构与训练方法

- **模型/系统架构**：PyTorch 策略/价值网络（单个 .pt 约 9.37 MB），与模拟器内置站位 AI 分工协作。
- **训练/优化方案**：行为克隆冷启动（sp_bc）-> 多难度混合（规程 4/8/11/14/16/20，96 并行环境）PPO 迭代（sp2 -> sp3，指定主盟约与被动策略）。
- **接口与输入输出协议**：通过 sp-gym/spgym.mjs 连接 Node.js 模拟器与 Python gym_client.py，Release v0.1 发布 4 份 .pt 权重。

## 关键亮点与实证记录

- 基线模型 sp3 在规程 20 固定二重奏 + 按首领选盟约下达到 44% 通关率（对比模拟器自带 AI 约 10%）。
- 清晰记录了奖励函数配比、首领×盟约胜率表及叠层/特定首领瓶颈分析。

## 权重、Release 与外部资源链接

- **Release [v0.1](https://github.com/CarlosDJY/garrison-rl/releases/tag/v0.1)**（2026-11-20）
  - [`sp2.pt`](https://github.com/CarlosDJY/garrison-rl/releases/download/v0.1/sp2.pt)（9.37 MB）
  - [`sp3.pt`](https://github.com/CarlosDJY/garrison-rl/releases/download/v0.1/sp3.pt)（9.37 MB）
  - [`sp3_critic.pt`](https://github.com/CarlosDJY/garrison-rl/releases/download/v0.1/sp3_critic.pt)（9.37 MB）
  - [`sp_bc.pt`](https://github.com/CarlosDJY/garrison-rl/releases/download/v0.1/sp_bc.pt)（9.37 MB）

## 仓库关键训练/模型文件线索

- `python/garrison_rl/expert_eval.py`
- `python/garrison_rl/fight_model.py`
- `python/garrison_rl/gym_client.py`
- `python/garrison_rl/mask_eval.py`
- `python/garrison_rl/model.py`
- `python/garrison_rl/runs/run_sp4_eval.sh`
- `python/garrison_rl/sp_band_eval.py`
- `python/garrison_rl/stack_eval.py`
- `python/garrison_rl/train_fight.py`
- `python/garrison_rl/train_mix.py`
- `python/garrison_rl/train_ppo.py`
- `sp-gym`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
