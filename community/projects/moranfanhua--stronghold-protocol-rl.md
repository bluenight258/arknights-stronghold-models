# stronghold-protocol-rl / weishu-train（无模拟器真机模仿 + RL 框架）

> 仓库：[moranfanhua/stronghold-protocol-rl](https://github.com/moranfanhua/stronghold-protocol-rl) · 分类：强化学习决策模型与训练框架 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [moranfanhua/stronghold-protocol-rl](https://github.com/moranfanhua/stronghold-protocol-rl) |
| 分类 | 强化学习决策模型与训练框架 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 0 / 1 |
| 代码许可证 | `NONE` |
| 模型/权重许可说明 | 未声明开源许可证（无 LICENSE 文件，目前暂无公开 Release 权重） |
| 适配赛季与口径 | 卫戍协议·规程（Season 3，1280×720 真机 UI 坐标） |
| 最近推送时间 | `2026-11-30` |
| 最新 Release | 暂无公开 Release |

> [!WARNING]
> 该仓库目前未包含开源许可证文件（`NONE`）。根据默认著作权法，未经作者明确授权请勿直接打包分发其源码或模型文件，本库仅作索引与技术档案记录。

## 项目简介

不依赖同人复刻模拟器的真机强化学习与离线模仿学习框架，结合 MAA 录制与主播实战录像抽帧构建三段式训练闭环。

## 模型架构与训练方法

- **模型/系统架构**：显式编码开局三阶段 Ban 位耦合（STRATEGY_FEAT_DIM=20）与整备/装备/2D 阵型编码器（GLOBAL_FEAT_DIM=34, ACTION_FEAT_DIM=33）。
- **训练/优化方案**：Stage 0（MAA 影子录制 + 视频两阶段抽帧转 JSONL/SQLite）-> Stage 1（BC / Return-Weighted BC 冷启动）-> 离线/真机策略迭代。
- **接口与输入输出协议**：提供 C++ MAA 桥接客户端（maa_bridge/StrongholdPolicyClient.hpp）与本地策略服务接口。

## 关键亮点与实证记录

- 独特技术路线：直接面向官服真机 UI 与主播 VOD 抽帧，覆盖主动策略技、冻结、装备目标分配与 Ban 位红标禁选。
- 目前以训练管线与数据编译工具为主，尚未发布预训练权重 Release。

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- `maa_bridge/StrongholdPolicyClient.hpp`
- `tests/test_server_and_training.py`
- `weishu_train`
- `weishu_train/__init__.py`
- `weishu_train/assets`
- `weishu_train/assets/confirm_info_720p.png`
- `weishu_train/assets/maps`
- `weishu_train/assets/maps/map_01.png`
- `weishu_train/assets/maps/map_02.png`
- `weishu_train/assets/maps/map_03.png`
- `weishu_train/assets/maps/map_04.png`
- `weishu_train/assets/maps/map_05.png`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
