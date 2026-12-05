---
name: aesthetic-director
description: 全场景视觉审美中枢 Skill（统筹 480+ 去重风格库 + 私有风格沉淀）。当用户需要：①找视频/短片/分镜/AI生图的视觉风格参考（含98部奥斯卡影史光影、100款Lemo纪实/工艺风格、57款名画笔触与解说语法）；②做网页前端/UI/可视化大屏/工具面板时摆脱“AI蓝紫模板味”、套用高审美设计皮肤与Design Tokens；③直接用代码制作MG动效、综艺花字、手绘延时或口播科普视频；④对网页设计、分镜、成片或封面进行专业审美打分挑刺；⑤从喜欢的参考图/视频/网站反向提炼成个人私有风格卡时使用。
---

# 审美总监中枢（Aesthetic Director · 统一 480+ 风格资产台）

底层统一资产中台位于 **`<AESTHETIC_HUB_DIR>`**，聚合去重了五大开源视觉风格库（共 **480 款独立风格** + 271 张专属静帧）及私有第 6 号库 `my-styles/`：
- **`lemo-opuscar` (100 款)**：电影级代码短片、视觉调查、新闻包装、胶片录像、数据地图、传统工艺
- **`mg-styles-15` (15 款)**：商业 MG 动效、9:16 综艺花字、极光毛玻璃、HUD、包豪斯、AI 评审标尺
- **`huashu-art-motion` (66 款)**：名画级笔触配方(57) + 口播解说动画语法(9) + 防塑料感色板 + AI角色入画
- **`anidoodle` (32 款)**：纯代码传统纸媒手绘插画（铅笔水彩、木刻、孔版印刷、蓝图、刺绣、剪纸）
- **`code-animation-prompts` (267 款去重精选)**：98 部奥斯卡影史光影(`O`) + 字效样片(`AG`) + 卡通(`K`) + 中国风(`Z`) + 版式(`H`) + 赛博(`R`)
- **`my-styles` (持续增长)**：用户私有沉淀风格库

> **离线可视化逛展**：用户想“看图选菜”时，直接提示打开 `https://dguan29-lgtm.github.io/aesthetic-hub/`（离线画廊支持按场景筛选与一键导出 4 种格式 Prompt）。

---

## 第一铁律：按需检索，绝不盲载

**严禁一次性读取多个完整风格文档**。必须先用高速检索脚本查索引，再只读选中的 1–2 份源文档：

```powershell
# 1. 查看中台总览统计
python <AESTHETIC_HUB_DIR>\scripts\query_styles.py stats

# 2. 按关键词 + 使用场景检索（domain: video_ai | code_motion | web_ui | character）
python <AESTHETIC_HUB_DIR>\scripts\query_styles.py search 水墨 --domain character
python <AESTHETIC_HUB_DIR>\scripts\query_styles.py search 报纸 --domain web_ui --limit 10
python <AESTHETIC_HUB_DIR>\scripts\query_styles.py list --source lemo-opuscar --limit 20

# 3. 读取选中风格的完整源规范与参考图路径
python <AESTHETIC_HUB_DIR>\scripts\query_styles.py show LEMO-90

# 4. 一键导出对应场景的标准化 Prompt 块（director | web | character | code）
python <AESTHETIC_HUB_DIR>\scripts\query_styles.py export MG-09 --format web
```

---

## 四大核心路由（按用户意图立即分流）

### 路由 1：网页前端 / UI / 面板高审美设计（`web_ui`）
当用户要做落地页、作品集、数据大屏、工具工作台或抱怨页面“很土 / AI 味太重”时：
1. 先阅读 [references/frontend-tokens-guide.md](references/frontend-tokens-guide.md) 锁定 **防 AI 蓝紫铁律** 与 8 套工业级色板；
2. 用 `query_styles.py search <气质> --domain web_ui` 挑选 2–3 个候选风格（如包豪斯 `MG-09`、极光毛玻璃 `MG-12`、HUD `MG-22`、档案看片台 `LEMO-90`、蓝晒蓝图 `ANI-02`、现成版式 `H1–H12`）；
3. 用户未指定时，推荐 2 个方向简述色板+材质+排布差异，或直接选最契合的一套，**提取其真实 Hex 色板、背景纸纹/颗粒/网格、字体层级与克制动效**写进 CSS Tokens，绝不落入深紫渐变+发光卡片套路。

