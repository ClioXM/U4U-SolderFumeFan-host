# 终末地官网与子站调研

观察日期为 2026 年 12 月 10 日。以官网浏览器渲染、页面结构和公开样式表为依据。章节画面及其色彩会随版本替换。

## 主要风格

选定国内官网公告、视频和干员页的白底工业编辑风格。大片浅底容纳正文，标题、菜单、内容网格和元数据采用不同密度。图形元素经常扣住一条对齐线，例如刊头色带跨列，横向分隔线穿过分类导航，细标记挨着图像边缘。同类子页共享刊头和导航，再按内容改变列数或每列密度。

| 观察位置 | 小设计与版式 | 可迁移的做法 |
| --- | --- | --- |
| [公告](https://endfield.hypergryph.com/news) | 饱和色横带与白色镂空条叠压，黑色中英文标题分级。三列资讯图下，分类色块和日期相邻，标题另起一行。 | 给标题层和工作区不同密度。横线作为分区骨架，类别与时间组成同一元数据组。 |
| [视频](https://endfield.hypergryph.com/video) | 与公告共享刊头、分类和箭头胶块。视频列表变成两列宽图，分类和片名保留相同的顺序。 | 同一视觉语法允许不同列数。箭头承担进入动作时可获得独立小区块。 |
| [干员](https://endfield.hypergryph.com/operator) | 白底密集档案格，卡片下缘压入短套色色标。浅斜纹用于背景，黑色小图标与文字按边缘对齐。 | 网点、斜纹缩在角落与底层。跳色靠边。图标与功能标签成对。 |
| [世界观资料](https://endfield.hypergryph.com/#lore) | 深底展区用刻度圆环、细对齐线、长英文代号和短黄线组织信息。测试浏览器未完整加载三维模型。 | 提取细线的定位关系和大字与小标的字级差。展陈画面适合它自身的内容。 |
| [集成工业知识](https://endfield.hypergryph.com/#aic) | 分节侧签、图像、大字和页数各占不同层。部分动效素材在浏览器中未完整呈现，另核对了页面结构与样式。 | 小标只给真实导航或索引使用，核心内容前后留出空间。 |
| [国际官网](https://endfield.gryphline.com/en-us) | 公开页面结构延续干员、世界观、影像、日历和工业版式。 | 在地化保留字级和信息秩序，按文字长短调列宽。 |
| [云·终末地](https://endfield.hypergryph.com/cloud) | 胶囊按钮成对，内部有细分段和平台图标。顶栏使用矩形入口，主视觉区使用胶囊按钮。 | 通过同组动作的主次和清晰状态复用关系。控件外形按任务选择。 |
| [新版本导览](https://endfield.hypergryph.com/version_briefing/latest?source_from=official) | 左边目录，右边先两张大图再一排小图。斜纹层和短套色条靠卡片边缘，色相随活动切换。 | 通过尺度和留白先建立大小节奏，颜色再强调少数位置。 |
| [森空岛终末地版区](https://www.skland.com/game/endfield) | 白底三列把导航、帖子和工具箱分开。平台绿和终末地黄服务于各自的入口。 | 保持真实状态色和品牌色在不同位置有明确用途。 |

## 平面设计构成对照

- **先定栅格和视觉重心。** 从 Swiss Style 的灵活栅格与不对称排版抽取方法。先画对齐关系，明确何处需要较宽的内容列，何处缩进或跨列。对应验收页的标题与工具区共用页面边线，首屏将操作和结果分成两列，窄屏改为按操作顺序排布。 [Poster House · The Swiss Grid](https://swissgrid.posterhouse.org/)
- **同时控制大小、粗细和密度。** 对比依靠字重、位置、正负形、纹理密度和色块尺度共同建立。格式相同的数据靠对齐与接近组成一组。对应验收页的大标题、细导航、实心动作钮和小号日志时间。 [BCcampus · Compositional Principles](https://opentextbc.ca/graphicdesign/chapter/3-3-compositional-principles-strategies-for-arranging-things-better/) · [BCcampus · Organizational Principles](https://opentextbc.ca/graphicdesign/chapter/3-3-organizational-principles/)
- **从印刷语言取边缘细节。** 参考套色和网点的组织方式。把网点看成灰阶过渡，把色标看成窄幅定位，而不是大面积铺色。验收页的浅色斜切、局部网点、细括线和底缘短标提供几何节奏，真实通信记录的方向色签同时有 TX、RX 字样。 [Graphic Design Basics · 叠印与套准](https://ellenclass.com/Design/Books/GraphicDesignBasics.pdf#page=226)

## 字样核对

| 角色 | 官网页面依据 | 验收页选用 |
| --- | --- | --- |
| 中文大字与正文 | 主站声明 `SansRegular`、`SansMedium`、`SansBold`、`SansBlack` 等别名，个别规则出现 `HarmonyOS_Sans_SC_Bold`。云游戏明确声明 HarmonyOS Sans SC 三款标题字重和 Source Han Sans CN。 | **Noto Sans SC**。标题用 900，正文按信息层级选择常规与中黑；扩展字符走系统中文字体。 |
| 英文展示字 | 主站公开规则明确使用 Novecento Sans Wide 的 Medium、DemiBold 和 Bold。 | **Archivo** 宽度 125，突出宽阔的大写字面。 |
| 英文信息与数字 | 主站可见 Gilroy Light、Medium 和 ExtraBold 等声明，另有部分界面使用 Space Grotesk 的二次测量记录。云游戏数字另有 Bebas Neue 声明。 | **Space Grotesk**。实际读数和日志时间启用等宽数字，保留符号和单位的区分。 |

字体依据见 [官网主样式](https://web.hycdn.cn/endfield/official-v4/_next/static/css/f220615e366c3fb0.css) · [官网字重声明](https://web.hycdn.cn/endfield/official-v4/_next/static/css/d27b439a0cf24257.css) · [云游戏公开样式](https://cloud-game-web-static.hycdn.cn/cloud-game/prod/index.a2ec91.css) · [公开测量记录](https://github.com/icaruszezen/endfield-ui/blob/main/docs/design/foundations/typography.md)。

验收页从开源发行版取 WOFF2 子集，连同授权文字嵌入单文件。 [Noto Sans SC 授权](https://github.com/google/fonts/blob/main/ofl/notosanssc/OFL.txt) · [Archivo 授权](https://github.com/google/fonts/blob/main/ofl/archivo/OFL.txt) · [Space Grotesk 授权](https://github.com/google/fonts/blob/main/ofl/spacegrotesk/OFL.txt)

## 验收反馈形成的改进

首版获得 6/10。第二轮按反馈撤去风扇结构示意，改用已有中英文产品名构图，将白底、层级、栅格和局部工艺作为此次验收的关注点。图片或示意需要真实产品资料和明确展示需求。浏览器测试中的设备、读数和日志均为检查页面状态用的夹具数据。
