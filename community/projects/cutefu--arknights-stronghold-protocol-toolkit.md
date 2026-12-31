# Arknights Stronghold Protocol Toolkit（单人模拟 MCP / Codex Skill / DeepSeek 工具包）

> 仓库：[CuteFu/arknights-stronghold-protocol-toolkit](https://github.com/CuteFu/arknights-stronghold-protocol-toolkit) · 分类：模型实机推理与多大脑生态 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [CuteFu/arknights-stronghold-protocol-toolkit](https://github.com/CuteFu/arknights-stronghold-protocol-toolkit) |
| 分类 | 模型实机推理与多大脑生态 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 1 / 2 |
| 代码许可证 | `MIT` |
| 模型/权重许可说明 | MIT（仓库仅含工具代码与视觉模板，无第三方 RL 权重） |
| 适配赛季与口径 | 卫戍协议：规程（Windows PC 单人极速模拟与标准模拟） |
| 最近推送时间 | `2026-12-10` |
| 最新 Release | 暂无公开 Release |

## 项目简介

面向卫戍协议单人模拟的 Python AI 接入工具包，提供本地 MCP stdio 服务、Codex Skill、DeepSeek 运行器与对局花费/部署复盘看板。

## 模型架构与训练方法

- **模型/系统架构**：Python 3.11–3.13 运行时 + 本地 MCP stdio 服务 + 视觉锚点/精灵特征（assets/*.npz）与复盘看板。
- **训练/优化方案**：面向大模型自主选策略、商店运营与站位部署的离线/实机复盘闭环（附 MODEL_AUTONOMY_PLAN.md 与 AUTONOMY_RESULTS.md 实测记录，非 RL 梯度权重）。
- **接口与输入输出协议**：标准 MCP stdio 工具接口、Codex Skill 规范与 DeepSeek 自动化运行入口。

## 关键亮点与实证记录

- MIT 许可，开箱支持 MCP stdio、Codex Skill 与 DeepSeek Flash 完整跑局复盘。
- 附带结构化实测结果记录与模型自主化路线规划，适合作为 LLM Agent 评测基线。

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- `MODEL_AUTONOMY_PLAN.md`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
