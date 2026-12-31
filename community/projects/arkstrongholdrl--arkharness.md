# ArkHarness（MaaFramework 规程自动化与多模型推理运行时）

> 仓库：[ArkStrongholdRL/ArkHarness](https://github.com/ArkStrongholdRL/ArkHarness) · 分类：模型实机推理与多大脑生态 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [ArkStrongholdRL/ArkHarness](https://github.com/ArkStrongholdRL/ArkHarness) |
| 分类 | 模型实机推理与多大脑生态 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 10 / 2 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | 代码 GPL-3.0；内置决策模型仅供非商业使用（详见仓库 NOTICE） |
| 适配赛季与口径 | 卫戍协议：规程（单人模拟 + 多人联合模拟） |
| 最近推送时间 | `2026-12-30` |
| 最新 Release | [v0.7.0](https://github.com/ArkStrongholdRL/ArkHarness/releases/tag/v0.7.0)（2026-12-26） |

## 项目简介

跨平台（Windows/macOS）卫戍协议自动化框架，内置 ONNX 版 AlphaArk、Siracusa V23、Solo20 决策模型与 MCP 接入，并附带棋盘视觉小模型训练脚本。

## 模型架构与训练方法

- **模型/系统架构**：MaaFramework 执行层 + ONNX 决策/摆位模型推理（assets/alpha-ark/decision.onnx、placement.onnx）+ 自研棋盘占格/棋子身份分类器训练工具（tools/train_board_occupancy.py、train_piece_identity.py）。
- **训练/优化方案**：实机决策集成上游及社区 RL 模型，同时仓库自带实机视觉辅助小模型（占格检测、棋子识别、数字 OCR）的训练与发布脚本。
- **接口与输入输出协议**：支持自定义模型适配器插件、ONNX 模型打包发布（tools/release_models.py）与 MCP 大模型接管。

## 关键亮点与实证记录

- 更新非常活跃（正式 Release v0.7.0，2026-12-30 主干已合入 PR #102/#103，增强开战棋盘与识别置信度取证日志并精简问题诊断包，底层升级至 ArkGuardRL-Core 0.5.x），同时打包了 AlphaArk、Siracusa V23 与 Solo20 模型并公开视觉小模型训练脚本。

## 权重、Release 与外部资源链接

- **Release [v0.7.0](https://github.com/ArkStrongholdRL/ArkHarness/releases/tag/v0.7.0)**（2026-12-26）
  - [`ArkHarness-v0.7.0-macos-arm64.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.7.0/ArkHarness-v0.7.0-macos-arm64.zip)（215.56 MB）
  - [`ArkHarness-v0.7.0-update.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.7.0/ArkHarness-v0.7.0-update.zip)（31.73 MB）
  - [`ArkHarness-v0.7.0-windows-x64-portable.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.7.0/ArkHarness-v0.7.0-windows-x64-portable.zip)（227.70 MB）
- **Release [v0.6.0](https://github.com/ArkStrongholdRL/ArkHarness/releases/tag/v0.6.0)**（2026-12-25）
  - [`ArkHarness-v0.6.0-macos-arm64.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.6.0/ArkHarness-v0.6.0-macos-arm64.zip)（159.42 MB）
  - [`ArkHarness-v0.6.0-update.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.6.0/ArkHarness-v0.6.0-update.zip)（29.16 MB）
  - [`ArkHarness-v0.6.0-windows-x64-portable.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.6.0/ArkHarness-v0.6.0-windows-x64-portable.zip)（171.57 MB）
- **Release [v0.5.0](https://github.com/ArkStrongholdRL/ArkHarness/releases/tag/v0.5.0)**（2026-12-23）
  - [`ArkHarness-v0.5.0-source.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.5.0/ArkHarness-v0.5.0-source.zip)（10.59 MB）
  - [`ArkHarness-v0.5.0-source.zip.sha256`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.5.0/ArkHarness-v0.5.0-source.zip.sha256)（1 KB）
  - [`ArkHarness-v0.5.0-update-full.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.5.0/ArkHarness-v0.5.0-update-full.zip)（23.24 MB）
  - [`ArkHarness-v0.5.0-update.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.5.0/ArkHarness-v0.5.0-update.zip)（23.24 MB）
  - [`ArkHarness-v0.5.0-windows-x64-full.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.5.0/ArkHarness-v0.5.0-windows-x64-full.zip)（396.80 MB）
  - [`ArkHarness-v0.5.0-windows-x64-full.zip.sha256`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.5.0/ArkHarness-v0.5.0-windows-x64-full.zip.sha256)（1 KB）
  - [`ArkHarness-v0.5.0-windows-x64-portable.zip`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.5.0/ArkHarness-v0.5.0-windows-x64-portable.zip)（235.02 MB）
  - [`ArkHarness-v0.5.0-windows-x64-portable.zip.sha256`](https://github.com/ArkStrongholdRL/ArkHarness/releases/download/v0.5.0/ArkHarness-v0.5.0-windows-x64-portable.zip.sha256)（1 KB）

## 仓库关键训练/模型文件线索

- `assets/alpha-ark/decision.onnx`
- `assets/alpha-ark/placement.onnx`
- `assets/resource/model`
- `assets/resource/model/ocr`
- `assets/resource/model/ocr/digits`
- `assets/resource/model/ocr/digits/keys.txt`
- `assets/resource/model/ocr/digits/rec.onnx`
- `assets/resource/pipeline/BENCH.json`
- `docs/images/models.svg`
- `models`
- `models/README.md`
- `tools/fetch_field_models.py`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
