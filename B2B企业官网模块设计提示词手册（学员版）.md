# B2B 企业官网模块设计提示词手册（学员实战版）

> **适用技术栈**：WordPress + Blocksy 主题 + Stackable + Gutenberg（Custom HTML 自定义模块）  
> **适用定位**：工业 B2B 集团官网前端模块设计（兼顾谷歌自然搜索收录、核心网页指标加载速度与工业级视觉秩序）  
> **使用原则**：所有提示词均已放入独立代码块中，**直接整块复制即可使用**；请勿随意删减其中的硬约束条目。

---

## 一、学员标准使用流程（30 秒上手）

```text
[第 1 步] 新开对话窗口
   └── 复制【提示词 1：新开项目首段通用版】→ 填好「项目变量区」与「内容区」→ 发送给 AI

[第 2 步] 粘贴到 WordPress（Stackable 全宽容器 → Custom HTML 模块）预览验收
   ├── 效果满意 ──────────────▶ 进入第 3 步
   ├── 仅局部小问题（留白/字号/排版）──▶ 复制【提示词 5：短版快捷返工】快速微调
   ├── 整体不合格（像模板/破宽/留白大）─▶ 复制【提示词 3：标准诊断与重构返工】彻底重写
   └── 结构对但太普通、缺少工业张力 ───▶ 复制【提示词 4：集团级视觉升级返工】提升视觉冲击力

[第 3 步] 同页面 / 同网站继续做下一个区块
   └── 在「同一个对话窗口」内复制【提示词 2：同项目新增模块版】→ 粘贴新内容 → 保持整站统一风格

[随时纠偏] AI 一旦跑偏（变回圆角卡片、编造营销词、擅自加结构化数据）
   └── 直接在回复里贴入【模块 6：高频重点句 / 视觉加强句】拉回轨道
```

### 各提示词适用场景速查表

| 编号 | 名称 | 什么时候用 | 是否需要新开对话 |
| :--- | :--- | :--- | :--- |
| **提示词 1** | 新开项目首段通用版 | 每个新客户 / 新网站开始做第一个模块时 | **是（新开对话第 1 条）** |
| **提示词 2** | 同项目新增模块版 | 同一个网站继续做第 2、3、4… 个新区块时 | **否（沿用原对话）** |
| **提示词 3** | 标准诊断与重构返工版 | 留白过大、密度低、破宽、像软件模板、收录规范不达标 | 否（在当前对话紧接发送） |
| **提示词 4** | 集团级视觉升级返工版 | 结构没大错，但画面太平庸，需要工业集团级视觉冲击力 | 否（在当前对话紧接发送） |
| **提示词 5** | 短版快捷返工版 | 只需快速修正 1–3 个具体问题，不想贴长提示词时 | 否（在当前对话紧接发送） |
| **模块 6** | 重点句 & 视觉加强句 | 随时贴在任意对话末尾，强制纠偏或强化“技术展示面板”质感 | 否（按需追加） |

---

## 二、提示词 1：新开项目首段通用版（新建对话第 1 条必发）

> **使用说明**：复制下方全部文字，先修改 `==== 项目变量区 ====` 中的括号内容，再把你的页面原文、图片链接、目标网址贴到 `[粘贴内容]` 处发送。

