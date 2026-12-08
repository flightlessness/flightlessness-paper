# flightlessness-paper 项目地图

审计范围为 2026-11-26 读取的 `main`，提交 `af477a9dbc7e5556b7a4f81be139bda149d5d1e9`。递归目录结果完整，26 个跟踪文件均已读取，包括 12 篇文章全文、3 个 SVG、站点配置、模板和部署脚本。另读了最近一次部署的 build 和 deploy 日志，以及该部署解析到的 Paper 模块的关键模板、CSS 入口和工具配置。此次分析保持 GitHub 仓库只读。

[仓库快照](https://github.com/flightlessness/flightlessness-paper/tree/af477a9dbc7e5556b7a4f81be139bda149d5d1e9) · [部署 #62](https://github.com/flightlessness/flightlessness-paper/actions/runs/44914085196) · [线上站点](https://flightlessness.github.io/flightlessness-paper/)

## 项目管理文档

根目录的 [AGENTS.md](../AGENTS.md) 记录 AI 操作规范和 Git 流程。本文件记录已有功能、文件关系及实现入口。历史审计快照保留作参考；当前实现更新至 2026-11-27 的 `378f16e`，后续计划与维护见 [ROADMAP.md](ROADMAP.md)。动手前对照 GitHub `main` 最新源码。

## 当前改动与最近新增

| 状态 | 内容 |
| --- | --- |
| 词条文章日期统一 · 待验证 | 作者反馈 iPhone 端诗分类公开与隐藏文章日期粗细、颜色不同。锁定 Paper CSS 的正文链接默认字重为 500，隐藏行非链接。`taxonomy.html` 统一使用 `time.site-term-date` 和 ISO 日期，`custom.css` 显式统一 14px、400 字重、主题链接基准色及 60% 不透明度、等宽数字、靠右、不换行、不收缩，并覆盖 Apple 自动识别链接的继承样式。适用于分类、Tags、Series 详情列表，不改变文章标题或隐藏规则。提交 [4cb58ff](https://github.com/flightlessness/flightlessness-paper/commit/4cb58ffa5c9210599718d17a64b9e3f19a0cbd04)、[46a4fdc](https://github.com/flightlessness/flightlessness-paper/commit/46a4fdc7e5c409471ba9e46856f096c777ab856d)，实际手机显示与部署待核验。 |
| Categories 响应式布局 · 待验证 | `assets/custom.css` 将 Categories 总览的 Series/Tags 入口和普通分类在小于 1024px 时统一为单列；桌面保留双列，下方分类数字使用固定宽度网格列及左对齐，保留字号与颜色。其他词条总览及详情列表仍以 640px 为单双列断点。提交 [8b63b66](https://github.com/flightlessness/flightlessness-paper/commit/8b63b6686c033ff090b342d4401256aecd8b7eb5)，待部署及浏览器复验。 |
| 主题切换提示与移动端布局 · 待验证 | `layouts/partials/header.html`、`assets/custom.css` 为深浅色切换图标增加与导航一致的桌面悬停及键盘焦点提示，随模式显示 Dark mode / Light mode，保留原切换行为。针对作者反馈手机端月亮图标不可见，固定外层及按钮为 24px 且不收缩，移动端保留左侧间距；小于 1024px 时面包屑独立位于 Back 下方，桌面布局不变。CSS 提交 [bafb96b](https://github.com/flightlessness/flightlessness-paper/commit/bafb96bec02ea1294569e45a4e923cd2035d9df5)，真实设备与部署待复验。 |
| 来源格式与复制按钮 · 待视觉复验 | 作者确认所有来源链接统一为 Markdown 分隔线加独立链接，`content/posts/green.md` 已移除临时示例，`AGENTS.md` 已记录约定。作者实测五种 Alerts 标记均为普通引用块，不新增提示块样式。`layouts/_default/single.html` 恢复斜向链条 SVG 并从 16px 放大为 20px，后按作者要求缩小至 18px；`assets/custom.css` 将图标不透明度从 60% 提高为 85%，保留日期透明度、基线布局及导航同款 `copy link` 提示，位置微调为 top: 1px。实际字形底部对齐及部署待核验。 |
| 分类导航与样式 | Categories 总览的分类名称为 22px，对应数量为 20px；分类词条页的公开文章行复用无下划线样式，隐藏文章行使用相同文字颜色，日期保留 60% 不透明度。`hugo.yaml` 将 Series、Tags 总览及词条的 URL 移到 `/categories/` 下，`header.html` 同步面包屑，`single.html` 使用词条 URL 输出标签。`content/series/` 与 `content/tags/` 为旧页面提供别名跳转。部署与浏览器验证见本次变更对应的 Actions 记录。 |
| 词条列表对齐 · 待验证 | `taxonomy.html` 移除具体分类、标签、系列页文章行及分类内系列卡片的 20px 横向内边距，使首列标题与页面标题左侧对齐，保留纵向内边距、双列断点及隐藏规则。 |
| Series · 待验证 | `hugo.yaml` 增加 series taxonomy；`terms.html` 在 Categories 总览将 Series、Tags 置顶并使用 24px 文字入口（名称 400 常规字重、浅色纯黑/深色纯白，窄屏20px），Tags 与 Series 外轮廓线宽均为1.8与灰色分隔线；Series 图标为三张纵向叠纸与三条递减细线，Tags 按作者参考图调整为双标签、前景闭合后景留白、沿斜向短轴加宽（保留圆点正圆），两个入口 SVG 36px（极窄屏30px）、图文间距12px，数量与名称同字号，上方数量与下方分类数字共用固定宽度列、左端对齐，下方分类数字18px，取消 Categories 分类数量单位「篇」，分隔线2px（浅色#96938c、深色#858585，提高视觉对比度），分隔线上方内边距23.4px、下方外边距46.8px（再增加30%，保持1:2比例）；窄屏收紧末端留白；Categories 下方双列分类名称与对应上方 SVG 图标左边缘对齐（待视觉复验）；`taxonomy.html` 在分类页下方按系列相对链接去重，每个系列只列一次；系列页按 `series_order` 升序排列；`single.html` 为公开系列文章提供日期下方链接。忏悔录 1/2 设置系列与顺序，隐藏规则不变；不增加顶部导航或首页标记。待构建与浏览器核验。 |
| 日期字号与面包屑对齐 · 待验证 | 首页日期桌面18px、移动端（<1024px）16px，文章详情日期 12→16px；Back 内部文字参与基线对齐，避免首个 SVG 提供错误基线，保留 40px 按钮高度和箭头居中。待浏览器核验。 |
| 阅读辅助 · 待验证 | 公开 Post 的 `single.html` 添加日期旁复制链接、页面顶部 2px 阅读进度条、滚动 300px 后显示返回顶部；`custom.css` 负责样式。返回顶部按钮新增 1.5px 圆形边框，颜色继承箭头（浅色 #999、深色 #aaa），保留 44px 尺寸和原交互，[05e5c1b](https://github.com/flightlessness/flightlessness-paper/commit/05e5c1bfaea5fff10ddf57832d9dbddf48f82a2a)，待视觉验证。剪贴板失败提供手动复制，减少动态效果偏好下即时返回顶部；About、隐藏文章及列表不添加。待构建及浏览器验证。 |
| 面包屑导航 · 待验证 | `header.html` 在非首页 Back 右侧生成 home / 上级 / 当前 URL 路径，文章使用 slug，404 当前项不可点击；`custom.css` 设置 18px、独立配色（浅色 #888 / 深色 #aaa）、文字基线对齐、24px 间距、悬停/焦点下划线和窄屏换行。保留 Back 行为与实际 URL；待构建和浏览器核验。 |
| 已完成 · 网格与菜单定向修复 | [378f16e](https://github.com/flightlessness/flightlessness-paper/commit/378f16eaf3599886eefde7e6f6a9617744506684)：补齐 `.grid`，恢复 Categories、Tags 和词条页 <640px 单列、≥640px 双列及 16px 行列间距；关闭的移动导航由 `inert`/`aria-hidden` 隔离，按 64rem 断点同步桌面可访问性；Escape 关闭并将焦点返回 Menu，`aria-expanded` 同步。保留无边框、字号、下划线与对齐；Paper 未升级。[部署 45898987742](https://github.com/flightlessness/flightlessness-paper/actions/runs/45898987742)构建及部署成功（2026-11-27 05:34:27，UTC+8）。 |
| 已核验 · 完整浏览器回归与 CSS | 2026-11-27 05:38（UTC+8）完成 Chromium 159.0.8154.6 / WebKit 27.2 × 375/390/639/640/768/1023/1024/1440px × 浅深色。Hugo Extended 0.169.0 本地构建成功，本地 4568/4568、线上 6184/6184 断言通过；覆盖计算样式/优先级、资源与 CSS SRI、主题刷新保留、导航/提示/键盘/Back、首页命中区域、分页、公开文章前后篇与首尾 Home、隐藏列表/404/RSS/sitemap、溢出/重叠。0 Console/请求异常；51 个线上发布文件与本地生产构建逐字节一致。构建成功与浏览器通过分别核验。 |
| 首页分类与日期 · 已验证 | 首页标题通常为 24px；`list.html` 与 `custom.css` 将 Hello, Hugo 的英文标题设为 22px，缩小与中文标题的视觉差异。日期桌面18px、移动端16px（新字号待验证）、分类 18px；标题/日期覆盖层限定左列，与分类相隔 24px，分类实际点击不被覆盖；隐藏文章无详情链接，Posts 保持原行为。最初实现 `590c847`，已纳入本轮完整矩阵验证。 |
| 分类与标签 · 已验证 | 总览词条名称及篇数取消下划线；针对作者反馈的残留下划线，使用 site-term-link 局部覆盖 Paper 四 ID 权重的 Typography 链接规则（待线上复验）；具体标签页文章标题和日期无下划线（本次修改待浏览器验证），分类详情页不变；无边框、名称 18px、篇数/词条日期保持原实际 16px、总览内边距 16px 20px、词条列表现为 16px 0（待视觉验证）；网格及真实间距已验证。`py-4`、Back 和提示的局部高优先级覆盖实际生效；`gap-8` 仍无调用，未作无关清理。 |
| 导航及文章 · 已验证 | 现顺序 Home、Categories、About、RSS；GitHub 与邮箱图标位于 About 标题下方、正文上方，沿用主题 SVG；新增自绘邮件图标，待配置 site.Params.email 后启用 mailto 链接；About 正文通过专用 shortcode `about-contacts` 显式渲染，移除 URL 字符串判定，导航直接排除 github；Tags 移至 Categories 总览；RSS 使用本地 `static/rss.svg`，保留 Paper 外框，内部回归 Paper 原版双贝塞尔弧线与左下实心点构型，扩大弧线覆盖范围、圆润端点，线宽1.7、点直径3，外框路径不变；长弧起点右移0.55、下移0.5以增加左上留白，圆点与弧线底缘对齐（待视觉验证）；手机四图标分 2×2 居中（新布局待验证），原桌面图标与键盘提示已通过。Back 20px/400、继承正文色并使用 60% 不透明度，与日期样式一致（新配色待浏览器验证）；桌面提示 14px、10px 16px、延迟 150ms。全部公开文章的前后篇跳过隐藏文章，序列首尾 Home 返回首页；404 页头/Back 已复核。 |
| 继续观察 / 未覆盖 | WebKit 390px 深色首页曾偶发点击超时；本轮主矩阵及同组合 20 次独立点击未重现，未针对其修改代码、不标记已修复。iOS 真机 Safari、触摸/动态工具栏及无历史截图基线的逐像素验收仍未覆盖，见 ROADMAP。 |
| 导航栏调整 | [`90cdaaa`](https://github.com/flightlessness/flightlessness-paper/commit/90cdaaad781967e2775109093ce1f8b49475c5dc)：自定义图标独立于 RSS，GitHub 移至 Tags 与 RSS 之间，深色反色仅用于原生背景图标。 |
| 已完成 · 隐藏文章 | 隐藏文章导航修复：分类词条页保留标题但取消不可达链接；公开文章的前后篇跳过隐藏文章；5 篇隐藏文章通过 Front Matter 的 `sitemap.disable: true` 不再列入 sitemap。涉及 `layouts/_default/{taxonomy,single}.html` 与 5 篇隐藏文章的元数据；RSS、正文和首页/Posts 展示保持不变。提交 [`f6b3584`](https://github.com/flightlessness/flightlessness-paper/commit/f6b35846f64d055d431c318e8f18e3f1b425d9f5)，Actions [#45838661569](https://github.com/flightlessness/flightlessness-paper/actions/runs/45838661569) 构建及部署成功。 |
| 本轮完成 | 将 Paper 固定至 `f7ed52a1da04` 并提交双校验项 `go.sum`，CI 停止自动升级；为本地分类与页头补充 CSS；改善键盘操作、状态 ARIA 与图标绝对路径；将 `languageCode` 迁移为 `locale: en-US`。变更见 [`206a31c`](https://github.com/flightlessness/flightlessness-paper/commit/206a31c6071dce0e5d17e3e4e7a089cb31c79a10) 及后续修复，生产构建 [#45840480016](https://github.com/flightlessness/flightlessness-paper/actions/runs/45840480016) 已成功。 |
| 最近完成 | 曾将项目管理文档精简为两份，并在 README 集中链接。详见 [`f173548`](https://github.com/flightlessness/flightlessness-paper/commit/f17354811cf09790a67cca3f2110d7c7c93594fe)。 |
| 最近的站点变更 | 调整《忏悔录 2》的发布时间。详见 [`af477a9`](https://github.com/flightlessness/flightlessness-paper/commit/af477a9dbc7e5556b7a4f81be139bda149d5d1e9)。 |

测试证据保存在本轮仓库外的证据包 `flightlessness-fix-2026-11-27`：`local/summary.json`、`online/summary.json`、`online/artifacts-fix.json`、`online/fix-results/` 截图及可重跑脚本；未将测试依赖或脚本纳入博客仓库。

后续开始需要跨对话接手的工作时，简要记录正在改什么和涉及的文件。功能合并后，将对应条目改为已完成，补上一句用户能看到的变化和提交或 PR 链接。这里保留当前工作和最近几项变化，较早的记录从 Git 历史查阅。

## 目录与技术栈

| 路径 | 读取后确认的用途 |
| --- | --- |
| `README.md` | 博客简介、站点链接与项目文档入口。 |
| `hugo.yaml` | 定义 Pages baseURL、`en-US`（界面默认 locale）、站名、robots.txt、Git 信息、分类、标签和系列、纯图标导航（页头模板）、Paper 配色与简介、GitHub/RSS 图标、代码高亮和前后篇开关。 |
| `go.mod` / `go.sum` | 站点依赖声明与校验文件。`go.mod` 固定 Paper 主题提交 `f7ed52a1da04`，`go.sum` 记录模块及其 go.mod 校验码，CI 只下载固定版本，升级需明确修改版本并检查产物。 |
| `.gitignore` | 忽略构建输出 `public/`、`resources/_gen/` 和 `.hugo_build.lock`，不再忽略 `go.sum`。 |
| `content/_index.md` | 首页标题和两段欢迎文案。模板没有把文案插入首页主体，生产 HTML 的 Open Graph、Twitter 和 Schema 描述使用了这段文案。 |
| `content/about.md` | About 的标题和 Markdown 正文，走本地覆盖的单页模板。 |
| `content/posts/` | 12 篇平铺的 Markdown 文件。目录没有自己的 `_index.md`，Hugo 自动生成 Posts 区段页。 |
| `layouts/_default/single.html` | 覆盖 Paper 单篇文章模板，前后篇导航跳过隐藏文章，其余渲染沿用 Paper。 |
| `layouts/_default/list.html` | 首页与 Posts 列表。筛选首页文章集合，渲染简介、标题、日期和分页，首页额外显示非隐藏分类链接，按「隐藏」分类决定是否输出文章链接。 |
| `layouts/_default/terms.html` | 分类、标签总览，按 `.Data.Terms.Alphabetical` 列出词条名称及数量，名称及篇数均无下划线。 |
| `layouts/_default/taxonomy.html` | 单个分类或标签词条页，按 `.Pages.ByDate.Reverse` 倒序输出文章卡片；隐藏文章只显示标题和日期，不输出失效链接。 |
| `assets/custom.css` | 补充本地模板需要、而 Paper 预编译样式未包含的 CSS 工具类。 |
| `layouts/partials/header.html` | 本地页头覆盖层。合并文字菜单、页头图标、移动端菜单和深色切换逻辑。 |
| `static/` | 三个旧导航 SVG 经源码与产物引用核验后清理；页头继续使用内联 SVG。 |
| `.github/workflows/hugo.yaml` | Hugo 构建与 GitHub Pages 部署的唯一仓库 workflow。 |

Hugo 将 Markdown 和 YAML Front Matter 转换为静态页面。模板使用 Hugo 的 Go 模板语法。Paper 以 Hugo Module 引入，实际部署 #62 解析到 `v0.0.0-20261026221338-f7ed52a1da04`。上游该提交的 `package.json` 标记 6.31.0，README 显示 6.30，所以排查生成结果时优先使用部署中的提交标识。站点仓库无 `package.json`、`themes/`、Git 子模块和自建后端。Paper 用 Bun、PostCSS、Tailwind 4.1.18 和 Typography 插件开发主题 CSS，本站 CI 直接消费 Paper 的预编译 `assets/main.css`。代码高亮脚本来自 Paper 的静态资源。当前站点配置没有启用主题提供的评论服务或数学排版选项。当前界面优先使用英文，中文文章不会因为 locale 变更而自动翻译。

[Paper 实际版本的源码](https://github.com/nanxiaobei/hugo-paper/tree/f7ed52a1da04aa2c536a9c075354191dc10152f8) · [Paper 前端依赖](https://github.com/nanxiaobei/hugo-paper/blob/f7ed52a1da04aa2c536a9c075354191dc10152f8/package.json)

## 页面怎样生成

| 线上相对路径 | 内容、模板与行为 |
| --- | --- |
| `/` | 本地 `list.html` 取 `site.RegularPages` 中属于 `site.Params.mainSections` 的内容。配置未显式指定 `mainSections`，当前有效主区段为 `posts`。首页第一页第一条记录之前显示配置中的名字和简介，当前未配置头像。 |
| `/posts/` | 同一列表模板，分页集合由当前区段的 `.RegularPages` 与 `.Sections` 合并。首页和 Posts 在线上当前均为 10 + 2 条。 |
| `/about/` | `content/about.md` → 本地 `single.html` → 正文 `.Content`。 |
| `/posts/<slug>/` | Markdown 和 Front Matter → Paper `single.html`，渲染标题、日期、正文、标签与前后篇。前后篇同样从主区段的 `site.RegularPages` 取数据。 |
| `/categories/` 与 `/tags/` | 本地 `terms.html` 输出所有词条及数量。 |
| `/categories/<词条>/` 与 `/tags/<词条>/` | 本地 `taxonomy.html` 用词条的 `.Pages` 输出文章链接。当前 `INFP` 的输出路径为 `/tags/infp/`。 |
| `/index.xml`、`/posts/index.xml`、词条 RSS、`/sitemap.xml`、`/robots.txt` | 使用 Hugo 内置输出。可见性与 HTML 列表模板各自计算。Paper 在生产环境为页面加 canonical、可用的 RSS 链接和社交元数据。 |

Paper 的 `baseof.html` 设置背景、头像和社交图标 Scratch 值，再依次调用 `head.html`、项目覆盖的 `header.html`、当前页面的 `main` block 及主题 `footer.html`。Paper 的 `head.html` 把 `assets/main.css` 和 `assets/custom.css` 合并、压缩、计算指纹并输出带完整性校验的样式链接。

页头不再输出文字菜单；Posts 页面保留，About 使用内联信息图标。Home/Categories/Tags 由页头通过 `absURL` 独立输出，不再依赖 RSS 分支；内联 SVG 使用 `currentColor`，仅原生社交背景图标使用 `dark:invert`。当前顺序为 Home、Categories、Tags、About、GitHub、RSS。Paper 用 `isset` 判定社交配置键是否存在。页头脚本控制移动菜单、系统配色和保存在 `localStorage` 的深色状态。菜单状态统一同步 `inert`、`aria-hidden`、`aria-expanded`；关闭移动菜单时链接不可聚焦，桌面导航始终可访问；Escape 返回菜单按钮，断点切换清理移动 open 状态。

当前 taxonomy 文件名沿用旧布局的语义。Hugo 0.169.0 的线上输出已确认其分工。若将来迁移到新版布局目录，应明确使用 `layouts/taxonomy.html` 做总览，`layouts/term.html` 做单个词条，并回归检查两级页面。

[Hugo 模板迁移说明](https://discourse.gohugo.io/t/migrating-templates-to-the-new-template-system-v0-146-0-and-later/57770)

## 文章约定

- 文件名使用小写英文或拼音、连字符和可选数字。12 篇文章均未显式设置 `slug`、`url` 或 `aliases`，已发布文章使用 `/posts/<文件名>/`。重命名时需要处理旧链接。
- 全部使用 `---` 包住 YAML，包含 `title`、带时区的 `date`、`draft: false` 和 `categories`。时区存在 `+08:00`、`-08:00`、`+00:00` 三种，排版变更时保留原始语义。4 篇使用 `tags`。隐藏文章另设 `sitemap.disable: true` 以排除无效详情 URL。分类可重叠，线上计数为「诗」9、「随笔」3、「隐藏」5。
- 诗歌常用行尾两个空格保留换行。有 4 篇在正文后用横线分隔外部链接。读取到的外链指向微博、B 站短链和腾讯纪念碑谷资讯。
- 本次审计的 12 篇文章均无 Markdown 图片、正文 HTML 图片或图片 shortcode。旧导航 SVG 已清理，暂无文章图片管理约定。新增图片可按项目需求选择文章包内的同目录图片或共享 `static/images/`，并验证实际输出 URL。

| 文件名（省略 .md） | 分类 | 标签 | 独立 HTML |
| --- | --- | --- | --- |
| `blue-planet-celebration` | 诗 | — | 有 |
| `chan-hui-lu-1` | 随笔、隐藏 | — | 404 |
| `chan-hui-lu-2` | 随笔、隐藏 | — | 404 |
| `chang-da` | 随笔、隐藏 | — | 404 |
| `hello-world` | 隐藏、诗 | — | 404 |
| `infp-late` | 诗 | INFP | 有 |
| `monument-valley-2` | 诗 | — | 有 |
| `moonlight-background` | 诗 | — | 有 |
| `shanhe-weiyang` | 诗 | 国庆 | 有 |
| `shi-hou` | 诗 | 风月 | 有 |
| `si-ren-yi-wang-qian-xiao-yi-ran` | 隐藏、诗 | — | 404 |
| `yogurt-spoiled` | 诗 | 爱情 | 有 |

## 构建与发布

1. 推送 `main` 或手动运行触发 workflow。并发组为 `pages`，`cancel-in-progress: false`。仓库的 workflow 未设置 pull request 预检触发。
2. Build job 在 `ubuntu-latest` 上运行 `actions/checkout@v6`（fetch-depth: 0）、`actions/setup-go@v6`，安装 Go 1.27.3，并从 Hugo release 下载安装 Hugo Extended 0.169.0 的 Linux amd64 包。
3. `actions/configure-pages@v6` 提供 `base_url`。`go mod download github.com/nanxiaobei/hugo-paper` 下载锁定主题，`HUGO_ENVIRONMENT=production hugo --gc --minify --baseURL "${{ steps.pages.outputs.base_url }}/"` 构建到 `public/`。
4. `actions/upload-pages-artifact@v5` 上传 `public/`。Deploy job 依赖 build，使用 `actions/deploy-pages@v5` 在 `github-pages` 环境部署。权限包括 `contents: read`、`pages: write` 和 `id-token: write`。
5. #62 为 2026-11-21 的 main push。日志确认 build、上传和 deploy 成功，构建报告为 35 个 Pages、2 个分页页面、16 个静态文件和 0 张处理图片，部署目标为 `https://flightlessness.github.io/flightlessness-paper/`。这次审计没有触发远程构建或部署。另用相同版本的 Go 和 Hugo Extended 在独立浅克隆中重跑模块解析和生产构建，得到相同的主题提交和构建计数。产出的指纹 CSS 与线上文件逐字节一致。

## 旧版 Jekyll 博客功能对照

2026-12-08 对照旧站的 `blog.docx`（21 页）与 [新版源码快照](https://github.com/flightlessness/flightlessness-paper/tree/ebc6cc8b0024d382044185988d624c43b13be0d8)。Word 汇集了多个阶段的总结，RSS、Sitemap、Archive 的描述随阶段变化。下表依据新版源码和 [对应的成功部署](https://github.com/flightlessness/flightlessness-paper/actions/runs/46824512614)。已有后续事项见 [ROADMAP.md](ROADMAP.md)。

| 旧文档提到的功能 | 新版状态 | 实现与差异 |
| --- | --- | --- |
| Markdown 发文、Front Matter、独立页面、模板和 CSS、README | 已实现 | 文章在 `content/posts/`，以普通文件名和带时区的 YAML 日期发布。首页入口为 `content/_index.md`。Hugo Extended 与 Paper 提供基础模板，本地覆盖列表、详情、分类和页头，并使用 `assets/custom.css`。README 是仓库入口。 |
| GitHub Pages、Actions 自动部署、本地预览和产物管理 | 已实现 | `main` 由 Actions 构建并部署到 GitHub Pages。本地可用 `hugo server`。产物目录 `public/` 已加入 Git 忽略项。旧站对应 Ruby/Jekyll、`bundle exec jekyll serve` 和 `_site/`。 |
| 首页最近 10 篇、分类与导航 | 已实现 | 首页自动列出文章，首页第一页有 10 条，每条显示日期和可用分类链接。顶部有 Home、Categories、About、RSS 图标，另有返回入口和面包屑。 |
| 响应式菜单、字号与深色模式 | 已实现基础体验 | 移动端菜单、键盘交互、分类网格和部分字号按断点调整。深色模式支持系统偏好、手动切换及本地记忆，使用 Paper 主题图标并保留自定义 RSS 图标。旧文档提到的全局 `clamp()` 字号方案未采用，近期样式的真机验收见 Roadmap。 |
| About、联系方式及独立 Contact 页 | 部分实现 | About 页有介绍与 GitHub 链接，邮箱图标等待配置地址。当前无独立 Contact 页。 |
| 自动分类、空分类、标签和分类层级 | 部分实现 | Hugo 从 Front Matter 自动生成分类、数量和词条文章。模板有空结果文案，Tags 和 Series 也已接入。文章可以属于多个并列分类，旧构想的 `/music/classical/` 父子结构、Music/Classical/Jazz 专页未实现。 |
| 文章日期、标签、前后篇 | 已实现 | 文章详情显示日期和标签，前后篇跳过隐藏文章。新版还增加了 Series、复制文章链接、阅读进度条与返回顶部。 |
| 文章图片 | 支持插入，尚无现行用例 | Hugo 支持 Markdown 图片和页面资源。当前仓库尚无文章图片惯例或旧版 `assets/images/` 目录。 |
| Archive 时间归档 | 部分实现 | `/posts/` 已提供按时间分页浏览的文章索引。独立 `/archive/` 和年/月分组仍是 Roadmap 候选。 |
| RSS、XML Sitemap、robots.txt、404 | 已实现 | 站点 RSS 使用 `/index.xml`，页头有订阅入口，生产页面有 RSS 自动发现。Hugo 生成 `/sitemap.xml` 和 `/robots.txt`，Paper 提供 `/404.html`。隐藏文章无详情页，其详情 URL 排除在 Sitemap 外，RSS 仍可能保留摘要。 |
| SEO 基础和分享预览 | 部分实现 | 已有 charset、viewport、title、description、Open Graph、Twitter Cards、Schema、canonical。站点自定义分享图尚未配置，GitHub 仓库级 Social Preview 图片设置未核实。 |
| Favicon、浏览器配色 | 部分实现 | Paper 提供默认 Favicon 和 Apple Touch Icon，页头脚本随浅深色更新 `theme-color`，跟随系统的逻辑读取 `prefers-color-scheme`。当前未配置站点专用图标，也未在页头或样式中找到独立的 `color-scheme` 声明。 |
| Google Search Console 与访问统计 | 未配置或待核实 | 源码中未见启用 Google Analytics、GoatCounter 或 Plausible。Search Console 的站点验证、Sitemap 提交与收录情况需从对应账户核实。 |
| 文章评论 | 未启用 | 单页模板已有 Giscus、Disqus 与 GraphComment 配置入口。旧文档另提 Staticman。 |
| 站内搜索、供读者浏览的 HTML Sitemap | 未实现 | 站内搜索已列入 Roadmap。现有文章、分类、标签与系列各有索引，尚无统一 HTML Sitemap。 |
| 音乐播放器、自定义域名 | 未实现 | Roadmap 已列音乐播放器为暂缓。站点继续使用 `flightlessness.github.io/flightlessness-paper/`。 |
| 书架和独立资源仓库 | 新站未接入 | Word 设想 `/books/` 和单书页，展示封面、简介与 PDF/EPUB 下载。另讨论用独立仓库存放书籍、图片和音频，当前新站源码未见上述页面或资源仓库接入。 |

### 旧站开发记录

Word 还记录了旧站的开发笔记，包括 VS Code / GitHub Desktop 提交与发布、Ruby / chruby / Bundler / Gemfile 环境、Jekyll 的 Page / Post / Front Matter、Minima 和 Minimal Mistakes 主题及覆盖方式，以及 Liquid 空值排序、Git 目录、Ruby 依赖、分类和归档故障。它还区分了 Search Console 的曝光、点击、查询词，与 Analytics 的访问量、页面浏览，并提醒收录和流量是两件事。

Word 各阶段的建议顺序也有变化。早期优先列出 Archive、About 和移动端排版，中期转向修 Sitemap、补归档、统一用 `categories` 并规划音乐页和书架，后期则强调首页自动列表、分类与标签、SEO 和站内搜索。这些优先级属于旧站当时的工作记录。

## 后续计划与维护

已迁移至 [ROADMAP.md](ROADMAP.md)，统一记录未实现功能、风险、维护优先级与验证状态。

[隐藏分类](https://flightlessness.github.io/flightlessness-paper/categories/%E9%9A%90%E8%97%8F/) · [站点订阅](https://flightlessness.github.io/flightlessness-paper/index.xml) · [站点地图](https://flightlessness.github.io/flightlessness-paper/sitemap.xml) · [Hugo 构建选项](https://gohugo.io/content-management/build-options/)
