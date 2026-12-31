# ArkGuardRL-Viewer（RL 轨迹诊断与原生战斗帧可视化台）

> 仓库：[ArkStrongholdRL/ArkGuardRL-Viewer](https://github.com/ArkStrongholdRL/ArkGuardRL-Viewer) · 分类：高速 RL 仿真环境与测评基础设施 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [ArkStrongholdRL/ArkGuardRL-Viewer](https://github.com/ArkStrongholdRL/ArkGuardRL-Viewer) |
| 分类 | 高速 RL 仿真环境与测评基础设施 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 0 / 0 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | GPL-3.0 |
| 适配赛季与口径 | 卫戍协议：盟约 / 规程（配合 ArkGuardRL-Core 使用） |
| 最近推送时间 | `2026-11-12` |
| 最新 Release | 暂无公开 Release |

## 项目简介

卫戍协议强化学习实验的独立本地可视化工具，支持浏览状态轨迹 JSONL、诊断报告、逐轮站位/装备/盟约变化并回放原生战斗帧。

## 模型架构与训练方法

- **模型/系统架构**：Python 本地 Web 服务（默认 127.0.0.1:8765）+ 浏览器棋盘与战斗帧播放器，可挂载游戏原生渲染资源。
- **训练/优化方案**：用于强化学习训练后定位漏怪原因、检查站位朝向、复现异常回合及导出 arkguardrl/native-battle-replay-v1 战斗帧。
- **接口与输入输出协议**：读取 .jsonl/.ndjson/.json(.gz) 轨迹与诊断文件，支持仅凭 actions.jsonl.gz 结合 ArkGuardRL-Core 重放导出战斗帧。

## 关键亮点与实证记录

- 极大提升 RL 训练排障效率，可直观观察模型在 Ready 前后的每一步购买与布阵决策。

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- 该仓库主要通过说明文档或外部托管链接（如 ModelScope / Releases）分发模型。

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
