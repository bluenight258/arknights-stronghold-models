# ArkBridge（MaaCore 文字化 MCP / CLI 实机 Agent 桥接器）

> 仓库：[cygkk1122/ArkBridge-Public](https://github.com/cygkk1122/ArkBridge-Public) · 分类：模型实机推理与多大脑生态 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [cygkk1122/ArkBridge-Public](https://github.com/cygkk1122/ArkBridge-Public) |
| 分类 | 模型实机推理与多大脑生态 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 0 / 0 |
| 代码许可证 | `NONE` |
| 模型/权重许可说明 | 未声明开源许可证（无 LICENSE 文件，复用前请确认作者授权） |
| 适配赛季与口径 | 卫戍协议：规程（个人独立模拟规程等级 1，固定 V3_1_1 赛季资料） |
| 最近推送时间 | `2026-12-28` |
| 最新 Release | 暂无公开 Release |

> [!WARNING]
> 该仓库目前未包含开源许可证文件（`NONE`）。根据默认著作权法，未经作者明确授权请勿直接打包分发其源码或模型文件，本库仅作索引与技术档案记录。

## 项目简介

基于 MaaCore v6.22.0、OCR 与局部图像识别的 Windows / MuMu 实机桥接框架，把卫戍协议个人独立模拟规程等级 1 抽象为 6 个纯文字 MCP / CLI 工具供 Agent 自主游玩。

## 模型架构与训练方法

- **模型/系统架构**：Python 3.12 独立虚拟环境 + MaaCore + OCR/局部识图状态抽取 + 6 个文字化 MCP/CLI 决策工具及 V3_1_1 静态知识库。
- **训练/优化方案**：面向可调用本地工具的通用大模型 Agent（纯文字观测与动作调用，含离线自检脚本 check_install，无独立 RL 权重）。
- **接口与输入输出协议**：提供 ArkBridge.cmd CLI、6 个 MCP 工具接口及 skills/arkbridge-stronghold/SKILL.md 技能规范。

## 关键亮点与实证记录

- 端到端覆盖从开局选盟约、买卖棋子、站位开战到结算回厅的纯文字 Agent 控制链路，强调操作核实与防重复下单。

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- 该仓库主要通过说明文档或外部托管链接（如 ModelScope / Releases）分发模型。

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
