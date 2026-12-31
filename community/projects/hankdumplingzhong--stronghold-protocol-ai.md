# Stronghold-Protocol-AI（本地规则与战斗预演具名 AI 队友合集）

> 仓库：[HankDUMPLINGZhong/Stronghold-Protocol-AI](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI) · 分类：模型实机推理与多大脑生态 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [HankDUMPLINGZhong/Stronghold-Protocol-AI](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI) |
| 分类 | 模型实机推理与多大脑生态 |
| 主要语言 | `JavaScript` |
| GitHub Stars / Forks | 14 / 4 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | GPL-3.0 |
| 适配赛季与口径 | 卫戍协议：盟约 Web 复刻版（Stronghold-Protocol） |
| 最近推送时间 | `2026-11-02` |
| 最新 Release | [zumama-v0.2.1](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/tag/zumama-v0.2.1)（2026-11-02） |

## 项目简介

为同人网页复刻版打造的纯本地规则 + 战斗预演具名 AI 队友（祖玛玛/阿尔图罗/拉维妮娅），无需 LLM 或 GPU，常作强化学习训练陪练与强度基线。

## 模型架构与训练方法

- **模型/系统架构**：模块化 JS 策略插件（经济规划、拉特兰/叙拉古/萨尔贡发育、火力控制与 Boss 战斗预演 botBossRehearsal.js）。
- **训练/优化方案**：启发式专家规则 + 战前战斗模拟预演（无神经网络权重），附 benchmarks 目录与宿主兼容清单。
- **接口与输入输出协议**：作为复刻版等待室精英 AI 插件安装，Releases 提供带 SHA-256 校验的独立 ZIP 包。

## 关键亮点与实证记录

- 多人联机 RL 训练中极具价值的强力非神经队友/基线参照，支持独立升级与一键安装。

## 权重、Release 与外部资源链接

- **Release [zumama-v0.2.1](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/tag/zumama-v0.2.1)**（2026-11-02）
  - [`AI-Zumama-v0.2.1.zip`](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/download/zumama-v0.2.1/AI-Zumama-v0.2.1.zip)（1.31 MB）
  - [`AI-Zumama-v0.2.1.zip.sha256`](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/download/zumama-v0.2.1/AI-Zumama-v0.2.1.zip.sha256)（1 KB）
- **Release [lavinia-v0.3.1](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/tag/lavinia-v0.3.1)**（2026-11-02）
  - [`AI-Lavinia-v0.3.1.zip`](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/download/lavinia-v0.3.1/AI-Lavinia-v0.3.1.zip)（2.04 MB）
  - [`AI-Lavinia-v0.3.1.zip.sha256`](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/download/lavinia-v0.3.1/AI-Lavinia-v0.3.1.zip.sha256)（1 KB）
- **Release [arturia-v0.3.1](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/tag/arturia-v0.3.1)**（2026-11-02）
  - [`AI-Arturia-v0.3.1.zip`](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/download/arturia-v0.3.1/AI-Arturia-v0.3.1.zip)（1.95 MB）
  - [`AI-Arturia-v0.3.1.zip.sha256`](https://github.com/HankDUMPLINGZhong/Stronghold-Protocol-AI/releases/download/arturia-v0.3.1/AI-Arturia-v0.3.1.zip.sha256)（1 KB）

## 仓库关键训练/模型文件线索

- `addons/arturia/policy`
- `addons/arturia/policy/server`
- `addons/arturia/policy/server/match`
- `addons/arturia/policy/server/match/arturia`
- `addons/arturia/policy/server/match/arturia/four-policy`
- `addons/arturia/policy/server/match/arturia/four-policy/server`
- `addons/arturia/policy/server/match/arturia/four-policy/server/match`
- `addons/arturia/policy/server/match/arturia/four-policy/server/match/botBossRehearsal.js`
- `addons/arturia/policy/server/match/arturia/four-policy/server/match/botCoreStrategies.js`
- `addons/arturia/policy/server/match/arturia/four-policy/server/match/botDevelopment.js`
- `addons/arturia/policy/server/match/arturia/four-policy/server/match/botEconomy.js`
- `addons/arturia/policy/server/match/arturia/four-policy/server/match/botFireControl.js`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
