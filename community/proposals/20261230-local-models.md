# 本地模型入库提案（2026-12-30）

本提案来自 `D:\tools\arknights-stronghold-ai\stronghold_maa\models` 的全量模型盘点（共 16 个模型目录，模型目录复制自 `V0.8.38 FullExperience` 便携版）。按 [README](../README.md) 的发布约定，本 PR **只提交模型说明、来源、许可状态、输入输出协议与本地校验结果，不提交权重、检查点、动态库或本地数据库**。

## 盘点结论

| 分类 | 模型目录 | 处理方式 |
|---|---|---|
| 已收录到 `v5/catalog.json`（R4，10 个） | `alphaark`、`alphaark_stable`、`alphaark_bloodwolf`、`unified_metav3`、`alphaark_carry_v2`、`alphaark_carry_v23`、`alphaark_rain_hs5`、`alphaark_carry_v4_amiya`、`alphaark_carry_v4_bonus`、`metav3_split_d2` | 无需重复提交 |
| 已收录到 `community/weights_manifest.json` 与 `community/runners_manifest.json`（3 个） | `alphaark_cond_v031`、`siracusa_v23`、`victoria_v1` | 无需重复提交 |
| 本提案待维护者确认（3 组） | `uabq_gf_split`、`solo20`、`vision_ai` | 见下文 |

---

## 1. `uabq_gf_split` — UABQ-GF 物理分离双网（可指挥偏好 · 零教师）

### 基本信息

- **模型 ID**：`uabq_gf_split`
- **本地目录**：`stronghold_maa/models/uabq_gf_split/`
- **规模**：32 个文件，45,053,952 字节（约 43.0 MiB）
- **来源**：随 2026-12-30 本地完整版便携包分发；`manifest.json` 记录：
  - `arch`: `UABQ-GF-PlanB-SplitSteerable-Econ+Place`
  - `commit`: `7fe74d65d6de1d714be5e34b2bdf54d84c04758b`（AlphaArk 基线提交）
  - `weights_release`: `opt1_mt90_cond4840 + place_milestone_33_it3515`
  - `layer_cap`: `999`
- **配套运行时**：便携包内 `stronghold_maa/agent/uabq_gf_runtime.py`（调用 `stronghold_rl_ai/uabq_gf/` 的 NumPy 推理实现与 `uabq_gf_bridge.exe` 桥接进程）；当前 `arknights-stronghold-ai` main 源码未引用该模型。
- **作者/贡献者**：@17396743（幻雨之秋，随包署名）。
- **许可状态**：模型目录内**未附带 LICENSE / NOTICE**；AlphaArk 与游戏数据受各自上游声明约束。**需作者确认最终权重许可后再上传 Release**；运行时若含衍生代码需同步完成受信任引擎审查。
- **公开来源/Release URL**：暂无。

### 输入输出协议

- **经济网** `uabq_gf_econ.npz` + `uabq_gf_econ.json`：`d_model=192`、`n_layers=4`、`n_heads=6`、`ffn_dim=768`、`vocab_size=684`、`n_cand_types=16`、`cand_dyn_dim=92`、`num_channels=28`、`n_safety_profiles=3`。
- **摆位网** `uabq_gf_place.npz` + `uabq_gf_place.json`：`Grid2DWithFacing`，`unit_feat_dim=64`、`unit_vocab_size=512`、`cell_feat_dim=16`、`max_cells=64`、`n_facings=4`、`combat_item_feat_dim=24`。
- **桥接**：`uabq_gf_bridge.exe` 负责游戏状态组装、合法候选枚举与 Token 特征化；经济/摆位决策由纯 NumPy 引擎读取两个 `.npz` 执行；摆位单次前向返回多条合法方案供工作台战斗预演重排。
- **数据表**：`tables_v3_1_1.json`、`diy_v3_1_1.json`、`data/*.json` 与 `training/econ/versions/v3_1_1/*` 随包分发。

### 本地校验与测试结果

