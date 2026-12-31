# Ark-Auto（WPF 实机桌面助手与离线策略训练工作台）

> 仓库：[Soapman233/Ark-auto](https://github.com/Soapman233/Ark-auto) · 分类：模型实机推理与多大脑生态 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [Soapman233/Ark-auto](https://github.com/Soapman233/Ark-auto) |
| 分类 | 模型实机推理与多大脑生态 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 0 / 0 |
| 代码许可证 | `NONE` |
| 模型/权重许可说明 | 未声明开源许可证（无 LICENSE 文件，尚处于开发验收阶段） |
| 适配赛季与口径 | 卫戍协议：规程（Windows 原生客户端，开发中暂未发布正式 Release） |
| 最近推送时间 | `2026-12-30` |
| 最新 Release | 暂无公开 Release |

> [!WARNING]
> 该仓库目前未包含开源许可证文件（`NONE`）。根据默认著作权法，未经作者明确授权请勿直接打包分发其源码或模型文件，本库仅作索引与技术档案记录。

## 项目简介

Windows 原生 WPF 卫戍协议桌面助手，融合 15 套流派知识库、离线对局策略训练面板（webtrain）与 MaaFramework 多人回执核验。

## 模型架构与训练方法

- **模型/系统架构**：C# WPF 桌面端（含 TrainingView.cs / ModelCheck.cs）+ Node.js/Python 策略与离线训练模块（lib/webtrain-engine.mjs、webtrain-learning.mjs 等）。
- **训练/优化方案**：提供面向复奏四合院、二本谢叙、迅捷萨尔贡等 15 个流派的策略比较与离线模拟策略学习链路。
- **接口与输入输出协议**：本地桌面端 + 离线策略评估与流派 JSON 目录（client/data/styles.json）。

## 关键亮点与实证记录

- 持续活跃维护，将流派知识库、离线训练视图与多人实机验收测试整合在同一工程中。
- 2026-12-30 迭代至 0.9.9：集成 AlphaArk 0.4.0 原生推理链路与四席训练输入校验（支持 128 局联机模拟对照评估），同时配套四席终极经济挑战者审计与离线多人 HUD 录像复训工具。

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- `client/shell/AlphaModel.cs`
- `client/shell/ModelCheck.cs`
- `client/shell/TrainingView.cs`
- `lib/bond-evaluation.mjs`
- `lib/brick-econ-client.mjs`
- `lib/brick-policy.mjs`
- `lib/court-policy.mjs`
- `lib/lineup-policy.mjs`
- `lib/models.mjs`
- `lib/preset-policy.mjs`
- `lib/silver-policy.mjs`
- `lib/silver-support.mjs`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
