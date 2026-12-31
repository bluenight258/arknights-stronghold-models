# Stronghold Hub（跨平台多大脑实机作战台）

> 仓库：[bombomdragon/arknights-stronghold-hub](https://github.com/bombomdragon/arknights-stronghold-hub) · 分类：模型实机推理与多大脑生态 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [bombomdragon/arknights-stronghold-hub](https://github.com/bombomdragon/arknights-stronghold-hub) |
| 分类 | 模型实机推理与多大脑生态 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 0 / 0 |
| 代码许可证 | `NONE` |
| 模型/权重许可说明 | 未声明开源许可证（无 LICENSE 文件） |
| 适配赛季与口径 | 卫戍协议：盟约 / 规程 2.8.01 |
| 最近推送时间 | `2026-12-18` |
| 最新 Release | 暂无公开 Release |

> [!WARNING]
> 该仓库目前未包含开源许可证文件（`NONE`）。根据默认著作权法，未经作者明确授权请勿直接打包分发其源码或模型文件，本库仅作索引与技术档案记录。

## 项目简介

支持 macOS/Windows/Linux 的多大脑可插拔实机作战台，整合 AlphaArk v0.3.0 本地神经大脑、云端大模型混合宏规划、接力指挥 API 与 ONNX RL 接口。

## 模型架构与训练方法

- **模型/系统架构**：可插拔多大脑路由（alpha_ark / hybrid / llm / relay / 规则 & ONNX）+ 7×4 SVG 实时战术 Web 沙盘。
- **训练/优化方案**：仓库包含 alpha_ark_core/training/ 特征与模型代码，主打 AlphaArk 本地推理与 LLM 宏观规划的混合协同。
- **接口与输入输出协议**：本地 Web 控制台（8765 端口）+ HTTP 接力 API（GET /api/relay/state、POST /api/relay/plan）+ 通用 ADB。

## 关键亮点与实证记录

- 探索了「云端 LLM 宏队列 + AlphaArk 站位生成器」混合范式，并适配 macOS Apple Silicon 环境。

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- `alpha_ark_core/training`
- `alpha_ark_core/training/econ`
- `alpha_ark_core/training/econ/full`
- `alpha_ark_core/training/econ/full/attn`
- `alpha_ark_core/training/econ/full/attn/model.py`
- `alpha_ark_core/training/econ/full/vocab.json`
- `alpha_ark_core/training/econ/versions`
- `alpha_ark_core/training/econ/versions/v3_1_1`
- `alpha_ark_core/training/econ/versions/v3_1_1/cycle_dps2.json`
- `alpha_ark_core/training/econ/versions/v3_1_1/full`
- `alpha_ark_core/training/econ/versions/v3_1_1/full/vocab.json`
- `alpha_ark_core/training/econ/versions/v3_1_1/loadout.json`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