- `manifest.json` 中 31 个文件 SHA-256 与本地文件逐个比对：**31/31 匹配，0 缺失、0 多余**（`manifest.json` 自身除外）。
- 随附便携版记录：`离线自检.bat --no-pause` 退出码 0（8 个登记模型包 / 可选配置 11 个）。
- 本次未做完整对局强度评测；如维护者同意入库，建议补齐标准 300 局模拟评测与运行器预检后再发 Release。

### 核心文件 SHA-256

| 文件 | 字节 | SHA-256 |
|---|---:|---|
| `uabq_gf_bridge.exe` | 14,743,552 | `1759313b959bbf0d28437cfa1ad52314157e88f8721c03fe05452b096b8ad186` |
| `uabq_gf_econ.npz` | 11,259,112 | `5a3e44e158d9aadc3fdc456cc72d0ae6cd0edbb46e492a4fbbb7513cd9df7f28` |
| `uabq_gf_place.npz` | 8,485,298 | `f2ff584742249040c23ff04db6c37dfead7c8cd3faac1a481c5e144e4e741ea3` |
| `uabq_gf_econ.json` | 682 | `442a4167971e70910d5beac24368e2cb5c1ff33637d514554ab9adf70b319714` |
| `uabq_gf_place.json` | 598 | `6266fc29a64ee8f3d7b7948a6ffa6ec7d037905e0e738244bfde09c9474246f8` |
| `manifest.json` | 3,271 | `e6b362ffff24e89a63de1c0186387811b2d7f9e3327834937cdd91039deac996` |

<details>
<summary>展开 32 个文件的完整 SHA-256 清单</summary>

