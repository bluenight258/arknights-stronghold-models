# Stronghold-RL（网页复刻版 AI 席位 PPO 训练与纯 JS 推理）

> 仓库：[Stardust-minus/Stronghold-RL](https://github.com/Stardust-minus/Stronghold-RL) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [Stardust-minus/Stronghold-RL](https://github.com/Stardust-minus/Stronghold-RL) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `JavaScript` |
| GitHub Stars / Forks | 20 / 3 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | GPL-3.0（详见仓库 LICENSE 与 RELEASE.md） |
| 适配赛季与口径 | 卫戍协议：盟约（Stronghold-Protocol 同人复刻版） |
| 最近推送时间 | `2026-11-28` |
| 最新 Release | [v1.0.0](https://github.com/Stardust-minus/Stronghold-RL/releases/tag/v1.0.0)（2026-11-14） |

## 项目简介

面向同人网页复刻版 AI 席位的端到端强化学习框架，包含环境、PPO 训练器、研究失败记录及零 GPU 纯 JavaScript 部署推理。

## 模型架构与训练方法

- **模型/系统架构**：双路线策略网络：MLP（1.55M 参数，部署 1.51M）或 Entity Transformer v5（2.72M 参数，部署 1.18M）+ 两个独立神经网络站位选择器。
- **训练/优化方案**：多阶段 PPO 迭代（附 docs/curves/*.csv 训练曲线与多路线对照评测 records/evals/），部署端无搜索、无彩排、仅依赖人类可见信息。
- **接口与输入输出协议**：导出为纯 JS 单核 CPU 推理模型包（tar.gz + RELEASE-MANIFEST JSON），直接嵌入网页复刻版 AI 席位。

## 关键亮点与实证记录

- 罕见地完整公开了调参笔记、失败路线对照与纯 JS 无 GPU 部署推理管线。
- Release v1.0.0 提供 stronghold-rl-FIN-MLP-s2-70M.tar.gz（16.26 MB）及清单文件。

## 权重、Release 与外部资源链接

- **Release [v1.0.0](https://github.com/Stardust-minus/Stronghold-RL/releases/tag/v1.0.0)**（2026-11-14）
  - [`RELEASE-MANIFEST-FIN-MLP-s2-70M.json`](https://github.com/Stardust-minus/Stronghold-RL/releases/download/v1.0.0/RELEASE-MANIFEST-FIN-MLP-s2-70M.json)（5 KB）
  - [`stronghold-rl-FIN-MLP-s2-70M.tar.gz`](https://github.com/Stardust-minus/Stronghold-RL/releases/download/v1.0.0/stronghold-rl-FIN-MLP-s2-70M.tar.gz)（16.26 MB）

## 仓库关键训练/模型文件线索

- `docs/curves/ppo1.csv`
- `docs/curves/ppo2.csv`
- `docs/curves/ppo3h.csv`
- `patches/0003-placement-picker-oracle-hooks.patch`
- `records/evals`
- `records/evals/action-log.json`
- `records/evals/flags-off-identity.json`
- `records/evals/lane-KL.json`
- `records/evals/lane-LEGACY.json`
- `records/evals/lane-LIN.json`
- `records/evals/lane-LINC.json`
- `records/evals/lane-S.json`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
