# 私有风格提炼工作流（My Styles Extraction · 第 6 号库）

> 吸收自 `lemo-opuscar/MY-STYLES.md` 与 `huashu-art-motion/15-跨场景风格提炼.md`。
> 当用户发来一张喜欢的截图、电影剧照、海报、爆款视频片段或绝美网页，说“帮我把这种风格存进我的审美库”时执行本流程。

---

## 第一步：五维解剖（绝不用空洞形容词）

禁止写“高级、唯美、赛博感、电影感”等废话，必须提炼出可复现的物理/视觉参数：

1. **色板 60 / 30 / 10（给具体 Hex + 真实色名）**：
   - 背景底色 `bg`、表面色 `surface`、主墨色 `ink`、1–2 个强调色 `accent`；
   - 明确指出其**克制边界**（哪些色绝对没出现）。
2. **光影与影调逻辑**：
   - 主光源方向与性质（硬顶光 / 漫射阴天 / 钨丝侧逆光 / 扁平无阴影）；
   - 对比度区间（高调过曝 / 低调暗房 / 压灰中调）。
3. **媒介与表面肌理**：
   - 底层载体是什么？（新闻纸、粗纹水彩纸、35mm 银盐颗粒、CRT 荧光屏、哑光搪胶、平涂矢量）；
   - 边缘与笔触特征（粗黑等宽轮廓 / 干笔飞白 / 刀刻阴线 / 零描边色块）。
4. **构图、排版与镜头习惯**：
   - 画面留白比例、透视习惯（一点透视 / 2:1 等距 / 扁平正交 / 浅景深特写）；
   - 若含文字，提炼字体家族与版式节奏。
5. **负向边界（最怕跑偏成什么）**：
   - 列出 3 条一旦出现就会毁掉该风格的禁忌元素。

---

## 第二步：落盘写入第 6 号库并自动刷新画廊

1. 将参考截图（若有）保存到 `D:\Aesthetic-Hub\my-styles\images\<slug>.jpg`；
2. 在 `D:\Aesthetic-Hub\my-styles\<slug>.json` 写入标准 JSON（结构参照 `D:\Aesthetic-Hub\my-styles\_template.json`）：
   - `id`: `"MY-<slug>"`
   - `code`: `"MY-<两位序号>"`
   - `name_cn` / `name_en` / `category` / `summary` / `fit`
   - `tags` / `domains`（从 `video_ai`、`code_motion`、`web_ui`、`character` 中选填）
   - `colors`: 提炼出的 3–5 个准确 Hex 色值
   - `image`: `"my-styles/images/<slug>.jpg"`（无图则空串）
   - `prompt_snippet`: 完整的五要素浓缩转写句（可直接作为导演基座与前端提示词）
3. 执行构建命令自动并入总索引与离线画廊网页：

```powershell
python D:\Aesthetic-Hub\scripts\build_hub.py
```

4. 验证新风格可被 `query_styles.py search <名称>` 正确检索，并汇报给用户可在 `D:\Aesthetic-Hub\index.html` 中“我的私有风格库”直接预览与一键复制。
