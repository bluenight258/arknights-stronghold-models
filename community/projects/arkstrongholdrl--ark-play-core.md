# Ark Play Core（DSH / Codex 插件共用原生 WebSocket 对局核心）

> 仓库：[ArkStrongholdRL/ark-play-core](https://github.com/ArkStrongholdRL/ark-play-core) · 分类：模型实机推理与多大脑生态 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [ArkStrongholdRL/ark-play-core](https://github.com/ArkStrongholdRL/ark-play-core) |
| 分类 | 模型实机推理与多大脑生态 |
| 主要语言 | `JavaScript` |
| GitHub Stars / Forks | 1 / 1 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | GPL-3.0（仅源码，运行时按需从配置站点加载公开模拟数据） |
| 适配赛季与口径 | 卫戍协议：盟约 Web 复刻版（兼容 app 0.3.0 / 0.3.1 与 vanilla protocol v1） |
| 最近推送时间 | `2026-12-26` |
| 最新 Release | 暂无公开 Release |

## 项目简介

ArkStrongholdRL 官方维护的共享原生 /ws 对局客户端内核，为 DSH 与 Codex 卫戍协议插件提供 5 个对局工具、精简观测、动作批处理与战斗 Worker。

## 模型架构与训练方法

- **模型/系统架构**：Node.js 22/24 模块化运行时（src/site-worker.mjs、src/site-loader.mjs），封装房间加入、状态恢复、LLM 控制器声明与站点内容校验。
- **训练/优化方案**：面向大模型与脚本控制器的统一在线协议与状态观测底座（不含梯度训练器与权重文件）。
- **接口与输入输出协议**：JavaScript API createTools({url, client})，供外部 MCP / 插件宿主封装工具调用。

## 关键亮点与实证记录

- ArkStrongholdRL 组织生态新增核心底层库，将多宿主客户端共用的 WebSocket 对局与战斗 Worker 逻辑解耦沉淀。

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- 该仓库主要通过说明文档或外部托管链接（如 ModelScope / Releases）分发模型。

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
