<div align="center">

<img src="favicon.svg" width="64" height="64" alt="Aesthetic Hub Icon" />

# Aesthetic Hub · 统一视觉审美画廊与选品工作台

**聚合去重五大顶级开源代码动画与视觉风格库，共 479 款独立视觉风格，一站式服务 AI 视频、网页前端 UI、人物设定与代码动画。**

👉 **[立即在线打开画廊（GitHub Pages）](https://dguan29-lgtm.github.io/aesthetic-hub/)**

</div>

---

## 这是什么？

**Aesthetic Hub** 是一个**纯静态、零依赖、可离线/在线双用**的视觉审美策展画廊与 Prompt 选品工作台。它对五个广受欢迎的开源视觉/代码动画风格库进行了**去重编目**（自动去除下游收录中与上游母库重复的 74 条摘要，保留源头完整信息），并补充了**真实色板提取、多维场景标签与四合一 Prompt 导出能力**。

### 核心能力

- **479 款独立视觉风格**（含 271 张专属静帧缩略图 + 无图自动生成实体色卡标本封面）：
  - **Lemo-Opuscar（99 款）**：电影级纪实包装、视觉调查、胶片录像、传统工艺、仪器数据
  - **MG-Styles-15（15 款）**：商业 MG 动效、9:16 综艺花字、极光毛玻璃、HUD、包豪斯
  - **花叔艺术动画 huashu-art-motion（66 款）**：名画级艺术笔触配方 + 9 种口播解说动画语法
  - **Anidoodle（32 款）**：纯代码传统纸媒手绘插画（水彩、蓝晒、木刻、孔版印刷、刺绣、剪纸等）
  - **Code-Animation-Prompts 去重独有精选（267 款）**：98 部奥斯卡影史光影、文字代码样片、中国风、卡通、现成版式与赛博参考
- **按四大真实创作场景精准筛选**：
  - 🎬 **AI 视频 / 分镜参考**（Seedance / MiniMax H3 / 可灵等）
  - 💻 **网页前端 UI / 面板审美**（反“AI 蓝紫渐变模板味”，提取真实 Hex 色板与材质技法）
  - 👤 **人物画风设定**（内置非写实风格冲突覆写规则，防止“油画衣服配网红写实脸”）
  - ⚡ **代码动画 / MG 动效**（直达原厂规范与引擎仓库）
- **四合一 Prompt 一键导出**：点击任意风格卡片即可一键复制导演五要素 YAML、前端 Design Spec、人物渲染风格锚点或代码动画指令。
- **风格混搭组合篮**：支持挑选最多 3 个风格，自动按「主画风（色+材质）+ 运动/叙事节奏 + 版式/排版」分配单一职责，避免风格打架。
- **双主题切换 + 本地收藏**：支持「暗房胶片黑」与「纸本编辑」双主题切换，星标收藏保存在本地浏览器 `localStorage`。

---

## 附赠：全场景审美中枢 Agent Skill

本仓库的 [`skill/aesthetic-director/`](skill/aesthetic-director/) 目录附带了一套可直接安装的通用 Agent Skill（支持 Claude Code / Codex / WorkBuddy / Antigravity 等兼容 `SKILL.md` 的智能体），内置：
- 四大场景按需路由逻辑；
- 8 套防塑料感工业级网页色板与 10 套前端皮肤配方（[`frontend-tokens-guide.md`](skill/aesthetic-director/references/frontend-tokens-guide.md)）；
- 7 维严苛审美裁判尺（[`taste-critic-rubric.md`](skill/aesthetic-director/references/taste-critic-rubric.md)）；
- 从参考图/视频/网站反向提炼私有风格卡的沉淀指南（[`my-styles-extraction.md`](skill/aesthetic-director/references/my-styles-extraction.md)）。

---

## 本地使用

无需安装任何依赖，克隆后直接双击 `index.html` 即可在浏览器离线运行：

```bash
git clone https://github.com/dguan29-lgtm/aesthetic-hub.git
# 双击打开 aesthetic-hub/index.html
```

---

## 致谢与许可声明（重要）

本项目仅对前端画廊界面、索引编目与 Prompt 导出工具代码采用 MIT 许可证开源。画廊中展示的所有风格元数据、预览缩略图与上游规范链接均**完整归属原作者及其原始开源许可**，详见 [CREDITS.md](CREDITS.md)：

| 上游项目 | 作者 / 团队 | 许可 |
|---|---|---|
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | LemoLab | MIT |
| [mg-styles-15](https://github.com/vincentwei1021/mg-styles-15) | Vincentwei1021 | MIT |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 花叔 (alchaincyf) | MIT |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | alexgreensh | Apache-2.0 |
| [code-animation-prompts](https://github.com/XiaoyeCodes/code-animation-prompts) | XiaoyeCodes / 原素材整理：B站 俯仰观照 | 免费使用与免费分享（禁止包装收费出售） |

> **免费分享约定**：本项目完全免费开源分享，严禁将本项目或所收录的第三方风格提示词素材包装成课程、付费 Skill 或收费合集出售。
