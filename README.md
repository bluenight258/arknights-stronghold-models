# 卫戍协议助手 · 模型库

[主程序与训练代码](https://github.com/bluenight258/arknights-stronghold-ai) · [下载 R4 组件（MetaV3-Split D2）](https://github.com/bluenight258/arknights-stronghold-models/releases/tag/models-v0.8.38-2.8.01-r4) · [R4 校验清单](v5/SHA256SUMS) · [R3 组件](https://github.com/bluenight258/arknights-stronghold-models/releases/tag/models-v0.8.37-2.8.01-r3) · [旧版 R2](https://github.com/bluenight258/arknights-stronghold-models/releases/tag/models-v8.3.5.4-2.8.01-r2)

使用 [0.8.37 测试版](https://github.com/bluenight258/arknights-stronghold-ai/releases/tag/v0.8.37-2.8.01)或后续兼容版本。从「模型库 → 检查更新」安装需要的模型，再点「选用」。已装模型可离线使用。8.3.6.0 继续读取原有的 [R2 目录](catalog.json)，要用 V4 请先更新程序。

本库只维护模型目录和发布记录。权重、推理组件、配套数据、许可和对应源码存放在 Releases 中。多个模型共用的文件只下载一次。**请勿把单个 ZIP 解压覆盖原安装目录**，同一模型所需的文件可能分布在多个组件中。

## 当前模型目录

- **[R4 目录（v5/catalog.json）](v5/catalog.json)**（最新）：提供 10 个模型包、11 个作战台配置，在 R3 基础上新增独立冠军权重 **MetaV3-Split D2 · 复奏/阿米娅（单人终极+20）**（`metav3_split_d2`，复用 R2 的 999 层双网引擎与共享数据）。已装 0.8.38 工作台的用户可直接下载 [R4 发布页的便携模型安装包](https://github.com/bluenight258/arknights-stronghold-models/releases/tag/models-v0.8.38-2.8.01-r4) 一键安装并支持无损还原。
- **[R3 目录（v4/catalog.json）](v4/catalog.json)**：保持原样不变，供未打补丁的 0.8.37 / 0.8.38 客户端继续读取。
- **[R2 目录（catalog.json）](catalog.json)**：保持原样不变，供 8.3.6.0 客户端继续读取。

[R3 目录](v4/catalog.json)提供 9 个模型包、10 个作战台配置。**阿米娅和复奏各有一份独立的 V4 权重**，可以单独安装、同时保留。阿米娅版推荐阿米娅或重点监护，复奏版推荐复奏或私募基金。换开局策略不会替换当前模型。原 MetaV3 可选择上限版或 V6.1 兜底版。

V4 新增两组经独立校验的经济与摆位推理文件，复用 R2 的双网引擎、数据和配置。未分发新训练存档。其余七组模型来自[公开的 V8.3.5.4 安装程序](https://github.com/bluenight258/arknights-stronghold-ai/releases/tag/v8.3.5.4-2.8.01)，适配 2.8.01。安装程序的 SHA-256 记录在 [release.json](release.json)。

| 作战台选项 | 模型 ID | 首次下载约 MB |
|---|---|---:|
| MetaV3-Split D2 · 复奏/阿米娅（单人终极+20） | `metav3_split_d2` | 27.64 |
| V4 阿米娅 S62 IT64 | `alphaark_carry_v4_amiya` | 22.67 |
| V4 复奏 S54 IT24 | `alphaark_carry_v4_bonus` | 22.67 |
| AlphaArk 原版 | `alphaark` | 33.65 |
| AlphaArk 低换位版 | `alphaark_stable` | 33.65 |
| AlphaArk 血狼版 | `alphaark_bloodwolf` | 34.54 |
| 上限版与 V6.1 兜底版 | `unified_metav3` | 59.83 |
| 兜底 V2 IT20 | `alphaark_carry_v2` | 22.67 |
| 四策略兜底 V2.3 IT64 | `alphaark_carry_v23` | 22.67 |
| 幻雨之秋高叠层版 | `alphaark_rain_hs5` | 30.34 |

安装 AlphaArk 原版后再选低换位版时，客户端会复用已经校验过的组件。实际下载量取决于本机缓存。

## 离线安装

1. 下载 [R3](https://github.com/bluenight258/arknights-stronghold-models/releases/tag/models-v0.8.37-2.8.01-r3) 的 `catalog.json`、`SHA256SUMS` 和两个 V4 ZIP。再从 [R2](https://github.com/bluenight258/arknights-stronghold-models/releases/tag/models-v8.3.5.4-2.8.01-r2) 下载 `runtime-alphaark_carry_v2.zip` 与 `shared-data.zip`，和 R3 文件放在同一目录。只安装一个特化模型时，只需下载它对应的 V4 ZIP。要保留全量离线库，请同时下载 R2 的全部 11 个组件 ZIP。保留 R3 的目录和校验清单。
2. 在支持模型库的主程序源码根目录运行下列命令。首次离线使用需提供客户端内置摘要匹配的目录，后续也可使用曾在线校验的目录。

```powershell
python -X utf8 stronghold_maa/model_library.py install alphaark_carry_v4_amiya --from-dir D:\StrongholdModels
python -X utf8 stronghold_maa/model_library.py install alphaark_carry_v4_bonus --from-dir D:\StrongholdModels
```

## 目录与发布约定

- [v4/catalog.json](v4/catalog.json) 的 `models` 按 ID 描述适配器、版本和每个安装路径对应的 SHA-256。`parts` 记录每个 ZIP 的发布标签、大小、摘要和内部文件索引。
- 同一模型 ID 的一个版本只对应一份确定的文件清单。更新时保留旧 Release，递增目录序号。更换原生可执行文件需要先在主程序审查并加入受信任的引擎。
- 请将模型说明、来源、许可、输入输出协议和测试结果随提案提交。请勿直接提交权重、训练检查点、动态库或本地数据库。
- 本地模型入库提案见 [community/proposals/20261230-local-models.md](community/proposals/20261230-local-models.md)（仅文本说明与校验记录，不含二进制）。

## 社区 AI 模型与训练项目索引

为方便追踪与对比《明日方舟》卫戍协议生态的各类强化学习模型、训练框架、仿真环境与视觉识别模型，本库维护了一份持续自动巡检更新的社区资料索引（仅收录结构化元数据、技术资料卡与原始权重直链，不改动上方客户端 `catalog.json` / `v4/` 下载目录）：

- [社区开源 AI 项目总览（community/INDEX.md）](community/INDEX.md)：按「强化学习模型与训练框架 / 高速 RL 仿真与测评 / 视觉识别模型 / 模型实机推理生态」分类索引，附各项目独立资料卡。
- [结构化机读清单（community/projects.json）](community/projects.json)：包含仓库地址、代码与权重许可、架构路线、最新 Release 及权重链接，供自动化脚本增量比对。
- [云端权重本地一键接入（community/LOCAL_INTEGRATION_GUIDE.md）](community/LOCAL_INTEGRATION_GUIDE.md)：配套 [weights_manifest.json](community/weights_manifest.json) 与零依赖桥接脚本 [local_bridge.py](community/local_bridge.py)，支持一键拉取云端权重、校验官方 SHA-256/MD5、组装 AlphaArk 同构运行目录、校验 ONNX 推理并导出统一本地注册表 `local_registry.json`。

## 来源与使用范围

本项目免费，未经游戏官方或上游项目背书。[AlphaArk](https://github.com/Archettto/alpha-ark) 与 [Stronghold-Protocol](https://github.com/sganggs/Stronghold-Protocol) 的引擎代码遵循各自的 GPL-3.0-or-later 声明。AlphaArk 原模型及评测报告适用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)，未经授权禁止商用。游戏数据及素材权利归原权利人所有。

请保留[上游声明](NOTICE.md)和每个组件的随附文件。各版本的源码、补丁、许可与署名可单独下载 [sources-and-notices.zip](https://github.com/bluenight258/arknights-stronghold-models/releases/download/models-v8.3.5.4-2.8.01-r2/sources-and-notices.zip)，也可获取[对应主程序源码](https://github.com/bluenight258/arknights-stronghold-ai/tree/v8.3.5.4-2.8.01)。
