# Evo Adaptive Layout

**基于 [Evo](https://github.com/Evo-Apex/Evo)（v0.8.6）构建的全页面自适应 UI 校准模块 · for Apex Legends**

本仓库面向冷门画面比例（如 `16:11`、`4:3` 拉伸、非标准缩放）、带黑边画面以及赛季界面微偏移场景，为开源战绩记录器 **Evo** 打造了一套覆盖**大厅、对局 HUD（赛后离线拟合）、战绩总结页（含左右队友）、经验值页、开箱选择页与组合包奖励页**的自适应 UI 校准系统，支持**首局无感自动校准 + OpenCV 区域持久化复用 + 分辨率变更自动重校准 + 手动 SVG 画布微调**。

> 本仓库保留完整可运行的 Evo `0.8.6` 客户端源码以便直接克隆启动与验证；核心模块 **0 新增第三方依赖**、**0 修改官方 `config/*.json` 规则与 `PRIVACY.md`**。纯净的上游 PR 兼容多提交功能分支保留在 [`feat/ui-calibration`](https://github.com/weeplies/evo-adaptive-layout/tree/feat/ui-calibration)。

---

## 最新更新内容（基于 Evo v0.8.6 全面升级与实机 6 页闭环）

1. **底座同步升级至官方 Evo `v0.8.6`**：完整合入上游 `0.8.6` 全部更新（含已合入主线的开箱计数器、手柄 `Ⓐ` 键识别、小艾同学语音包、日志导出、录像筛选导出与组队大厅清理）。
2. **全 6 类游戏页面自动适配闭环**：
   - **大厅（`lobby`）**：自动拟合段位栏、徽章与玩家名并输出全局真实宽高比与去黑边几何，桥接开局横幅、淘汰画面、观战与冠军横幅识别；
   - **对局界面（`hud`）**：严守 Evo 轻量化原则——**对局中 0.3s 循环严格 0 OCR、0 写盘**，仅在内存中留存最多 3 张间隔存活帧与 1 张最后存活帧（自动跳过观战与倒地画面），赛后离线拟合 14 项 HUD 区域并**立即用新生成的本机配置重读首局末帧补录战绩**；
   - **战绩总结页（`summary`）**：自动定位本人中间卡片、右上角名次/总击杀、顶部横幅与玩家名，并自动派生左右两名队友共 14 项区域；
   - **经验值页（`xp`）**：等待动画静止且明细合计核对一致后自动校准并保存，精准拒绝未播完动画帧；
   - **开箱页与组合包奖励页（`pack` / `pack_reward`）**：覆盖开箱选择页、单包奖励页与批量多包奖励页（标题、5 列奖励格子、奖励货币、选中物品、神话奖励区）。
3. **非官方比例自动隔离与双段提示音引导**：
   - 检测到未内置的画面比例（如 `3142×2160` 拉伸到 `3840×2160` 的 `16:11`）时，自动将本机不匹配的旧配置置为不适用（不删盘），引导打 1 把排位自动完成全页面适配；
   - 赛后核心页面完成且开箱待校准时播放提示音引导前往组合包页；全部就绪后播放完成提示音。
4. **实机 4K 16:11 关键缺陷修复**：
   - **P0 防崩溃**：已保存标题框回读前过滤空、过矮（`< 4 px`）及极端宽扁白条，`LineReader._recognize` 拦住 RapidOCR 短边归零情形并局部兜底 `ResizeImgError`，杜绝单帧噪点拖垮采集进程；
   - **P1 奖励货币双阈值配对**：新增 `read_reward_currency`，同阈值优先、跨阈值按上下及横向位置配对偏暗灰字标题「奖励货币」与亮白数字，解决 1080p/4K 批量奖励页货币读空问题；
   - **P2 状态与日志透明化**：识别校准中心顶部 6 页状态卡与实时比例标签沿用 Evo 原生深浅双主题，区分「单包已校准」与缺失项提示（如 `缺：奖励货币`），日志写明新增与缺失字段。

---

## 各游戏页面自适应校准支持状态

| 游戏页面 | 自适应校准状态 | 当前说明 |
| --- | --- | --- |
| **战绩总结页（本人 + 左右队友）** | **✅ 已实现并实机通过** | 覆盖画面检测、本人 10 项区域与左右队友 14 项自动派生区域，支持首局自动校准与画布微调 |
| **大厅（`lobby`）** | **✅ 已实现并实机通过** | 排位大厅自动校准段位、分数、徽章与玩家名，同步建立全局几何供开局/淘汰/冠军复用 |
| **对局界面（`hud`）** | **✅ 已实现并实机通过** | 对局中仅内存留帧（0 OCR），赛后离线拟合 14 项 HUD 区域并重读末帧补录首局战绩；自动拦截观战/倒地 |
| **经验值页（`xp`）** | **✅ 已实现并实机通过** | 动画静止且三项合计核对一致后校准保存，拒绝中间动画帧 |
| **开箱页（`pack`）** | **✅ 已实现并实机通过** | 自动定位标题、开启按钮与组合包类型，快路径复用于后续开箱 |
| **组合包奖励页（`pack_reward`）** | **✅ 已实现并实机通过** | 单包锚点与批量 5 项（标题、5 列格子、双阈值奖励货币、选中物品、神话文字区）均支持自动与手动校准 |
| **通用区域试读（`custom`）** | **✅ 已实现** | 校准中心内任意框选区域离线 OCR 试读 |

---

## 实机与素材池验证汇总（纯文字脱敏，不含私人信息）

1. **真机 4K 拉伸 `16:11` 实战闭环（`3840×2160` 显示器，Apex 全屏 `3142×2160` 拉伸）**：
   - 自动检测非官方 `16:11` 比例，一局排位赛内自动完成 **大厅 → 开局 → 对局 HUD（赛后离线拟合 + 末帧补录）→ 总结页（含队友）→ 经验值页**，大厅总分对账 `+63` 严丝合缝，对局中 CPU 平均仅 5–7% 核、0 OCR；
   - 进入组合包页完成单开 `1 × 稀有` 与批量 `2 × 稀有`，两条记录全部自动确认，校准中心 **6 页卡片全部点亮「已校准」**。
2. **多页面 795 张真实截图评测**（跨 16 种分辨率/比例桶，含 `16:11`）：
   - 批量奖励页 `4/4`、非零开箱页 `5/5`、零包开箱页 `2/2`、大厅 `3/3`、静止经验值页 `4/4`、未播完动画经验值页拒绝 `8/8`、对局 HUD 赛后缓存 `16/16（100%）`、观战帧拦截 `6/6`，对局中 `0` 次 OCR 调用。
3. **941 张 `16:11` 总结页素材池双盲互审**（见 `docs/reports/16x11/` 4 份完整脱敏报告）：
   - 留出集认页率 `82/82（100%）`、可见数值准确项 `770/770（100%）`、854 张非总结页反例 `0/854` 误接受。

---

## 核心目录结构

```text
code/
├── ui_calibration/
│   ├── models.py / geometry.py / profile_store.py / resolver.py / validator.py / state.py
│   ├── anchors.py / auto_calibrate.py / migration.py / teammates_roi.py
│   ├── page_calibrate.py / page_validator.py / lobby_calibrate.py / xp_calibrate.py / hud_calibrate.py
│   ├── pack_calibrate.py / live_auto.py / worker.py
├── pack_rewards.py         # 批量奖励页 5 列格子、双阈值奖励货币与选中物品定位
├── panel_ui_calibration.py # 识别校准中心与自动校准状态 Flask 路由
└── (轻量接入) evo_app.py / live_collect.py / screens.py / lobby.py / summary_page.py / teammates.py / player_name.py / xp_page.py / hud.py / legends.py / in_match.py / ocr.py / pack_*.py / panel_*.py

panel/
├── templates/tools_ui_calibration.html + _calibration_notices.html
└── static/ui_calibration.{css,js} + ui_calibration_math.js + calibration_notices.js

docs/reports/16x11/
├── eval_16x11_cross_review_summary.md
├── agy_eval_16x11_report.md
├── codex_eval_16x11_report.md
└── codex_review_of_agy_16x11.md

tests/
└── test_ui_calibration_{geometry,profiles,summary,panel,anchors,migration,eval,lobby,xp,hud,live_auto}.py
```

---

## 快速开始与本地测试

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe code/evo_app.py
```

运行 20 组核心回归与单元套件（无需本机私有 `captures/` 截图；依赖私有截图的子项按设计跳过）：

```powershell
.\.venv\Scripts\python.exe tests/test_ui_calibration_geometry.py
.\.venv\Scripts\python.exe tests/test_ui_calibration_profiles.py
.\.venv\Scripts\python.exe tests/test_ui_calibration_summary.py
.\.venv\Scripts\python.exe tests/test_ui_calibration_anchors.py
.\.venv\Scripts\python.exe tests/test_ui_calibration_migration.py
.\.venv\Scripts\python.exe tests/test_ui_calibration_eval.py
.\.venv\Scripts\python.exe tests/test_ui_calibration_lobby.py
.\.venv\Scripts\python.exe tests/test_ui_calibration_xp.py
.\.venv\Scripts\python.exe tests/test_ui_calibration_hud.py
.\.venv\Scripts\python.exe tests/test_ui_calibration_live_auto.py
.\.venv\Scripts\python.exe tests/test_ui_calibration_panel.py
.\.venv\Scripts\python.exe tests/test_pack_counter.py
.\.venv\Scripts\python.exe tests/test_pack_vision.py
.\.venv\Scripts\python.exe tests/test_pack_panel.py
.\.venv\Scripts\python.exe tests/test_live_collect.py
.\.venv\Scripts\python.exe tests/test_teammates.py
.\.venv\Scripts\python.exe tests/test_side.py
.\.venv\Scripts\python.exe tests/test_light.py
```

---

## 本项目使用的开源项目

本模块**零新增第三方依赖**，完全复用上游 Evo `0.8.6` 现有依赖栈；前端校准画布与状态提示全部采用原生 HTML / CSS / SVG / JavaScript 实现。

| 项目 | 许可证 | 用途 |
| --- | --- | --- |
| **[Evo-Apex/Evo](https://github.com/Evo-Apex/Evo)**（v0.8.6） | GNU AGPL-3.0 | 上游开源战绩记录器主工程 |
| **[OpenCV (`opencv-python-headless`)](https://github.com/opencv/opencv-python)** | Apache-2.0 | 图像裁剪、黑边检测、边缘格子与多尺度模板匹配 |
| **[NumPy](https://github.com/numpy/numpy)** | BSD-3-Clause | 图像矩阵运算与坐标变换 |
| **[RapidOCR](https://github.com/RapidAI/RapidOCR)** + **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)** | Apache-2.0 | 本地离线简中 / 繁中 / 英文文字检测与识别 |
| **[ONNX Runtime](https://github.com/microsoft/onnxruntime)** | MIT | RapidOCR 底层单线程离线推理引擎 |
| **[Flask](https://github.com/pallets/flask)** / **[Werkzeug](https://github.com/pallets/werkzeug)** | BSD-3-Clause | 识别校准中心本地 Web 面板与 API 路由 |