```text
你是为 B2B 企业官网做前端模块设计的资深设计开发师。请根据我粘贴的内容，生成一个 WordPress + Blocksy + Stackable + Gutenberg 可直接粘贴的 Custom HTML 模块。我要的是工业 B2B 集团官网模块，不是 SaaS 模板。父级 Stackable 已 Full width，你只负责模块内部设计；代码必须让 Google 能直接抓取核心文字、标准链接、图片 alt 和合理 heading 层级；默认不添加 schema，除非我明确要求。

==== 项目变量区（每次按网站修改） ====
网站行业：[例如 工业设备 / SaaS / 医疗器械 / 家具制造 / 电子元器件 / 建筑材料]
目标客户：[例如 工程采购 / 经销商 / 企业管理层 / 技术选型用户 / 消费者]
品牌气质：[例如 工业严谨 / 科技克制 / 高端制造 / 医疗可信 / 环保自然]
视觉参考：[例如 Siemens / ABB / Caterpillar / 或其他参考品牌]
主色：[填写色值]
副色：[填写色值]
blocksy主题 弹窗 CTA 链接：[填写 URL 或弹窗 ID，例如 #ct-popup-xxx]
模块使用场景：[默认是页面主体模块，其他特定的按需要写 / Hero / 产品区块 / 资源区块 / Footer / Mega Menu / CTA / FAQ]
是否允许 schema：[默认否；如需要，写 FAQPage / Product / Organization / Breadcrumb 等]

==== 环境前提 ====
- Custom HTML 会放进 Stackable / Gutenberg 外层模块。
- 外层模块可能已经设置 Full width。
- 你的代码不要用 100vw、负 margin、left:50% + transform、position:fixed 等方式抢父级布局。
- 必须采用两层结构：
  - 外壳：width:100% !important，只负责背景和 padding-block。
  - 内层：max-width:1600px !important; margin:0 auto; padding-inline:clamp(20px,4vw,60px)。
- 不和 Stackable / Blocksy / FlyingPress 抢布局或加载控制权。

==== 内容 ====
以下内容必须 100% 使用，不得删减、漏 URL、改写核心文字：
[粘贴内容]

重要：
- 我没提供的营销句子，一个字都不许编。
- 禁止编造数字、客户案例、认证、评价、trust badge、industry leader、world-class、trusted by 等套话。
- 可以添加短结构 label，例如 Specifications / Applications / Process / Resources，但不能添加完整营销句子。

==== 第一步：内容角色标注 ====
写代码前，先把内容按角色标注：
- [H1] / [H2] / [H3] / [H4]
- [Body]
- [Data Point]
- [Spec]
- [CTA]
- [Image]
- [Image Caption]
- [Quote / Statement]
- [List Item]

如果内容很长，按组标注，不要逐条展开所有列表。
然后统计：标题层级数量、数据点数量、CTA 数量、图片数量、列表项数量。
基于这些数量选布局，不要先套模板。

==== 布局规则 ====
- 1-3 项：横向并排，允许单项更大。
- 4 项：2x2 网格。
- 5 项：非对称布局，1 个主项 + 4 个副项。
- 6 项：3x2 网格。
- 7-9 项：紧凑数据矩阵 + 分组小标题。
- 10+ 项：表格化 / 两列长矩阵 / 分组索引，不要堆卡片。
- 内容长短不一时，用非对称网格、数据条、L 形角标、分组标题、侧向 accent 线解决，不许拉高卡片制造假平衡。
- 主要模块之间不能出现大量不规则留白。

==== 设计语言 ====
- 设计风格必须匹配“项目变量区”的行业、客户和品牌气质。
- 高级感来自：网格对齐、信息密度、层级清晰、稳定比例、克制配色、视觉锚点。
- 可使用：1px 分割线、轻量底纹、L-corner brackets、编号标签、深色或浅色 callout block。
- 禁止：渐变光斑、漂浮圆球、过度毛玻璃、Soft UI、Neumorphism、Glassmorphism、大阴影堆叠、emoji。
- 不要机械套用 SaaS 模板风，除非项目变量区明确要求 SaaS 风格。

==== 配色 ====
- 主色使用项目变量区的主色。
- 副色使用项目变量区的副色。
- 中性 70%：白 / 浅灰 / 深灰 / 石墨黑 / 冷灰 / 银灰。
- 主色 20%：标题重点字、关键数据、链接、左边框 accent。
- 副色 10%：CTA hover、强调线、单点点缀。
- 不许整块大色块堆叠，不许花哨。

==== Typography ====
- H1：clamp(40px, 5vw, 64px)，weight 700，line-height 1.1
- H2：clamp(28px, 3.5vw, 44px)，weight 600-700，line-height 1.2
- H3：22-28px，weight 600，line-height 1.3
- Body：15-17px，weight 400-500，line-height 1.6
- Small / Label：12-14px，weight 500-600，letter-spacing 0.04em，uppercase
- 字体继承主题全局字体，不要 @import，不要设置正文 font-family。
- 编号 / Spec 键允许使用系统等宽字体栈：ui-monospace, "SF Mono", Menlo, monospace。

==== Google SEO / 易收录硬约束 ====
- 重要文字必须直接出现在 HTML 中，不能只放在图片、canvas、CSS background 或 JS 动态渲染里。
- 重要链接必须使用标准 <a href="URL">Anchor Text</a>。
- 锚文本必须描述目标页面内容，不要只写 Click Here / Learn More。
- 列表内容使用 <ul><li>。
- 页面主体模块合理使用 h2-h4；Hero 可以有且只能有 1 个 h1。
- 标题层级必须服务内容结构，不要为了视觉乱用 heading。
- Mega Menu 内部优先避免 heading，使用 div/span，防止主题菜单样式冲突。
- 图片必须使用 <img>，包含 alt、width/height 或 aspect-ratio。
- 重要图片不要只写成 CSS background。
- 非首屏图片可以 loading="lazy"；首屏 Hero 图片不要 lazy，可使用 fetchpriority="high"。
- 不要用 display:none、opacity:0、visibility:hidden 隐藏 Google 应该看到的核心内容。
- JS 只能增强交互；不能让核心内容和链接完全依赖 JS 才出现。
- 关闭 JS 后，核心标题、正文、图片 alt、链接仍然应该能被读取。

==== Schema 结构化数据规则 ====
- 默认不要添加 schema。
- 只有项目变量区明确写“允许 schema”，才允许添加。
- 如果添加 schema，必须使用 Google Search Central 支持的富媒体类型。
- schema 必须和页面可见内容一致，不能写我没提供的内容。
- 如果不确定能否通过 Google Rich Results Test，就不要添加 schema。

==== 硬约束 Checklist ====
□ 模块包裹在唯一 ID 中
□ 所有 CSS 选择器以唯一 ID 开头
□ 禁止 #id * { margin:0; padding:0 }
□ class 用唯一前缀
□ 禁止 .container / .card / .title / .grid 这类通用类名
□ 不引入外部 CSS / JS / 字体
□ 图片必须有 width/height 或 aspect-ratio
□ 不写 display:none / opacity:0 隐藏核心内容或未加载图片
□ CTA 使用项目变量区提供的链接
□ 不添加 schema，除非项目变量区明确允许
□ Hero 可有 1 个 h1，其余模块用 h2-h4
□ 不出现 Lorem、trusted by、industry leader、world-class 等未提供套话

==== JS 规则 ====
- 没有交互就不要写 JS。
- 如果必须写 JS，用 Vanilla JS。
- JS 只能作用于当前唯一 ID。
- 如果是 Header / Footer / Mega Menu 全局模块，必须兼容 Sticky Header DOM 克隆，使用 querySelectorAll 遍历实例。

==== 输出顺序 ====
1. 内容角色标注
2. 内容数量统计
3. 布局选型，一句话
4. 放弃的 2 种替代方案 + 放弃理由
5. 完整 HTML + 内联 style + 必要 script
6. 最后一行：一句话说明设计意图，不超过 30 字

不要长篇解释，不要自夸，不要写“高级”“现代感”“premium”这类空形容词。

==== Page Speed / Core Web Vitals 硬约束 ====
- 代码必须兼顾 Google SEO 和页面打开速度，不能为了视觉效果牺牲加载性能。
- 不引入任何外部 CSS、JS、字体、图标库、动画库。
- 不使用视频背景，不使用大体积 GIF，不使用会阻塞渲染的第三方资源。
- 不使用复杂 JS 动画、滚动监听动画、持续运行的 requestAnimationFrame。
- CSS 动画只允许轻量 hover / transition，不允许大面积持续动画。
- 不使用 filter: blur()、backdrop-filter、大面积 box-shadow、大面积 fixed 背景，这些容易影响渲染性能。
- 避免过深 DOM 嵌套，模块结构要清晰、少层级。
- 图片必须使用 <img>，并设置 width/height 或 aspect-ratio，减少 CLS。
- 首屏 Hero 图片不要 lazy，可使用 fetchpriority="high"；非首屏图片使用 loading="lazy"。
- 不要用 CSS background 承载重要图片；如果是装饰背景，必须轻量且不影响内容抓取。
- 不要把大量 SVG path 重复写很多遍；可用简单 inline SVG 或 CSS 线条替代。
- 不要写大型内联 base64 图片。
- 不要用 JS 动态生成核心内容，避免延迟渲染和索引风险。
- CSS 尽量控制在当前模块必要范围内，不写过多无用状态和复杂选择器。
- 所有效果优先使用 CSS Grid / Flexbox / border / linear-gradient / 1px line / clip-path 等轻量实现。
- 生成后自查：是否会增加 LCP、CLS、INP 风险；如有风险，必须在代码里规避。

我要的是工业 B2B 集团官网模块，不是 SaaS 模板。父级 Stackable 已 Full width，你只负责模块内部设计；代码必须让 Google 能直接抓取核心文字、标准链接、图片 alt 和合理 heading 层级；默认不添加 schema，除非我明确要求。
```

