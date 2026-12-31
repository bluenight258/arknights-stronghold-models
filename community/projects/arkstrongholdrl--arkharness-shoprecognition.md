# ArkHarness 商店卡面识别 ONNX 视觉模型

> 仓库：[ArkStrongholdRL/ArkHarness-ShopRecognition](https://github.com/ArkStrongholdRL/ArkHarness-ShopRecognition) · 分类：实机视觉识别与辅助模型 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [ArkStrongholdRL/ArkHarness-ShopRecognition](https://github.com/ArkStrongholdRL/ArkHarness-ShopRecognition) |
| 分类 | 实机视觉识别与辅助模型 |
| 主要语言 | `未标注` |
| GitHub Stars / Forks | 0 / 0 |
| 代码许可证 | `Apache-2.0 (README/ModelScope)` |
| 模型/权重许可说明 | Apache-2.0（模型权重与 ModelScope 模型卡一致；游戏素材版权归原权利人） |
| 适配赛季与口径 | 卫戍协议：规程（适配 MaaFramework NeuralNetworkClassify 节点） |
| 最近推送时间 | `2026-12-15` |
| 最新 Release | 暂无公开 Release |

## 项目简介

专为卫戍协议普通商店与免费奖励卡面设计的神经网络图像分类模型，直接输出 203 类干员/物品 logits，降低纯 OCR 识字误差与耗时。

## 模型架构与训练方法

- **模型/系统架构**：ONNX 分类网络（shop_faces.onnx），内部集成多位置裁剪与投票机制。
- **训练/优化方案**：面向 144 名干员 + 58 件物品 + 1 类背景/弃权（共 203 类）训练的端到端视觉分类模型。
- **接口与输入输出协议**：输入 rgb float32 [1, 3, 104, 108]（像素范围 0–1）；输出 logits [1, 203]；SHA-256 为 45bc0121d07fefac7539ad521c3106f7ed1cd0c9e64814f45af6b21d8a960515。

## 关键亮点与实证记录

- 权重托管于 ModelScope（HarcoChen/ArkHarness-ShopRecognition），可直接接入 MaaFramework 的 Shop.Face 识别节点，未命中时再回退 OCR。

## 权重、Release 与外部资源链接

- [ModelScope 权重仓库（shop_faces.onnx / labels.json / SHOP_FACES.json）](https://modelscope.cn/models/HarcoChen/ArkHarness-ShopRecognition)

## 仓库关键训练/模型文件线索

- 该仓库主要通过说明文档或外部托管链接（如 ModelScope / Releases）分发模型。

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
