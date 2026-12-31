# stronghold-mcp（卫戍协议 MCP Server 与 Agent 复盘闭环）

> 仓库：[yuzelingsha/stronghold-mcp](https://github.com/yuzelingsha/stronghold-mcp) · 分类：模型实机推理与多大脑生态 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [yuzelingsha/stronghold-mcp](https://github.com/yuzelingsha/stronghold-mcp) |
| 分类 | 模型实机推理与多大脑生态 |
| 主要语言 | `JavaScript` |
| GitHub Stars / Forks | 1 / 0 |
| 代码许可证 | `MIT` |
| 模型/权重许可说明 | MIT |
| 适配赛季与口径 | 卫戍协议：盟约与规程（兼容复刻版 0.3.x 与 0.4.x 多版本房间） |
| 最近推送时间 | `2026-12-26` |
| 最新 Release | 暂无公开 Release |

## 项目简介

标准 Model Context Protocol（MCP）服务端，让大模型 Agent 以普通玩家身份直连 Stronghold-Protocol 房间对局，并在结算后自动整理战报与经验写回。

## 模型架构与训练方法

- **模型/系统架构**：Node.js 22+ MCP Server + 可选 Python SDK 本地 driver，通过 WebSocket 与游戏服交互并校验全部动作。
- **训练/优化方案**：面向 LLM Agent 的在线决策、局面观察（observation.md）与跨局经验记忆/复盘迭代（非梯度权重更新）。
- **接口与输入输出协议**：标准 MCP stdio / Streamable HTTP 协议（stronghold_connect、stronghold_observe 等工具集）。

## 关键亮点与实证记录

- 适合用来评测大模型在卫戍协议中的长程运营与布阵能力，或为模仿学习采集带自然语言思维链的对局日志。

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- `docs/training-rooms.md`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
