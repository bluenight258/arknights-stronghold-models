# AlphaStronghold（非对称实体 Transformer + 双脑协同进化）

> 仓库：[bmryggdrasil/AlphaStronghold](https://github.com/bmryggdrasil/AlphaStronghold) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [bmryggdrasil/AlphaStronghold](https://github.com/bmryggdrasil/AlphaStronghold) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 0 / 0 |
| 代码许可证 | `MIT` |
| 模型/权重许可说明 | 仓库声明 MIT（游戏数据版权归原权利人，使用前请核对上游条款） |
| 适配赛季与口径 | 卫戍协议：规程（act3autochess@V3_1，专精复奏 + 单六星 DIY 丰川祥子） |
| 最近推送时间 | `2026-12-14` |
| 最新 Release | [v1.0.0](https://github.com/bmryggdrasil/AlphaStronghold/releases/tag/v1.0.0)（2026-12-14） |

## 项目简介

独立设计的双脑解耦协同进化强化学习框架，采用非对称实体 Transformer 与 PPO + Same-Snapshot GRPO，严格零特权零彩排推理。

## 模型架构与训练方法

- **模型/系统架构**：宏观策略大脑（6 层 21.1M 参数非对称实体 Transformer，fp16 约 35.89 MB / fp32 约 71.74 MB）+ Boss 摆位小模型（约 33.85 MB）。
- **训练/优化方案**：规则教师行为克隆冷启动 -> PPO 迭代 -> Co-Evo 双脑协同进化（PPO + Same-Snapshot GRPO），Actor 严格屏蔽未来/特权信息。
- **接口与输入输出协议**：PyTorch 检查点（.pt）+ manifest.json + SHA256SUMS.txt，附 300 种子固定零特权基准评测 JSON。

## 关键亮点与实证记录

- 公开汇报 200 固定种子 Solo N20 R14 胜率 57.5%（P1）/ 57.0%（P2），R15 隐秘通关率最高 15.5%，均叠层 428.5。
- Release v1.0.0 完整公开宏观大脑 fp16/fp32/full 权重、P1/P2 Boss 摆位权重及校验清单。

## 权重、Release 与外部资源链接

- **Release [v1.0.0](https://github.com/bmryggdrasil/AlphaStronghold/releases/tag/v1.0.0)**（2026-12-14）
  - [`coevo1_boss_placer_p1_best.pt`](https://github.com/bmryggdrasil/AlphaStronghold/releases/download/v1.0.0/coevo1_boss_placer_p1_best.pt)（33.85 MB）
  - [`coevo1_boss_placer_p2_it120.pt`](https://github.com/bmryggdrasil/AlphaStronghold/releases/download/v1.0.0/coevo1_boss_placer_p2_it120.pt)（33.85 MB）
  - [`coevo1_macro_v440_actor_fp16.pt`](https://github.com/bmryggdrasil/AlphaStronghold/releases/download/v1.0.0/coevo1_macro_v440_actor_fp16.pt)（35.89 MB）
  - [`coevo1_macro_v440_actor_fp32.pt`](https://github.com/bmryggdrasil/AlphaStronghold/releases/download/v1.0.0/coevo1_macro_v440_actor_fp32.pt)（71.74 MB）
  - [`coevo1_macro_v440_best.pt`](https://github.com/bmryggdrasil/AlphaStronghold/releases/download/v1.0.0/coevo1_macro_v440_best.pt)（323.45 MB）
  - [`coevo1_macro_v440_manifest.json`](https://github.com/bmryggdrasil/AlphaStronghold/releases/download/v1.0.0/coevo1_macro_v440_manifest.json)（4 KB）
  - [`SHA256SUMS.txt`](https://github.com/bmryggdrasil/AlphaStronghold/releases/download/v1.0.0/SHA256SUMS.txt)（1 KB）

## 仓库关键训练/模型文件线索

- `benchmarks`
- `benchmarks/00_teacher_sp_duet_v2_200.json`
- `benchmarks/01_gen1_bc_v2_eval.json`
- `benchmarks/02_gen1_bf_v0080.json`
- `benchmarks/03_gen1_pol_v0100.json`
- `benchmarks/04_gen25_v0080.json`
- `benchmarks/05_gen25_v0120.json`
- `benchmarks/06_gen25_v0160.json`
- `benchmarks/07_gen25_v0200.json`
- `benchmarks/08_gen25_v0240.json`
- `benchmarks/09_gen25_v0280.json`
- `benchmarks/10_gen25_v0320.json`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
