# tsinghua-promo-optimized

Fork 自 [HaoYuanxinn/tsinghua-promo-prompts](https://github.com/HaoYuanxinn/tsinghua-promo-prompts)
的《清华大学宣传片_v4》工程包（Canvas 逐帧渲染，1920×1080 / 30fps / 1165 帧）。
原作者 HaoYuanxinn 的分镜、代码、素材与署名信息完整保留（`film-v4/README.md`、
`film-v4/分镜与卡点.md`、`film-v4/assets/credits.json` 未改动），本仓库只在其
`film-v4/film.js` 上做下列优化。

## 优化项

1. **身份字体**：THU / TSINGHUA / 结尾署名弃用通用无衬线，改衬线展示体
   （`displayFace`，Noto Serif CJK SC Bold 的拉丁字形）。
2. **斜杠光标贴字**：原版揭示裁切用线性进度、斜杠用 ease 进度，两者不同步，
   斜杠飘在已揭示文字右侧远处；改为同一线性进度，斜杠紧贴揭示边缘。
3. **清华园四景**：按 Claude 原版极简语言重做（默认 `'minimal'`）：纸色底，
   实景图（gate/hall/garden/avenue，工程包已有素材）只作极淡水洗背景
   （纸色罩 88% 不透明度），四地标居中竖排衬线大字，非高亮项灰色，
   高亮项清华紫高亮块只包中文名、英文小字在其下方，无面板、无边框、
   无编号、无计数，只留极小页眉。居中面板（`'center'`）、图下横排四格
   （`'below'`）与旧版左侧竖排（`'side'`）布局保留在代码中，
   改 `LANDMARKS_LAYOUT` 可切换。
   高亮起始帧对齐实测半拍网格 188/195/203/210。
4. **校史时间轴**：卡片加高、插图区放大，修稀疏浮动；轴下年份统一 34px 衬线
   （原 33–53px 随距离变化）；标题超宽自动缩字号；边缘卡片淡出做裁切保护。
   末卡（2020 清华科学卫星）形变放大为任务牌的共享元素过渡保持不变，不新增节拍。
5. **卡点实测校准**：用 beatmap 对 `assets/music.m4a` 做 onset 检测，实测鼓点为
   15 帧周期、相位 6（186/201/216/…/876/891/906/921/936/951/966/981/996）。
   任务牌标题落点 815→816 对齐实测重拍；校史横移过冲点 696+15k 与网格重合
   （偏差 0 帧）；四景高亮对齐半拍。完整偏差表见 `BEATMAP.md`。

6. **十六闪绿线**：末段信号线原为 tip 冲出画面后仍整高绘制，约第 142 帧在画面
   中央留一条贯穿全高的绿线压字；改为线段尾随 tip 上移退出，不再残留。
7. **多光标标签对位**：剪接体镜 index 光标的框原宽 460px，远超
   「NATURE INDEX 2026」文字且下沿压到来源行，标签与框选对不上；
   框收紧到索引行本身（248px），align 框保持整块底栏，两者不再串位。

## 运行

```sh
cd film-v4
npm install        # @napi-rs/canvas 0.1.100（package.json 锁定版本）
npm run stills     # 关键帧
npm run render     # 全片导出到 ../output/
```

需要 Node.js 20+、FFmpeg、Noto Sans/Serif CJK SC 字体。

## 验证

`verification/stills/` 为优化后关键静帧（1920×1080）：十六闪绿线修复
0135/0140/0141/0142/0150、简称镜 0160/0178/0186、四景新布局高亮轮换
0190/0198/0206/0213（旧布局 0192/0205/0214）、多光标对位 0433/0436、
时间轴镜 0720/0760/0800、末卡形变 0808/0813/0820。
全片渲染 QA 结果见 `verification/qa.txt`。
