# LittleDrinks/arknights（统一策略测评、示范采集与原页面回放）

> 仓库：[LittleDrinks/arknights](https://github.com/LittleDrinks/arknights) · 分类：高速 RL 仿真环境与测评基础设施 · 最近巡检：2026-12-31

## 基本信息

| 字段 | 内容 |
|---|---|
| GitHub 仓库 | [LittleDrinks/arknights](https://github.com/LittleDrinks/arknights) |
| 分类 | 高速 RL 仿真环境与测评基础设施 |
| 主要语言 | `Python` |
| GitHub Stars / Forks | 0 / 0 |
| 代码许可证 | `GPL-3.0` |
| 模型/权重许可说明 | GPL-3.0 |
| 适配赛季与口径 | 默认盟约 act2autochess，支持通过环境变量切换规程·序列Ⅰ（act3autochess@V3_1） |
| 最近推送时间 | `2026-12-04` |
| 最新 Release | 暂无公开 Release |

## 项目简介

面向卫戍协议 Agent 研究的可复现评测框架，提供统一玩家同步接口 play(game)、多人伙伴基准套件、真人联机示范采集与原页面回放。

## 模型架构与训练方法

- **模型/系统架构**：Python + Node.js 测评/适配/采集/回放四模块（adapter / evaluate / replay / collect），固定上游复刻引擎 submodule。
- **训练/优化方案**：支持真人联机对局片段采集与示范集导出，内置 smoke / abyss-dev 等固定种子多人基准用于跨模型横向对比。
- **接口与输入输出协议**：同步字典观测与参数化动作接口 play(game)，统一统计技术失败、正常败局、团队成绩与学习席个人成绩。

## 关键亮点与实证记录

- 评测规范严谨（固定种子封存、全分母统计、单列技术超时），适合做跨算法/跨模型公平打榜基准。

## 权重、Release 与外部资源链接

- 当前未在 GitHub Releases 检索到公开打包权重；请前往原仓库查看代码内嵌检查点或训练复现脚本。

## 仓库关键训练/模型文件线索

- `arknights/evaluate`
- `arknights/evaluate/__init__.py`
- `arknights/evaluate/_legacy`
- `arknights/evaluate/_legacy/adapters`
- `arknights/evaluate/_legacy/adapters/controllers`
- `arknights/evaluate/_legacy/adapters/controllers/items`
- `arknights/evaluate/_legacy/adapters/controllers/items/README.md`
- `arknights/evaluate/_legacy/adapters/controllers/items/VALIDATION.md`
- `arknights/evaluate/_legacy/adapters/controllers/items/control.mjs`
- `arknights/evaluate/_legacy/adapters/controllers/items/control.test.mjs`
- `arknights/evaluate/_legacy/adapters/controllers/items/evaluate.py`
- `arknights/evaluate/_legacy/adapters/controllers/items/loader.mjs`

## 合规与来源声明

- 本资料卡仅记录公开仓库元信息、技术路线与原始发布链接，**不包含**上游源码副本、模型权重或游戏原始数据。
- 《明日方舟》及「卫戍协议」相关名称、角色与数据版权归原权利人所有；具体代码与权重使用范围请以原仓库 `LICENSE` / `NOTICE` 为准。

[返回社区项目总览](../INDEX.md)