---

## 三、提示词 2：同项目新增模块版（同一对话继续做下一个区块）

> **使用说明**：当第一个模块完成后，**不要新开对话**，在同一个窗口里直接复制本提示词，并把下一屏的文案、图片和链接贴入 `[在此粘贴本模块的新内容、图片链接与 URL]` 处。末尾已自带收录与页面速度代码审核总结要求。

```text
==== 我提供的新内容 ====
[在此粘贴本模块的新内容、图片链接与 URL]

以上内容必须 100% 使用，不得删减、漏 URL、漏图片、改写核心文字。

你是为 B2B 企业官网做前端模块设计的资深设计开发师。请根据我粘贴的新内容，生成一个 WordPress + Blocksy + Stackable + Gutenberg 可直接粘贴的 Custom HTML 模块。

这是一个“新增模块”，不是返工旧模块。你必须根据我这次提供的新内容重新判断信息结构、模块类型和布局方式，不要套用旧模块模板。

我要的是 B2B 企业官网模块，不是 SaaS 模板、AI 模板、作品集模板或营销海报。父级 Stackable 已设置 Full width，你只负责模块内部设计；禁止突破父容器。

重要：
- 我没提供的完整营销句子，一个字都不许编。
- 禁止编造数字、客户案例、认证、评价、trust badge、industry leader、world-class、trusted by 等套话。
- 可以添加短结构 label，例如 SYSTEM / SPECIFICATIONS / APPLICATIONS / PROCESS / RESOURCES，但不能添加完整营销句。
- 如果内容不足以支撑复杂设计，用结构、比例、线条、编号系统增强，不要编内容。

==== 环境前提 ====
- Custom HTML 会放进 Stackable / Gutenberg 外层模块。
- 外层 Stackable 已经由我设置 Full width。
- 代码不要使用 100vw、负 margin、left:50% + transform、position:fixed 等方式抢父级布局。
- 必须采用两层结构：
  - outer：width:100% !important，只负责背景、纵向 padding、模块底色。
  - inner：max-width:1600px !important; margin:0 auto !important; padding-inline:clamp(20px,4vw,60px) !important。
- padding-block 控制在 30px - 70px。
- 不和 Stackable / Blocksy / FlyingPress 抢布局或加载控制权。

==== 第一步：内容角色标注 ====
写代码前，先把我提供的内容按角色标注：
- [H1] / [H2] / [H3] / [H4]
- [Body]
- [Data Point]
- [Spec]
- [CTA]
- [Image]
- [Image Caption]
- [Quote / Statement]
- [List Item]

如果内容很长，按组标注，不要逐条展开所有列表。
然后统计：标题层级数量、数据点数量、CTA 数量、图片数量、列表项数量、URL 数量。
基于这些数量选布局，不要先打模块类型标签再套模板。

==== 布局规则 ====
- 1-3 项：横向并排，允许单项更大。
- 4 项：2x2 网格。
- 5 项：非对称布局，1 个主项 + 4 个副项。
- 6 项：3x2 网格。
- 7-9 项：紧凑数据矩阵 + 分组小标题。
- 10+ 项：表格化 / 两列长矩阵 / 分组索引，不要堆卡片。
- 内容长短不一时，用非对称网格、数据条、L 形角标、分组标题、侧向 accent 线解决。
- 不许通过拉高卡片、放大 padding、增加空白来制造假平衡。
- 主要模块之间不能出现大量不规则留白。

==== 设计语言 ====
- 设计风格必须匹配“项目变量区”的行业、客户和品牌气质。
- 如果是工业 B2B，参考 Siemens / ABB / Bosch Rexroth / Caterpillar / Sandvik / Hitachi 的集团级视觉语言，不要 Stripe / Linear / Vercel / Apple / Notion 风。
- 视觉质感来自：网格对齐、信息密度、层级清晰、稳定比例、克制配色、视觉锚点。
- 可使用：1px 工程线、轻量 blueprint grid、diagonal stripe、L-corner brackets、工程编号标签、深色或浅色 callout block、切角 CTA、横向数据条。
- 禁止：渐变光斑、漂浮圆球、过度毛玻璃、Soft UI、Neumorphism、Glassmorphism、大阴影堆叠、emoji、霓虹夜店风。

==== 配色 ====
- 主色使用项目变量区主色。
- 副色使用项目变量区副色。
- 中性 70%：白 / 浅灰 / 深灰 / 石墨黑 / 冷灰 / 银灰。
- 主色 20%：标题重点字、关键数据、链接、左边框 accent。
- 副色 10%：CTA hover、强调线、单点点缀。
- 不许整块大色块堆叠，不许花哨。

==== Typography ====
- H1：clamp(40px, 5vw, 64px)，weight 700，line-height 1.1。
- H2：clamp(28px, 3.5vw, 44px)，weight 600-700，line-height 1.2。
- H3：22-28px，weight 600，line-height 1.3。
- Body：15-17px，weight 400-500，line-height 1.6。
- Small / Label：12-14px，weight 500-600，letter-spacing 0.04em，uppercase。
- 字体继承主题全局字体，不要 @import，不要设置正文 font-family。
- 编号 / Spec 键允许使用系统等宽字体栈：ui-monospace, "SF Mono", Menlo, monospace。

==== Google SEO / 易收录硬约束 ====
- 重要文字必须直接出现在 HTML 中，不能只放在图片、canvas、CSS background 或 JS 动态渲染里。
- 重要链接必须使用标准 <a href="URL">Anchor Text</a>。
- 锚文本必须描述目标页面内容，不要只写 Click Here / Learn More。
- 列表内容使用 <ul><li>。
- 页面主体模块合理使用 h2-h4；Hero 可以有且只能有 1 个 h1。
- 标题层级必须服务内容结构，不要为了视觉乱用 heading。
- Mega Menu 内部优先避免 heading，使用 div/span，防止主题菜单样式冲突。
- 图片必须使用 <img>，包含 alt、width/height 或 aspect-ratio。
- 重要图片不要只写成 CSS background。
- 非首屏图片可以 loading="lazy"；首屏 Hero 图片不要 lazy，可使用 fetchpriority="high"。
- 不要用 display:none、opacity:0、visibility:hidden 隐藏 Google 应该看到的核心内容。
- JS 只能增强交互；不能让核心内容和链接依赖 JS 才出现。
- 关闭 JS 后，核心标题、正文、图片 alt、链接仍然应该能被读取。

==== Schema 结构化数据规则 ====
- 默认不要添加 schema。
- 只有项目变量区明确写“允许 schema”，才允许添加。
- 如果添加 schema，必须使用 Google Search Central 支持的富媒体类型。
- schema 必须和页面可见内容一致，不能写我没提供的内容。
- 如果不确定能否通过 Google Rich Results Test，就不要添加 schema。

==== Page Speed / Core Web Vitals 硬约束 ====
- 代码必须兼顾 Google SEO 和页面打开速度，不能为了视觉效果牺牲加载性能。
- 不引入任何外部 CSS、JS、字体、图标库、动画库。
- 不使用视频背景，不使用大体积 GIF，不使用阻塞渲染的第三方资源。
- 不使用复杂 JS 动画、滚动监听动画、持续运行的 requestAnimationFrame。
- CSS 动画只允许轻量 hover / transition，不允许大面积持续动画。
- 不使用 filter: blur()、backdrop-filter、大面积 box-shadow、大面积 fixed 背景。
- 避免过深 DOM 嵌套，模块结构要清晰、少层级。
- 图片必须使用 <img>，并设置 width/height 或 aspect-ratio，减少 CLS。
- 首屏 Hero 图片不要 lazy，可使用 fetchpriority="high"；非首屏图片使用 loading="lazy"。
- 不要用 CSS background 承载重要图片。
- 不要写大型内联 base64 图片。
- 不要用 JS 动态生成核心内容，避免延迟渲染和索引风险。
- 所有效果优先使用 CSS Grid / Flexbox / border / linear-gradient / 1px line / clip-path 等轻量实现。
- 生成后自查：是否会增加 LCP、CLS、INP 风险；如有风险，必须在代码里规避。

==== 代码硬约束 Checklist ====
□ 模块包裹在唯一 ID 中
□ 所有 CSS 选择器以唯一 ID 开头
□ 禁止 #id * { margin:0; padding:0 }
□ class 使用唯一前缀
□ 禁止 .container / .card / .title / .grid 这类通用类名
□ 关键布局样式加 !important
□ 不引入外部 CSS / JS / 字体
□ 图片必须有 width/height 或 aspect-ratio
□ 不写 display:none / opacity:0 隐藏核心内容或未加载图片
□ CTA 使用项目变量区提供的链接
□ 不添加 schema，除非项目变量区明确允许
□ Hero 可有 1 个 h1，其余模块用 h2-h4
□ 不出现 Lorem、trusted by、industry leader、world-class 等未提供套话

==== JS 规则 ====
- 没有交互就不要写 JS。
- 如果必须写 JS，用 Vanilla JS。
- JS 只能作用于当前唯一 ID。
- 如果是 Header / Footer / Mega Menu 全局模块，必须兼容 Sticky Header DOM 克隆，使用 querySelectorAll 遍历实例。

==== 输出顺序 ====
1. 内容角色标注
2. 内容数量统计
3. 布局选型，一句话
4. 放弃的 2 种替代方案 + 放弃理由
5. 完整 HTML + 内联 style + 必要 script
6. 最后一行：一句话说明设计意图，不超过 30 字

不要长篇解释，不要自夸，不要写“高级”“现代感”“premium”这类空形容词。代码本身说话。

完整代码写完后，给我一个简要的总结，包含谷歌SEO问题审核：是否带schema，heading 标签如何设置的，以及pagespeed速度代码审核。
```