### 路由 2：AI 视频 / 分镜 / 封面 / 人物画风参考（`video_ai` & `character`）
1. 用 `query_styles.py search` 定位风格（经典影史色调优先查 `O` 系列，国风/名画优先查 `huashu` / `Z`，纸媒手工优先查 `anidoodle` / `lemo`）；
2. **对接导演 Skill（`cine-pipeline`）**：运行 `export <id> --format director` 并按 `cine-pipeline/references/style-library.md` 的**五要素契约**展开（60/30/10 真实色名 + 主光源方向性质 + 媒介颗粒材质 + 镜头倾向 + 负向排除），**禁止只写风格名裸词**；
3. **对接人物 Skill（`character-sheet-prompts`）**：运行 `export <id> --format character`；若为非实拍绘画/版画/卡通/水墨/像素风格，**强制触发冲突覆写**：屏蔽“原生毛孔、85mm 棚拍”等写实皮肤词，改为该媒介原生面部线条/笔触语法。

### 路由 3：纯代码动画 / 商业 MG / 科普解说视频（`code_motion`）
按题材精准路由至对应原厂引擎（读取对应 `<AESTHETIC_HUB_DIR>\repos\<repo>\` 下的原厂指南，不自创劣质轮子）：
- **纪录片 / 视觉调查 / 新闻包装 / 胶片录像 / 仪器数据 / 传统工艺** → `repos/lemo-opuscar/`（必读其 `DIRECTOR.md` 与对应 `styles/<slug>/STYLE.md`）
- **名画笔触 / 口播解说（3B1B、Keynote、Vox、财经图表）/ AI角色入画混剪** → `repos/huashu-art-motion/`（必读其 `SKILL.md` 与对应配方）
- **纯手绘纸媒插画 / 逐笔作画延时 / 绘本** → `repos/anidoodle/`（必读其 `plugins/anidoodle/skills/anidoodle/SKILL.md`）
- **商业 MG / 9:16 综艺花字 / 极光玻璃 / HUD / 包豪斯** → `repos/mg-styles-15/`（复用其 `prompts/*.md` 与 `demos/*/`）
- **片头字雨 / 快速版式 / 奥斯卡影调代码复刻** → `repos/code-animation-prompts/`

> **与 `cine-pipeline` 混合制作模式**：AI 视频模型（Seedance/H3）最怕写中文字与画精准图表——遇到片头字卡、人物名牌花字、时间线转场、科普图解、片尾定版时，优先建议采用「剧情 AI 生视频 + 信息层代码动画渲染」混合剪辑流。

### 路由 4：专业审美裁判（Taste Critic） & 私有风格沉淀（My Styles）
- **审片 / 评审网页 / 挑刺封面**：加载 [references/taste-critic-rubric.md](references/taste-critic-rubric.md)，严格按 7 维量表给真实分数（首版默认 5–7 分，不拍马屁），标出致命 AI 味问题并给出带具体数值（色值/px/时长/缓动）的 5–8 条可落地返修项。
- **从参考图/视频/网页提取私有风格**：加载 [references/my-styles-extraction.md](references/my-styles-extraction.md)，反向拆解色板、光影、材质、构图与负向边界，写入 `<AESTHETIC_HUB_DIR>\my-styles\<slug>.json` 并执行 `python <AESTHETIC_HUB_DIR>\scripts\build_hub.py` 刷新索引与画廊。

---

## 跨场景通用反 AI 味底线（红线）

1. **蓝紫禁区**：除非题材本身要求（如赛博朋克、星空），严禁使用蓝紫渐变底（色相 225°–300°、饱和度 ≥ 0.30）、深紫星空底、霓虹青紫发光框、紫色毛玻璃。
2. **一作一套色**：全片或整站只用 3–6 个定死色值（`bg` / `surface` / `ink` / `sub` / `accent` / `accent2`），同一画面/区块的强调色只服务一个视觉焦点。
3. **材质优先于渐变**：要层次感用纸纹、胶片颗粒、细边框、平涂明暗阶梯或真实阴影，不用廉价多色渐变与大面积高斯发光。
4. **多风格组合不堆砌**：需要混搭时严格分配单一职责——**1 个主画风（定色与材质）+ 1 个运动/交互语法（定节奏）+ 1 个版式（定排版）**，禁止把两套风格约束全量机械叠加。
