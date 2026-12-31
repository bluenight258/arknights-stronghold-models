# StrongholdHub（卫戍终端 · Electron + Python 实机分析与多模型托管工作台）

> 仓库：[montongyu/StrongholdHub](https://github.com/montongyu/StrongholdHub) · 分类：模型实机推理与多大脑生态 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [montongyu/StrongholdHub](https://github.com/montongyu/StrongholdHub) |
| 分类 | 模型实机推理与多大脑生态 |
| 主要语言 | `TypeScript` |
| GitHub Stars / Forks | 1 / 0 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | 代码 GPL-3.0；内置第三方模型与组件许可详见仓库 docs/PORTABLE.md |
| 适配赛季与口径 | 卫戍协议：盟约 / 规程（Windows x64，单人、联机托管与联机连打） |
| 最近推送时间 | `2026-12-30` |
| 最新 Release | [hub-preview-3](https://github.com/montongyu/StrongholdHub/releases/tag/hub-preview-3)（2026-12-30） |

## 项目简介

面向《明日方舟》卫戍协议的 Windows x64 桌面工作台，集成实时只读监听、对局回放、战前推演、商店规划、自动倒转与内置四模型单人/联机 AI 托管。

## 模型架构与训练方法

- **模型/系统架构**：Electron + TypeScript 桌面界面 + 内置 Python 推理与脚本层（scripts/hub_models.py）+ 本地卫戍战斗推演引擎（vendor/stronghold-sim），开箱内置 V8 与三套 AlphaArk 模型。
- **训练/优化方案**：定位为实机辅助分析与多模型托管终端（不含独立 RL 训练器），支持不同模型评测对比（AI评测.md）与可插拔计算插件（COMPUTE_PLUGINS.md）。
- **接口与输入输出协议**：Windows 独立桌面客户端（不叠加游戏画面），支持实时监听、JSONL 回放导入与本地模型推理，Releases 提供 x64 安装包与便携 ZIP 及 SHA256SUMS.txt。

## 关键亮点与实证记录

- 2026-12-30 连续发布 hub-preview-1 至 hub-preview-3，在单一便携/安装程序中集成实时阵容分析、战前换人推演、商店找牌概率、自动倒转与单人/联机四模型 AI 代打。
- 附带完整的 AI 评测记录、便携组件许可说明（docs/PORTABLE.md）与计算插件架构文档（COMPUTE_PLUGINS.md）。

## 权重、Release 与外部资源链接

- **Release [hub-preview-3](https://github.com/montongyu/StrongholdHub/releases/tag/hub-preview-3)**（2026-12-30）
  - [`SHA256SUMS.txt`](https://github.com/montongyu/StrongholdHub/releases/download/hub-preview-3/SHA256SUMS.txt)（1 KB）
  - [`StrongholdHub-Windows-x64.zip`](https://github.com/montongyu/StrongholdHub/releases/download/hub-preview-3/StrongholdHub-Windows-x64.zip)（588.31 MB）
- **Release [hub-preview-2](https://github.com/montongyu/StrongholdHub/releases/tag/hub-preview-2)**（2026-12-30）
  - [`SHA256SUMS.txt`](https://github.com/montongyu/StrongholdHub/releases/download/hub-preview-2/SHA256SUMS.txt)（1 KB）
  - [`StrongholdHub-Windows-x64.zip`](https://github.com/montongyu/StrongholdHub/releases/download/hub-preview-2/StrongholdHub-Windows-x64.zip)（588.31 MB）
- **Release [hub-preview-1](https://github.com/montongyu/StrongholdHub/releases/tag/hub-preview-1)**（2026-12-30）
  - [`SHA256SUMS.txt`](https://github.com/montongyu/StrongholdHub/releases/download/hub-preview-1/SHA256SUMS.txt)（1 KB）
  - [`StrongholdHub-Windows-x64.zip`](https://github.com/montongyu/StrongholdHub/releases/download/hub-preview-1/StrongholdHub-Windows-x64.zip)（499.46 MB）

## 仓库关键训练/模型文件线索

- `assets/operator-avatars/char_606_csuppo.png`
- `assets/strategy-icons/band_support.webp`
- `renderer/damage-model.js`
- `scripts/hub_models.py`
- `scripts/test-hub-support.cjs`
- `src/hub/benchmark.ts`
- `src/hub/support.ts`
- `ui/hub/support.css`
- `ui/hub/support.tsx`
- `ui/studio/career/model.ts`
- `vendor/stronghold-sim/server/match/botIoletaPolicy.js`
- `vendor/stronghold-sim/server/sim/content/support`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