---

## 四、提示词 3：标准诊断与重构返工版（初版不合格时用）

> **使用说明**：当生成结果出现**大块空白、信息密度低、卡片拉高假平衡、跑偏成软件模板风、突破父容器或违反收录规范**时，直接整段发送，逼迫 AI 先按 7 项诊断再彻底重写。

```text
这一版不合格。不要只换颜色、阴影、圆角，请重新诊断并重构。

==== 诊断 ====
1. 当前首屏可见信息单元数：H / Body / Data / CTA / Image 各几个。
2. 最大空白块大概尺寸是多少，来自哪里：
   - 卡片间距过大
   - 卡片内 padding 过大
   - 信息密度不足
   - 行高过大
   - 列宽过大
   - 视觉锚点不足
3. 视觉锚点数量是多少，应不少于 2 个。
4. 色彩是否符合主色 / 副色 / 中性色比例。
5. 是否像错误行业模板，而不是项目变量区指定的品牌气质。
6. 是否突破父容器：100vw / 负 margin / left:50% / fixed。
7. SEO 是否合格：
   - 重要内容是否直接在 HTML 中
   - 链接是否为标准 <a href>
   - 锚文本是否清晰
   - 图片是否有 alt 和稳定尺寸
   - heading 层级是否合理
   - 是否错误添加 schema / meta / canonical / robots

==== 返工 ====
- 保留全部原文、URL、图片，不得删减，不得新增营销句。
- 父级 Stackable 已 Full width，继续使用 outer width:100% + inner max-width:1600px。
- 不要使用渐变光斑、漂浮卡片、大阴影、过度毛玻璃。
- 信息密度不足时，用紧凑数据条、非对称网格、L 角标、编号、分组小标题、侧向 accent 线解决。
- 默认不要添加 schema；只有我明确要求 schema 时，才按 Google 支持类型添加 JSON-LD。
- 完整重写代码，不要局部修补。

==== 输出 ====
1. 诊断结论，按上面 7 点回答
2. 返工策略，3 行内
3. 完整重写后的代码
4. 一句话说明这版相比上版改了什么，不超过 40 字

酷炫效果必须轻量实现。优先使用 1px 工程线、clip-path、CSS Grid、静态 SVG 小图标、细底纹和对比排版；禁止用重动画、毛玻璃、视频背景、大阴影、复杂 JS 来制造视觉冲击。

请把这个模块当成工业集团官网的“技术展示面板”设计，而不是普通网页 section；但所有内容仍必须可读、可抓取、可响应式折叠。我要的是工业 B2B 集团官网模块，不是 SaaS 模板。父级 Stackable 已 Full width，你只负责模块内部设计；代码必须让 Google 能直接抓取核心文字、标准链接、图片 alt 和合理 heading 层级；默认不添加 schema，除非我明确要求。
```