| 文件 | 字节 | SHA-256 |
|---|---:|---|
| `data/backups.json` | 1,617,441 | `5ff44ba3e6c16c180d8cbebfa8df563a3b88395750131ca8273b64d62a4f5c25` |
| `data/bands.json` | 121,407 | `533e175f506f088edf7bd250174b181cc5584dcc4fb85214deadb3b1501c7e98` |
| `data/bonds.json` | 106,037 | `706ead12644efdccc0a84bc804891a172f3529a4f431895920a18186e9b0659b` |
| `data/bosses.json` | 55,634 | `de7fcc46666ba37fcb82b3e895cad66924bef4764cd553867e26c01755024f59` |
| `data/chess.json` | 2,167,769 | `f776c37b16ee541e15f9ea45d10d0101d014e246e00ebf7e0500e516ccafd466` |
| `data/choices.json` | 146,649 | `3a8c16f55540ca17134e733e6e37a7f8faecf06dd1652d7dd19780d6ca57f9dc` |
| `data/config.json` | 178,331 | `0d2ff8162edd75549307971b5eca4fb8a869a8b6e82bf4d0c294e48cef0fd508` |
| `data/effects.json` | 355,786 | `ec21491448a8f5857e5c7bb60ae0cfe4b5e6b77181bad3f5a4d1a34d3d210102` |
| `data/enemies.json` | 578,944 | `326a4b0406a35afac0f02db806f6bc2eb058c319f59b06ad27a70752bf164dcd` |
| `data/factions.json` | 33,744 | `4078ff1a5d0e3460bd5ba36d1aae3074950773e60be5812fae55277f22ac5645` |
| `data/garrisons.json` | 226,429 | `d5fd7bc0fa506141444617cafbeb80dc25b805f378f04351d667ca070860227f` |
| `data/items.json` | 152,204 | `eeffb455924f2972d30501b86fe99e66d48036c72f8e29746f3660c43991e9ad` |
| `data/stages.json` | 260,958 | `9d4e6135d392155dd3d95594e7f9e6a424a001583b833561b27f6ad24c147435` |
| `data/tokens.json` | 256,866 | `35c2d6e36c5b5dd98a755e99db10ed84db21a292eac29da7cce04c8aeee035fa` |
| `data/tuning.json` | 621 | `931253292844e51327e5273197dc03fb425bc966b65cb496f1f55f26832da3fd` |
| `data/waves.json` | 360,178 | `729a67324b302a4ae83ee0ccf495d390f89b8f3c762b465091dfa381c03a0794` |
| `diy_v3_1_1.json` | 41,414 | `727a91dc1b89483cb5713f3338346f2c0af72cd47848bf861f60f8cb0bd3049c` |
| `tables_v3_1_1.json` | 76,460 | `036d2e2ea17a72a6e736a7f4c5fb995cdf5d7d3d569fb053c0174c588ac5abcf` |
| `training/econ/versions/v3_1_1/cycle_dps2.json` | 955,097 | `b76fa6364b5332274355510998608b74a150ab8c796052e214324113a71e0e80` |
| `training/econ/versions/v3_1_1/full/vocab.json` | 56,484 | `ce87e41ddfaeb39729cf972c4d293b4b73d4248c85b316d6c35b4fade92a0b16` |
| `training/econ/versions/v3_1_1/loadout.json` | 819 | `d8d3dda0defd87616d34131576fa15e1fa5ac2a719ed73611bb35dae2efb7f89` |
| `training/econ/versions/v3_1_1/map.json` | 52,834 | `b6e8d3d77d892f64ba21e8766c5667330a78bca826d9761acf63da554c2502c4` |
| `training/econ/versions/v3_1_1/rates.json` | 19,324 | `265d855e0767b422ccf273552aa5092b2d81e0c3fbd28821bf00eb5161175fab` |
| `training/econ/versions/v3_1_1/rates_skillref.json` | 1,177 | `ddefdfea337baefb02b18e5d05308c0a70c960f52a2beadfce5d904d3bf7c63c` |
| `training/econ/versions/v3_1_1/rates_user.json` | 358 | `19aca24b068396b3be5b3cf8bd6702a88fe4cc12b7e9f35bab2d4561ae1e43c2` |
| `training/econ/versions/v3_1_1/zones.json` | 2,738,474 | `8b95a1a9f0f460ef738da60925dfb42deedb7a5fae48b56dbdb5f6702c81e637` |
| `uabq_gf_bridge.exe` | 14,743,552 | `1759313b959bbf0d28437cfa1ad52314157e88f8721c03fe05452b096b8ad186` |
| `uabq_gf_econ.json` | 682 | `442a4167971e70910d5beac24368e2cb5c1ff33637d514554ab9adf70b319714` |
| `uabq_gf_econ.npz` | 11,259,112 | `5a3e44e158d9aadc3fdc456cc72d0ae6cd0edbb46e492a4fbbb7513cd9df7f28` |
| `uabq_gf_place.json` | 598 | `6266fc29a64ee8f3d7b7948a6ffa6ec7d037905e0e738244bfde09c9474246f8` |
| `uabq_gf_place.npz` | 8,485,298 | `f2ff584742249040c23ff04db6c37dfead7c8cd3faac1a481c5e144e4e741ea3` |
| `manifest.json` | 3,271 | `e6b362ffff24e89a63de1c0186387811b2d7f9e3327834937cdd91039deac996` |

</details>

---

## 2. `solo20` — Solo20 七盟约单人规程 20 ONNX 决策权重

### 基本信息