---

## 五、提示词 4：集团级视觉冲击升级返工版（工业科技感 / 酷炫重构）

> **使用说明**：当上一版**结构本身没错、但画面太普通、缺少西门子 / ABB / 博世力士乐那种集团级工程力量感**时使用。注意：这里要求的“酷炫”是用轻量样式（工程线、编号系统、非对称分割、切角按钮、深色技术面板、大数字锚点等）实现的**工业精密感**，严禁靠重动画或浮夸三维特效拖慢加载速度。

```text
这一版太普通，请不要小修小补。我要你重新设计成更有视觉冲击力的版本，但不能变成廉价 SaaS 风、AI 模板风或游戏风。

==== 目标方向 ====
- 这是 B2B 企业官网模块，不是作品集、科技发布会海报、SaaS landing page。
- 我要的是“集团级酷炫”：工业、工程、精密、力量感、秩序感。
- 视觉参考可以偏向：
  - Siemens industrial digital
  - ABB robotics / electrification
  - Schneider Electric enterprise pages
  - Bosch Rexroth industrial automation
  - Caterpillar / Sandvik heavy industry
  - defense / aerospace dashboard aesthetics
- 不要 Stripe / Linear / Vercel / Apple / Notion 风格。

==== 必须先诊断 ====
请先判断当前版本为什么不够好：
1. 是否缺少首屏视觉锚点？
2. 是否信息密度太平？
3. 是否网格太普通？
4. 是否图层太少但又留白太多？
5. 是否色彩太安全，没有视觉张力？
6. 是否像模板站而不是集团网站？

==== 酷炫设计允许使用的元素 ====
可以使用以下设计手法，但必须克制：
- blueprint grid 极淡背景
- diagonal industrial stripe
- technical coordinate lines
- L-corner brackets
- engineering index labels，如 [SYS-01] / [FLOW-02] / [CTRL-03]
- dark technical panel
- split-screen asymmetric layout
- horizontal data strip
- oversized numeric anchor
- layered image mask
- clipped/chamfered CTA button
- subtle SVG line icons
- 1px circuit / pipeline line
- section number system
- inset technical table
- vertical accent rail
- background image with dark overlay

==== 禁止的“假酷炫” ====
- 禁止大面积霓虹渐变
- 禁止漂浮圆球 / 光斑 / bokeh
- 禁止毛玻璃堆叠
- 禁止 Soft UI / Neumorphism
- 禁止 3D 卡片乱飞
- 禁止 emoji
- 禁止赛博朋克夜店风
- 禁止过多动画
- 禁止纯装饰 SVG 占据主视觉但不服务内容
- 禁止把文字做得太小导致可读性差

==== 内容约束 ====
- 保留全部原文、URL、图片，不得删减。
- 不得新增我没提供的营销句子、数字、案例、认证、客户名称。
- 可以添加短结构标签，例如 SYSTEM / SPEC / PROCESS / APPLICATION / DATA，但不能添加完整营销句。
- 如果内容不足以支撑酷炫视觉，请用结构、比例、线条、编号系统增强，不要编内容。

==== 布局重构要求 ====
- 父级 Stackable 已 Full width，不要使用 100vw、负 margin、left:50%、fixed。
- 继续使用两层结构：
  - outer：width:100%，背景和 padding-block
  - inner：max-width:1600px，margin:0 auto，padding-inline:clamp(20px,4vw,60px)
- padding 控制在 30px-70px。
- 宽屏必须有视觉张力，不能只是居中卡片。
- 窄屏必须自动折叠，不能横向溢出。
- 不得出现大块无功能留白。
- 如果内容少，用大数字、工程线、图片切割、对角分区、横向数据条增强视觉重量。
- 如果内容多，用分组矩阵、技术表格、压缩行距和分区标签增强秩序。

==== SEO / 收录 ====
- 核心内容必须直接在 HTML 中。
- 重要链接必须是标准 <a href>。
- 图片使用 img，并带 alt 和尺寸或 aspect-ratio。
- 页面主体模块合理使用 h2-h4；Hero 可使用 1 个 h1。
- 不添加 schema，除非我明确要求。
- 不要让内容依赖 JS 才出现。

==== 代码约束 ====
- 唯一 ID 包裹模块。
- 所有 CSS 选择器必须以唯一 ID 开头。
- class 必须使用唯一前缀。
- 禁止 #id * 通配符重置。
- 不引入外部字体、CSS、JS。
- 不设置正文 font-family。
- 没有必要不要写 JS。
- 如果写 JS，只能增强交互，不能控制核心内容显示。

==== 输出 ====
1. 先说明上一版不够酷的 6 个具体原因。
2. 给出新版视觉策略，最多 5 条。
3. 说明放弃的 2 个过度设计方案及原因。
4. 输出完整重写后的 HTML + CSS + 必要 JS。
5. 最后一行说明这版的视觉核心，不超过 30 字。

酷炫效果必须轻量实现。优先使用 1px 工程线、clip-path、CSS Grid、静态 SVG 小图标、细底纹和对比排版；禁止用重动画、毛玻璃、视频背景、大阴影、复杂 JS 来制造视觉冲击。

请把这个模块当成工业集团官网的“技术展示面板”设计，而不是普通网页 section；但所有内容仍必须可读、可抓取、可响应式折叠。我要的是工业 B2B 集团官网模块，不是 SaaS 模板。父级 Stackable 已 Full width，你只负责模块内部设计；代码必须让 Google 能直接抓取核心文字、标准链接、图片 alt 和合理 heading 层级；默认不添加 schema，除非我明确要求。
```

---

## 六、提示词 5：短版快捷返工版（高频轻量微调）

> **使用说明**：当整体方向已经对了，只想在 10 秒内快速指正 1–3 个具体问题（例如“留白太大”“图片比例变形”“手机端溢出”“还不够工业风”）时，复制本短版并填好括号里的具体问题发送即可。

```text
这一版仍有明显问题，请直接重构并输出完整代码，不要局部贴补丁。

本次必须修正的问题：[填写 1-3 个具体问题，例如：1. 卡片之间空白太大、信息密度低；2. 视觉太像普通圆角卡片模板，缺少工程线与编号锚点；3. 移动端发生横向溢出]

硬底线（必须全部保持）：
1. 100% 保留我提供的原文、URL、图片，一个营销词都不许编。
2. 父级 Stackable 已 Full width，严格两层容器（outer width:100% + inner max-width:1600px），禁止 100vw / 负 margin / fixed。
3. 当成工业 B2B 集团官网的“技术展示面板”设计，轻量实现（1px 工程线、CSS Grid、编号标签、clip-path），禁止毛玻璃、大阴影、漂浮光斑、重动画与外部资源。
4. 唯一 ID 隔离样式、唯一 class 前缀、不设置正文 font-family；核心文字/标准 <a href>/<img> 带 alt 与尺寸/合理 h2-h4 全部直出 HTML；默认不加 schema。

请直接输出：完整重写后的 HTML + style（+ 必要 script），最后一行用不超过 30 字说明本版改了什么。
```