- **本地目录**：`stronghold_maa/models/solo20/`
- **规模**：44 个文件，125,954,973 字节（约 120.1 MiB），含 7 份 ONNX 权重与 `arkharness-0.7.0/` 运行时数据。
- **来源**：`ArkStrongholdRL/ArkHarness` v0.7.0（[models/README.md](https://github.com/ArkStrongholdRL/ArkHarness/blob/main/models/README.md)）；该仓库已在社区索引中（`arkstrongholdrl--arkharness`）。源码版不随仓库提交 ONNX 权重，发行包内置这 7 份文件。
- **作者/贡献者**：ArkStrongholdRL/ArkHarness；本地为便携包复制件。
- **许可**：ArkHarness README 说明权重仅供非商业使用，叙拉古权重蒸馏自 `JayziLi/siracusa-ai` V23（CC BY-NC 4.0）；运行时为 GPL-3.0（见 `arkharness-0.7.0/LICENSE`、`NOTICE` 与随附 `arkguardrl_core` 许可证）。本地目录不包含单独的权重许可证文件。
- **当前上游状态**：已作为 ArkHarness 项目的一部分被社区索引覆盖；未进入 `v5/catalog.json`，也未进入 `community/weights_manifest.json`。

### 输入输出协议（onnxruntime 1.32 CPU 实测）

- **输入**：`ti` int64 `[n, 17]`，`tf` float32 `[n, 32]`，`ct/cy/ca/cb/ci` int64 `[k]`，`cd` float32 `[k, 92]`，`ptr` int64 `[k, 2]`，`core` int64 标量。
- **输出**：`logits` float32 `[k]`，`value` float32 标量。
- **推理方式**：7 个盟约各一份 ONNX（叙拉古 / 炎 / 乌萨斯 / 谢拉格 / 维多利亚 / 萨尔贡 / 莱塔尼亚）；输入张量由 `ArkGuardRL-Core` 构造，摆位与交易复核沿用现有 AlphaArk 路径；用于单人规程 20。

### 本地校验与测试结果

- 7 份 ONNX 均通过 onnxruntime CPUExecutionProvider 加载并完成单条 dummy 推理（输出 `logits [1]` 与标量 `value`，无异常）。
- 随附便携版记录：`离线自检.bat --no-pause` 退出码 0。

### 7 份 ONNX 权重 SHA-256

| 文件 | 字节 | 主盟约 | SHA-256 |
|---|---:|---|---|
| `solo20-siracusa.onnx` | 9,415,154 | 叙拉古 | `621ccbf107902b6ae94a3cb04d1f1b963463cba0b558c4eb1116fec4ce004a5f` |
| `solo20-yan.onnx` | 9,415,149 | 炎 | `2b059a4685147674caf42e04c13e1d2d0e5b8a3db858068d927043f7f5f92f8f` |
| `solo20-ursus.onnx` | 9,415,151 | 乌萨斯 | `1ddce7b4142bf084eac07876b35140bd84ba7925cbacb723ca5409c1af885326` |
| `solo20-kjerag.onnx` | 9,415,152 | 谢拉格 | `99b4f12ee4ba6df1c07d083d2e3756796c21d9ea87ef09453a010954bc3b9e4d` |
| `solo20-victoria.onnx` | 9,415,154 | 维多利亚 | `7ef8cfc38d01d532a6f687f37f19f3c5528b0e8e4595fc8658cf4e4b9a875204` |
| `solo20-sargon.onnx` | 9,415,152 | 萨尔贡 | `750bba2f84fd6f50befdf42390c82e18f086cf85fe5282e9cfd779d37038ff2e` |
| `solo20-lethania.onnx` | 9,415,154 | 莱塔尼亚 | `52ed5b4dbbcb9331b25ebc81c5c0db447e42e0b7e122c1f155dbe24625aba5d3` |

`arkharness-0.7.0/` 含本地 `_act3.pyd` 等原生文件，按仓库规则不提交；如需主库收录，应放入 Release 并完成受信任引擎审查。

---

## 3. `vision_ai` — 实机视觉识别与轻量数字 OCR ONNX 辅助模型

### 基本信息

- **本地目录**：`stronghold_maa/models/vision_ai/`
- **规模**：9 个文件，19,079,619 字节（约 18.2 MiB）。
- **来源**：
  - `shop_faces.onnx` / `labels.json`：`ArkStrongholdRL/ArkHarness-ShopRecognition`（ModelScope `HarcoChen/ArkHarness-ShopRecognition`，203 类）；**已收录**于 `community/weights_manifest.json` 的 `arkharness_shop_recognition_onnx`。
  - `field_model.onnx` / `field_meta.json`：ModelScope `HarcoChen/ark-field`，固定 commit `7f2af5fe60da7eeed6d2871e650d5d9d5ed151b5`（175 类 + 朝向 + 12 项属性）。
  - `item_model.onnx` / `item_meta.json` / `item_gold.onnx`：ModelScope 装备识别模型，固定 commit `96fd67d3824d16eabc7381fe70f767b2c5c4c837`（71 类、6 阶级、金色判定 2 类）。
  - `digits/rec.onnx` / `digits/keys.txt`：轻量数字 CTC OCR（12 字符词表）；来源为便携版 `agent/vision_ai.py` 随附资源。
- **许可**：本地未附 LICENSE；`shop_faces` 上游在社区索引标注 Apache-2.0（README/ModelScope），其余以 ModelScope / 上游仓库声明为准；本提案不替代上游许可，建议只维护来源链接与哈希，不在本仓库镜像权重。

### 输入输出协议（onnxruntime 1.32 CPU 实测）

| 文件 | 输入形状 | 输出形状 |
|---|---|---|
| `shop_faces.onnx` | `rgb` float32 `[1, 3, 104, 108]` | `logits` float32 `[1, 203]` |
| `field_model.onnx` | `x` float32 `[n, 3, 96, 54]` | `cls [n, 175]`、`dr [n, 4]`、`tr [n, 12]` |
| `item_model.onnx` | `x` float32 `[n, 3, 64, 64]` | `cls [n, 71]`、`tr [n, 6]` |
| `item_gold.onnx` | `x` float32 `[n, 3, 64, 64]` | `gold [n, 2]` |
| `digits/rec.onnx` | `x` float32 `[N, 3, 48, width]` | `scores [N, time, 12]` |

### 本地校验与测试结果

- 7 个带固定校验值的文件与便携版 `agent/vision_ai.py` 中的 SHA-256 常量逐项一致（含 `shop_faces`、`field`、`item` 三组）。
- 5 个 ONNX 均通过 onnxruntime CPU 加载并完成 dummy 推理（`n=1`、`width=64`），输出形状符合上表，输出无 NaN。

### 文件 SHA-256

| 文件 | 字节 | SHA-256 |
|---|---:|---|
| `shop_faces.onnx` | 994,755 | `45bc0121d07fefac7539ad521c3106f7ed1cd0c9e64814f45af6b21d8a960515` |
| `labels.json` | 4,711 | `bef54f95a54892bec2bac3338a0b4ea8386ac078f7dc4140dca46c488c740900` |
| `field_model.onnx` | 7,101,947 | `9fef1421bf3057cfa6ea1dd49b4e236597a9b6e1e6563c7a075273d4dd622f43` |
| `field_meta.json` | 3,869 | `08e1fb2b3bbeafe1ff32fa19b3e06063ad503ba530cfb582aab6db9d91b1985f` |
| `item_model.onnx` | 9,620,009 | `f324913be2e6c3d3d542e6c71633ace085cdee0d9cf0ce1ff03826714356df9c` |
| `item_meta.json` | 11,470 | `26b1f23fe87df90b0eb6e112c426319f3cae8d0f94e118355a73669b0b4f94d5` |
| `item_gold.onnx` | 865,109 | `af8161e7a878ad05eb43b106013c83118099c434e7edb34a4dba90ce22d25a91` |
| `digits/rec.onnx` | 477,719 | `10ad9319db437f907e3d0ca7f71d69d080494e9a489e070746586aeb04c66a27` |
| `digits/keys.txt` | 30 | `b768bad424625b5d3d87c54db6affac82f08f499a872f9f8beee8b7eaeffd67e` |

---

## 请求维护者确认

1. **`uabq_gf_split`**：是否接受入主库；如接受，请确认权重许可并允许在 `arknights-stronghold-models` Release 托管组件包，同时由主程序审查 `uabq_gf_bridge.exe` / 适配器。作者可提供带 `SHA256SUMS` 的 Release ZIP。
2. **`solo20`**：是否维持仅由社区项目 `arkstrongholdrl--arkharness` 覆盖，或需要额外收录到 `community/weights_manifest.json` / 独立 Release。注意权重仅限非商业使用且运行时含原生 `.pyd`。
3. **`vision_ai`**：`shop_faces` 已在 `weights_manifest.json`；是否将 `ark-field` 与装备识别两组 ModelScope 权重补充进社区清单 / 索引，或仅作为应用内置辅助资源记录。

本 PR 不修改 `catalog.json`、`v4/`、`v5/`、`SHA256SUMS` 与 `release.json`。