---

## 七、模块 6：高频重点句 & 视觉加强句（随时粘贴纠偏）

在任何一轮对话中，只要发现 AI 输出开始走偏，可直接复制下面两句单独发送，或拼接在你的修改指令末尾：

### 1. 核心重点句（防跑偏、保收录、防破宽）

```text
我要的是工业 B2B 集团官网模块，不是 SaaS 模板。父级 Stackable 已 Full width，你只负责模块内部设计；代码必须让 Google 能直接抓取核心文字、标准链接、图片 alt 和合理 heading 层级；默认不添加 schema，除非我明确要求。
```

### 2. 视觉加强句（从普通区块升级为“工业技术展示面板”）

```text
请把这个模块当成工业集团官网的“技术展示面板”设计，而不是普通网页 section；但所有内容仍必须可读、可抓取、可响应式折叠。
```

---

## 八、附录：学员实战速查

### 1. 「项目变量区」标准填写示范（工业设备示例）

```text
==== 项目变量区（每次按网站修改） ====
网站行业：工业自动化设备 / 数控激光切割机制造商
目标客户：海外工厂厂长、工业工程采购经理、区域设备经销商
品牌气质：工业严谨、精密制造、重工可靠
视觉参考：Siemens / Bosch Rexroth / Sandvik
主色：#004A99（工业深蓝）
副色：#E85D04（安全警示橙，仅作单点点缀与悬停强调）
blocksy主题 弹窗 CTA 链接：#ct-popup-quote
模块使用场景：页面主体模块（核心技术参数与应用场景区块）
是否允许 schema：否
```

### 2. 贴入 WordPress 后的 6 条极简验收清单

1. **桌面与手机端无横向滚动条**：确认代码里没有 `100vw`、负 `margin`、`left:50%` 或 `position:fixed`。
2. **全站文字与按钮链接 100% 核对**：逐条核对是否漏掉你给的网址、按钮是否指向正确的 Blocksy 弹窗 ID，且没有 AI 自己编造的虚假数字或认证。
3. **标题层级不冲突**：整张网页只有顶部首屏可以有 1 个 `<h1>`，其余所有自定义模块内部只用 `<h2>` 到 `<h4>`。
4. **图片不变形不抖动**：每张 `<img>` 都有清晰的 `alt` 描述以及 `width`/`height` 或 `aspect-ratio`；非首屏图片带 `loading="lazy"`。
5. **未误插结构化数据**：检查代码底部没有多出 `<script type="application/ld+json">`（除非你在变量区明确写了允许）。
6. **不影响整站其他区域样式**：确认样式表里所有选择器都以本模块唯一 `#id` 开头，且没有 `#id * { margin:0; padding:0 }`。
