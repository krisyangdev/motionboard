[English](README.md) | **简体中文**

# Motionboard

用你的编程 agent（Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot）做宣传片和动效：免费的 HyperFrames skill，120 个镜头配方（匹配剪辑转场、Logo 动画、动态文字排版、液态玻璃效果、打字机动画等），每个都拆自苹果、Linear、Figma 等公司的宣传片，用代码复刻。风格类配方包括故障效果和 Datamosh、VHS、胶片颗粒和电视雪花屏、人名条、Ken Burns、黏土定格动画、速度线、白板动画和手绘动画。

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor%20%C2%B7%20Gemini%20CLI%20%C2%B7%20Copilot-d97757)](#安装)

[motionboard.app](https://motionboard.app/zh/) · [全部配方](https://motionboard.app/zh/#recipes)

[![Motionboard 宣传片，由六个配方拼成](assets/readme/film.gif)](https://motionboard.app/zh/)

对 Agent 说「给我的产品做一支宣传片」「在这两个界面之间加一个匹配剪辑」或「给我们的 Logo 做个出场动画」，它会用代码做出镜头并渲染成 MP4，也可以把动效移植到你的网站。Motionboard 把真实的宣传片拆成 120 个镜头。每个镜头都用代码复刻成约 10 秒的 [HyperFrames](https://github.com/heygen-com/hyperframes) 短片（HTML 加 GSAP，渲染成视频），网站上每个配方都把原片和复刻并排放在一起。这个 skill 让你的 Agent 掌握全部 120 个配方，可以只做一个镜头，也可以为你的产品规划并做出完整的宣传片。

[![Motionboard 宣传片，用 Motionboard 技能做成](https://media.motionboard.app/launch-motionboard-motionboard.jpg)](https://media.motionboard.app/launch-motionboard-motionboard.mp4)

同样三个产品，我们的影片和 HyperFrames、brag 做的影片并排对比：[宣传片示例](https://motionboard.app/zh/guides/launch-video-examples/)。

环境要求：Node 22+、HyperFrames（`npx hyperframes`）、ffmpeg。

## 安装

```sh
npx skills add krisyangdev/motionboard
```

这条命令会找出你电脑上的编程 agent，逐个装好。只装给某一个 agent：

| Agent | 命令 | 目录 |
| --- | --- | --- |
| Claude Code | `npx skills add krisyangdev/motionboard -a claude-code`（或用下面的插件） | `.claude/skills/` |
| Codex | `npx skills add krisyangdev/motionboard -a codex` | `.agents/skills/` |
| Cursor | `npx skills add krisyangdev/motionboard -a cursor` | `.agents/skills/` |
| Gemini CLI | `npx skills add krisyangdev/motionboard -a gemini-cli` | `.agents/skills/` |
| GitHub Copilot | `npx skills add krisyangdev/motionboard -a github-copilot` | `.agents/skills/` |
| OpenCode | `npx skills add krisyangdev/motionboard -a opencode` | `.agents/skills/` |
| 其他 | 见 [skills CLI 支持的 agent 列表](https://github.com/vercel-labs/skills#supported-agents) | |

加 `-g` 装到全局。

也可以把链接交给你的 Agent：

> Install this skill: https://github.com/krisyangdev/motionboard

在 Claude Code 中作为插件安装：

```sh
/plugin marketplace add krisyangdev/motionboard
/plugin install motionboard@motionboard
```

手动安装（`~/.agents/skills` 这条链接给 Codex、Cursor、Gemini CLI、GitHub Copilot 和 OpenCode 共用）：

```sh
git clone https://github.com/krisyangdev/motionboard.git ~/motionboard
ln -s ~/motionboard/skills/motionboard ~/.claude/skills/motionboard
ln -s ~/motionboard/skills/motionboard ~/.agents/skills/motionboard
```

## 使用

| 你说 | 发生什么 |
| --- | --- |
| 用 Motionboard 给我的产品做一支宣传片。 | Agent 先了解你的产品，给出 4 到 6 个镜头的分镜表和预览链接，等你确认后逐个做出镜头，再拼成一个 MP4。 |
| 用 Motionboard 给 https://your-product.com 做一支宣传片，直接做完。 | 一条命令，中途不问：Agent 抓取网页、写产品简报、挑 5 个配方，逐个做出并渲染，再拼成 22 到 32 秒的 MP4。 |
| 用 match-cut 配方，从我的 logo 切到应用界面。 | Agent 用你的品牌和界面做出这一个镜头，渲染后对照预览片检查。 |
| 给这个落地页做「斜拍景深界面」镜头。 | Agent 把配方里的 GSAP 时间线移植到你的网站，做成首屏动效。 |

[motionboard.app](https://motionboard.app/zh/) 每个配方页都有复制按钮，复制的是一句给 Agent 的英文指令：先安装这个 skill，再做这个镜头。

## 配方

120 个配方，按它们在宣传片中的位置分组。

<!-- recipes:start -->

### 开场 (24)

| 配方 | 镜头 |
| --- | --- |
| [暗场打光显影](https://motionboard.app/zh/recipes/light-reveal/) | 暗场打光显影是从全黑画面开始，靠提高灯光把产品从黑暗中逐步显出。这里只靠曝光变化，镜头只有极轻的推近，片尾同镜头反向熄灭。 |
| [作品墙展示动画](https://motionboard.app/zh/recipes/showcase-wall/) | 满屏作品卡片斜向匀速漂移并慢放大，结尾加速推近一张。 |
| [逐词高亮动画](https://motionboard.app/zh/recipes/word-by-word-text-highlight/) | 黑场小字按顺序由灰变白，一次点亮一个词，字本身不位移。 |
| [打字机动画](https://motionboard.app/zh/recipes/typing-animation/) | 打字机动画让文字带着光标逐字出现。这一版按不均匀的人手速度打字，打错后退格修正，再删除重打。 |
| [分叉生长动画](https://motionboard.app/zh/recipes/branching-growth/) | 分叉生长动画从一个点开始逐层分叉，直到网络铺满画面；另一种形式是每一拍把数量翻倍。 |
| [圆形光圈转场](https://motionboard.app/zh/recipes/iris-transition/) | 圆形光圈转场（也叫圆形划像）用圆形遮罩引出或结束一个镜头。这个版本里圆窗固定不动，在图像之间快切，大小随节奏跳变。 |
| [线条抖动效果](https://motionboard.app/zh/recipes/line-boil-effect/) | 线条抖动是手绘动画里的一种闪动：每一帧都重新描一遍线，画面静止时轮廓也在轻轻晃。这份配方用代码做到这一点，每 4 帧给每条线加一点随机偏移，重画一版。 |
| [文字在物体后面效果](https://motionboard.app/zh/recipes/text-behind-object-effect/) | 超大标题放在产品窗口后面，窗口盖住字的下沿；窗口稳稳不动，每介绍一个功能，标题词就从窗口后面沉下去、换成新词升起来，窗口里的内容在同一帧跟着变。 |
| [3D 折带文字动画](https://motionboard.app/zh/recipes/3d-ribbon-text-animation/) | 3D 折带文字动画把两行标题折成锯齿状的 3D 折带，再复制成一整片。随后带箭头的宽色带从镜头旁扫过，最后一条色带擦出产品界面。 |
| [一词一切文字动画](https://motionboard.app/zh/recipes/one-word-per-cut/) | 一句话按一词一镜头拆开，词固定在画面正中，背后每次换一屏产品界面，随后接一组文件名字幕，整句落到米色卡片上，再出字标。 |
| [镜头光晕效果](https://motionboard.app/zh/recipes/lens-flare-effect/) | 一只暗场里的智能手表，一道细长的蓝色横向光晕从画面左外扫到右外，沿光源与画面中心的连线反向排开一串带色散边的圆环和六边形鬼影；随后标题 Aster Series 2 升起，一道更小的光晕从右向左掠过，最后收成一个小字标。 |
| [星战片头字幕滚动](https://motionboard.app/zh/recipes/star-wars-text-crawl/) | 黑场里一行冷蓝的开场句淡入淡出，接着一块带小标和标题的两端对齐文字沿倾斜平面在星空上向远处退去，字幕滚完后星星上升，出现 Kestrel 标识。 |
| [Netflix 片头](https://motionboard.app/zh/recipes/netflix-intro/) | 一个紫色的字母 K 由三条折叠丝带笔画搭起来。镜头冲进竖干，竖干裂成细长的竖向光带，颜色从紫色变到全光谱并划过画面。光带锁成一条色条，镜头拉回，再次显出 K，最后 Kite 字标版面停住。 |
| [片头动画](https://motionboard.app/zh/recipes/title-sequence/) | 黑、纸白、橙红三种颜色的卡片在稳定的节拍上硬切：橙色横条和纸白条带出 Fieldnote presents，圆带出 a release by the Fieldnote team，黑色斜楔把画面分开放三个名字，立柱带出 design by。一排排彩色列铺满画面，然后 Fieldnote 标题落下并静止。 |
| [渐变文字动画](https://motionboard.app/zh/recipes/gradient-text-animation/) | 两行标题 Ask anything. See it answered. 通过一条模糊的边缘从左到右出现，蓝、紫、粉、橙渐变一直在字里漂移。标题缩小上移，下面的搜索框打出一句查询，答案的第一行用同样的扫过方式出现，最后是 Lumen 字标。 |
| [极光背景效果](https://motionboard.app/zh/recipes/aurora-background/) | 近黑背景上，一整屏粉色、紫色和蓝色的极光缓缓漂移，Build、your、next、idea、with 这几个词用 250px 的白字一个一个切进来。Bloom 出现时极光最亮，随后这个词退场，花形标志、字标和标语落在变平静的极光上。 |
| [手写签名动画](https://motionboard.app/zh/recipes/signature-animation/) | 一个手写的 hello 用白色在暖色、虚化的房间画面上一笔一笔写出来，笔迹下有一层很淡的投影。无衬线的一行字在它下面淡入，背景变暗，手写字上移，停在 Wren 字标上方。 |
| [文字轮播动画](https://motionboard.app/zh/recipes/rotating-text-animation/) | 一句 One AI tool to 以一个胶囊收尾，胶囊里的短语带一点虚化向上滚出，下一个短语从下方滚入，胶囊随短语变宽变窄，最后一次滚动落在 do it all，整句上移，接着是 Quire 字标。 |
| [选框动画](https://motionboard.app/zh/recipes/selection-box-animation/) | 标题 Captions that keep up 放在浅色点阵画布上的一个蓝色选框里，选框有八个手柄。光标把右侧手柄向里拖，文字重新换行成两行再变三行；再从角点向外拖，文字回到两行并放大。选框淡出，标题缩成标语，Glyph 字标落定。 |
| [人名条动画](https://motionboard.app/zh/recipes/lower-third-animation/) | 创始人在摄影棚里对着镜头讲话。左下角一根珊瑚色竖条长出，姓名 Maya Lindqvist 从遮罩后面展开，职位 Founder & CEO, Tessel 从下面升起。人名条退出后，右下角滑入一条白色话题药丸，画面变暗，落下 Tessel 字标。 |
| [VHS 效果](https://motionboard.app/zh/recipes/vhs-effect/) | 蓝色的录像机屏幕左上角写着 PLAY，随后滚进一部显示视频日记 App 的手机，旁边是大标题 Rewind，整个画面带着录像带噪点和跟踪条。屏显变成 REW，画面翻滚，日期戳倒数回 1 月 1 日，随后 Rewind 字标落定并静止停住。 |
| [地球缩放效果](https://motionboard.app/zh/recipes/earth-zoom-effect/) | 地球在轨道上转动，镜头随后推向一段海岸线。地区地图、城市地图、街区和一栋屋顶围着一个发光的点一层套一层展开，定位针落在屋顶上，卡片写着 Arriving in 9 min，接着是 Porchlight 字标。 |
| [代码雨效果](https://motionboard.app/zh/recipes/matrix-rain-effect/) | 黑底上三种大小的绿色字符列在下落，接着减速，中间一批发亮的字符格停住，拼出 CIPHERLINE。雨落尽，单词变成一块 Secrets 面板，里面的值逐字符解密，最后是 Cipherline 字标。 |
| [视差效果](https://motionboard.app/zh/recipes/parallax-effect/) | 一幅黄昏风景由七层组成并向侧面漂移：星空、低垂的太阳、淡色远山、蓝绿中景山、松树丘陵、雾和深色前景树以不同的速度互相滑过。标题 Trailhead 悬在山和树之间，一部显示地图和虚线路线的手机从丘陵后面升起，镜头停住后是 Trailhead 落版。 |

### 产品亮相 (25)

| 配方 | 镜头 |
| --- | --- |
| [设备推镜聚焦](https://motionboard.app/zh/recipes/device-push-in-focus/) | 线稿风 3D 笔记本合盖转正、开盖、推近键盘，再随右侧选项逐次平移到对应按键并按下。 |
| [微距拉远揭示](https://motionboard.app/zh/recipes/macro-pull-out-reveal/) | 镜头贴着局部超近距离慢移，最后一次后拉把整机或整页交代出来。 |
| [X 光透视效果](https://motionboard.app/zh/recipes/x-ray-effect/) | 内部结构和外壳在同一机位对位叠化，随后镜头拉远成整机。 |
| [文字穿插实物效果](https://motionboard.app/zh/recipes/text-object-interleave/) | 文字和实物在深度上互相穿插：文字出现在产品后面，设备插入句子中间，或文字穿过实物变成另一种文字。 |
| [描边到实体显形动画](https://motionboard.app/zh/recipes/outline-to-solid-reveal/) | 先出线框或光线勾出的轮廓，再填成实心或材质。 |
| [3D 倾斜界面景深效果](https://motionboard.app/zh/recipes/3d-tilted-ui-depth-of-field/) | UI 平面倾斜 10–15° 贴近拍摄，只有当前操作行在焦内，其余行虚化。 |
| [Dock 图标动画](https://motionboard.app/zh/recipes/dock-arrival/) | Dock 动画展示一个新应用的到来：放大的 macOS 风格 Dock 撑开空位，新图标长进去并冒一次小火花，光标点击后开窗。 |
| [棱镜玻璃效果](https://motionboard.app/zh/recipes/fluted-glass-effect/) | 笔记本屏幕被切成 28 条竖向棱镜，亮线从下往上穿过玻璃，收成大字；镜头推进屏幕后，字被抽走，字标升起，玻璃变平，字标从模糊变清晰，只在屏幕左右各留 3 条淡线。 |
| [希区柯克变焦效果](https://motionboard.app/zh/recipes/dolly-zoom-effect/) | 镜头后退的同时焦距拉长，手机在画面里保持原大小，背景的透视被压平，走廊收成一整面仪表盘墙。 |
| [数字滚动动画](https://motionboard.app/zh/recipes/count-up-animation/) | 一个很大的数字一位一位向上滚，开头很快，最后慢慢落在目标数上，上面是小字大写的前缀，下面是一行说明；之后同一个手法出现在仪表盘主卡里，折线随数字同步画出，最后是带刻度条的稳定性数字。 |
| [拉焦效果](https://motionboard.app/zh/recipes/rack-focus/) | 前景一张洞察卡片很大、很清楚，后面的笔记本虚成一团；焦点拉到笔记本，卡片虚开并漂出画面，界面变清楚；第二张审批卡片从右侧滑入拉回前景；最后拉焦到标题 Every dollar, in focus.，接着是 Corsa 字标。 |
| [爆炸图动画](https://motionboard.app/zh/recipes/exploded-view-animation/) | 手机的盖板、显示屏、中框、主板、电池、无线充电线圈和后盖依次在空中分开，三条引线标出盖板、芯片和电池；盖板、显示屏和中框淡出后镜头冲进主板，再拉出，七层从后往前合拢成整机，左侧出现 Arden One 字标。 |
| [急推镜头](https://motionboard.app/zh/recipes/crash-zoom/) | 广角画面里一台笔记本在跑构建，下方是 UP TO 18× FASTER BUILDS。镜头用 0.4s 冲向 18×，落在 450px 的数字和 41m 02s → 2m 17s 上，带一次抖动；接着穿过它落到 FASTER BUILDS，再急拉回笔记本，屏幕已经显示 Passed，最后是 Torrent 字标。 |
| [下划线动画](https://motionboard.app/zh/recipes/underline-animation/) | 标题 Meet the new Margin 放在纸色背景上，词 new 下面画出一道橙色手绘下划线；接着切到一份带短清单的文档，黄色荧光笔色带先扫过一条，再扫过第二条，最后是 Margin 字标。 |
| [骨架屏动画](https://motionboard.app/zh/recipes/skeleton-loading-animation/) | 光标在销售仪表盘上打开更新菜单，点击 Refresh now。数字、图表柱和列表条按原版面渐变成灰块，一条亮带从上面扫过；然后新的 KPI 数值淡入，图表柱从基线长出，列表条从左边长出，最后是 Sable 字标。 |
| [半色调效果](https://motionboard.app/zh/recipes/dither-effect/) | 两张图片卡片放在输入框旁边。发送 Turn these images into halftone dots 后，两张图片溶解成四种颜色的粗网点，第二条提示词又把全彩图片还原回来，最后一个抖动状态的字标图形还原成 Halo 的字标。 |
| [前后对比滑块](https://motionboard.app/zh/recipes/before-and-after-slider/) | 一张灰、软、带噪点的湖景照片上有 Before 标签，光标握住分隔线的手柄拖到右边缘，露出调色后的 After，再往回拉一段，停在中间并出现两个结果标签，随后出现 Prism 标识。 |
| [Siri 动画](https://motionboard.app/zh/recipes/siri-animation/) | 深色设备屏幕上是调暗的日历。一个小发光球像在聆听一样脉动，拉长成带旋转彩虹边的宽胶囊，打出 Move my 3pm with Dana to tomorrow，再展开成写着 Done. Moved to Thu 3:00 PM 的答案卡片，接着是 Iris 字标。 |
| [热成像效果](https://motionboard.app/zh/recipes/thermal-camera-effect/) | 从背面略带角度看的手机亮起伪彩色：芯片处一个白热的热点扩散到整块均热板，大号读数从约 46°C 降到约 40°C。热成像层从上到下擦掉，普通手机滑向右侧，字幕 Cooler under load. 出现，接着是 Ember 字标。 |
| [产品 360 度旋转](https://motionboard.app/zh/recipes/product-turntable/) | 白色背景上有一个纯黑的耳机盒，光从它身上扫过，它在空间里从正面转到侧面、背面再到四分之三视角，盖子打开露出两只耳机和一盏绿色状态灯，然后盒子向左滑开，Drift 字标出现在它旁边。 |
| [Ken Burns 效果](https://motionboard.app/zh/recipes/ken-burns-effect/) | 黄昏的海边村庄街道缓缓推向海面，左下角的标签写着 Calla Steps；高山湖边的木屋一边拉远一边掠过湖面；灯笼夜市的街道向上摇。最后一张照片缩进手机的行程卡片，旁边是 Wayfare 字标。 |
| [定格动画效果](https://motionboard.app/zh/recipes/stop-motion-effect/) | 五个黏土球滚到纸背景上，撞在一起，压成一台珊瑚色的黏土音箱；音箱跳两下，弹出两道声波弧线，接着 Pebble 的黏土字母落在它旁边，标语 Sound you can hold. 出现。 |
| [速度线动画](https://motionboard.app/zh/recipes/speed-lines-animation/) | 白纸上，黑色速度线从右向左飞过，红色的 Dash 手机从右侧冲进来停在中央。手机后撤再撞向镜头，背景换成放射状集中线，撞击时有两帧反相和一次抖动。「12 MIN!」撞到手机旁边，线条收回，网点淡入，Dash 字标落定。 |
| [鱼眼效果](https://motionboard.app/zh/recipes/fisheye-effect/) | 一双白红配色的滑板鞋放在街边台阶上，后面墙上是喷涂的 GRINDLINE 01 招牌。鱼眼突然打开，鞋向镜头鼓出来，砖墙、台阶和路面线条随着镜头沿台阶跟拍而弯曲；镜头甩回来，在鞋上变平，接着是 Grindline 字标。 |
| [全息效果](https://motionboard.app/zh/recipes/holographic-effect/) | 一张银色会员卡升入深色画面里的聚光灯并缓慢倾斜，粉彩彩虹带、细衍射线和几个星点从卡面滑过，棱镜徽标随之变色。卡片翻到更平静的背面，上面写着 Member since 2026 和 Tier: Founding，随后转正到左上，Prism 字标出现在右侧。 |

### 功能展示 (30)

| 配方 | 镜头 |
| --- | --- |
| [配件依次滑出排列动画](https://motionboard.app/zh/recipes/dispense-line-up/) | 配件从主体里逐个滑出排成一行，文案逐词同步出现，停留后对称收回。 |
| [光标自动放大效果](https://motionboard.app/zh/recipes/zoom-to-cursor/) | 镜头 0.4–0.8s 快推到要操作的元素，完成一次点击或输入后拉回全景。 |
| [形变转场](https://motionboard.app/zh/recipes/morph-transition/) | 同一个元素连续变形成下一个元素，代替切镜，整段没有硬切。 |
| [线框重排动画](https://motionboard.app/zh/recipes/wireframe-re-layout/) | 内容退成线框，线框 Flip 重排成新布局，各格依次填入新内容。 |
| [卡片翻转动画](https://motionboard.app/zh/recipes/card-flip-animation/) | 预览卡绕 Y 轴翻转 180°，背面是代码。 |
| [控件联动动画](https://motionboard.app/zh/recipes/control-driven-change/) | 控件（取色器、开关、调节盘）一到位，页面结果同帧变化，可分屏左控件右结果。 |
| [多人协作光标动画](https://motionboard.app/zh/recipes/multiplayer-cursor-animation/) | 多人协作光标动画让几个带名字的彩色光标同时在一块共享画布上操作：一个框选幻灯片，另一个留下评论并把幻灯片拖到新位置。 |
| [焦点跳转动画](https://motionboard.app/zh/recipes/focus-hop/) | 高亮块或焦点框随光标一格一停跳动，焦点框可取框内图标的颜色。 |
| [堆积清空动画](https://motionboard.app/zh/recipes/pile-up-and-clear/) | 任务、标签或事件逐个堆满画面，然后一次清空成一个结果状态。 |
| [输入框提示词轮播](https://motionboard.app/zh/recipes/prompt-carousel/) | 标题下一条线加厚成胶囊再变输入框，框内逐条打提示词并上下滚动。 |
| [动态文字排版](https://motionboard.app/zh/recipes/kinetic-typography/) | 动态文字排版是让运动、时间和位置承载含义的文字动画。这里参数句拆成单词落在错落的基线上，连接词按字母阶梯错开。 |
| [液态玻璃效果](https://motionboard.app/zh/recipes/liquid-glass-effect/) | 液态玻璃是一种半透明的界面材质，折射并放大背后的内容，边缘明亮并带色散。这里玻璃透镜在手机界面上移动，折射放大下方的内容。 |
| [地图标记动画](https://motionboard.app/zh/recipes/map-pin-animation/) | 地图标记动画里，定位钉回弹落在地图上，落点爆出一小团碎片。随后镜头拉远到全国，轨迹线划向下一座城市。 |
| [点阵动画](https://motionboard.app/zh/recipes/dot-matrix-animation/) | 点阵动画在由亮点和暗点组成的网格上表现运动。这里图形被量化到 LED 风格的圆形点阵屏上，旋转的每一帧都对齐到点阵。 |
| [撒花成功动画](https://motionboard.app/zh/recipes/confetti-success-animation/) | 撒花成功动画在点击或付款那一帧触发：线条、方块、圆点从接触点爆开，或确认图标回弹弹出并扩散同形描边。 |
| [光束效果](https://motionboard.app/zh/recipes/light-beam-effect/) | 几台笔记本在黑场里各自向外投出一束梯形光，光束里是它的 App 界面，光束摆动、交接，最后收成一束宽光，参数文字沿右侧斜边展开，笔记本合上。 |
| [滚动文字动画](https://motionboard.app/zh/recipes/scrolling-text-animation/) | 一整行口述文字从慢到快横向滚过画面，句尾的 m 被拖长并推近成巨大字形，整行随后压成一条竖线，展开成一个两行的短消息气泡，镜头拉远露出它所在的聊天窗口。 |
| [聊天对话动画](https://motionboard.app/zh/recipes/chat-animation/) | 镜头贴近对话栏：输入框里逐字打出 Make an invoicing dashboard for my freelance studio，发送后气泡弹出，AI 显示 Thinking…，三张工具卡依次转圈并打钩，回复逐词流出，同时镜头拉远，右边的预览从空白变成发票仪表盘，最后是 Mosaic 字标。 |
| [手机样机动画](https://motionboard.app/zh/recipes/phone-mockup-animation/) | 开场是键盘特写，Draft a reply to Maya 一个字母一个字母被打出来，按键随之亮起。一次长拉远露出立在杏色底上的手机，发出的气泡升起，回复逐行出现，一张邮件草稿卡片落下。手机转了几度、滑向左侧，最后是 Tern 字标。 |
| [歌词动画](https://motionboard.app/zh/recipes/lyrics-animation/) | 画面右侧是大字歌词，左侧是 Slow Tide 的专辑播放面板。当前行是纯白，周围的行更小、更暗、略带虚化；整叠歌词每 1.2 秒向上滚一行，唱到的字逐个变亮。接近结尾时，反应按钮放出爱心沿右侧边缘飘起，画面清空后出现 Cadence 字标。 |
| [流光文字效果](https://motionboard.app/zh/recipes/shimmer-text-effect/) | 用户发出提示词 Build a habit tracker with streaks，对话正中出现一行灰色的 Thinking…，一道白色光带从字母里扫过；标签依次换成 Planning screens… 和 Writing components…，流光不断，随后答案和一张小的应用预览卡片取代它，接着是 Quill 字标。 |
| [折线图动画](https://motionboard.app/zh/recipes/line-graph-animation/) | 白色营收图表里十二根柱子从基线长出。每根柱子在顶端缩成一个点，一条折线从左到右穿过各点，笔尖后面有柔和的填充，最后一个点上方的气泡数到 $184.2k，旁边弹出 +38% 标签。 |
| [柱状图动画](https://motionboard.app/zh/recipes/bar-chart-animation/) | 深色的基准测试图先画出坐标轴和网格线，四根灰色柱子（Model A 到 Model D）错开长出，数值数到 57.4%；Vector 柱最后长出，更高、蓝紫色，数到 71.8%，旁边有 +14.4 pts 的标签，接着是字标。 |
| [声波动画](https://motionboard.app/zh/recipes/sound-wave-animation/) | 点击圆形麦克风按钮，它展开成带实时声波、录音红点和计时器的胶囊，上方的转写文字逐词出现；胶囊随后收成一张笔记卡，三张音频播放卡叠进来，播放头扫过第一张，最后是 Echo 字标。 |
| [按键显示效果](https://motionboard.app/zh/recipes/keystroke-visualizer/) | 每执行一个快捷键，左下角就弹出对应的键帽。⌘ K 打开命令栏，两次 ↓ 把高亮下移两行，↵ 执行 Start Timer 并弹出提示条，接着是 Strata 字标。 |
| [仪表盘动画](https://motionboard.app/zh/recipes/dashboard-animation/) | 七张仪表盘卡片绕着 Loading analytics… 文字缓缓旋转，然后依次飞进 bento 网格。数字滚动，折线图画出，柱子长高，环形图扫过，网格清走后出现 Plinth 字标。 |
| [白板动画](https://motionboard.app/zh/recipes/whiteboard-animation/) | 一支马克笔在干净的白板上画出灯泡并在下面写 Idea，接着画箭头、带蓝色勾的清单和 Plan，再画箭头、火箭和 Ship，并在火箭外圈出红圈。画好的草图缩到上方，笔再写出 Ferry 的标志、字标和打字出来的标语。 |
| [箭头动画](https://motionboard.app/zh/recipes/arrow-animation/) | 浅灰底上是一个浅色的文档窗口。橙色马克笔先在 Ask Margin 外画一个椭圆，再从一段手写字画出箭头，接着用一条 S 形箭头指向评论徽标，在标题下画双下划线，再画一支箭头指向 Share，然后窗口缩小，下方出现 Margin 标识。 |
| [心跳动画](https://motionboard.app/zh/recipes/heartbeat-animation/) | 一条粉红色的心电图曲线带着发光的扫描头划过深色监护网格，右上角很大的 BPM 数字在每个波峰跳一下。心率从 72 升到 128 再恢复到 64，然后曲线缩进手机里的 Halo App 卡片，旁边是一枚黑色戒指，最后是 Halo 字标。 |
| [通知动画](https://motionboard.app/zh/recipes/notification-animation/) | 一台大尺寸手机停在锁屏上。记账 App 的三条通知依次落下，旧的叠到最新一条后面，叠起来的通知展开成列表，点一下打开 App。随后手机向左滑开，Tally 字标出现在它右边。 |

### 转场 (21)

| 配方 | 镜头 |
| --- | --- |
| [固定版式换肤动画](https://motionboard.app/zh/recipes/locked-layout-reskin/) | 布局位置不变，每 6–10 帧硬切换一套配色和字体。 |
| [玻璃水滴分离动画](https://motionboard.app/zh/recipes/glass-droplet-split/) | 玻璃片拉长成水滴，颈部收细断开，留下一颗圆珠；同类形式是色散玻璃环向中心收束。 |
| [方块波浪翻转](https://motionboard.app/zh/recipes/domino-wave/) | 方块波浪翻转（多米诺波浪）让一排物体按固定延迟依次做同一个动作，动作像波浪一样沿队列传递。这里 36 个方块依次翻转 90°，镜头沿队列平移。 |
| [匹配剪辑转场](https://motionboard.app/zh/recipes/match-cut-transition/) | 匹配剪辑转场把一个镜头换成另一个镜头，两个镜头在画面同一位置放一个匹配的物体，观众的视线不动。 |
| [遮挡闪白转场](https://motionboard.app/zh/recipes/wipe-flash-transition/) | 前景遮挡转场用一个虚焦的前景物体横扫遮满画面，藏住两个场景之间的切换。闪白版本则让中心光晕吹白后再换场。 |
| [无限缩放效果](https://motionboard.app/zh/recipes/infinite-zoom/) | 镜头钻进界面里的一张卡片，卡片里的预览铺满画面成为下一屏，连推四层后回到第一屏，首尾画面相同，可以循环播放。 |
| [翻页动画效果](https://motionboard.app/zh/recipes/flipbook-animation/) | 点击按钮后，白板里的 15 张卡片收成一本书，逐页翻动并越翻越快，然后全部炸开成一幅朝镜头漂来的 3D 拼贴，最后落在字标上。 |
| [波纹效果](https://motionboard.app/zh/recipes/ripple-effect/) | 标题停在一个发光的彩色环里，环轻轻起伏并向外放出几圈回波，接着环收缩，一圈圈同心环从中心向外展开，每个圈里露出下一个场景，最后落在产品上。 |
| [漏光转场](https://motionboard.app/zh/recipes/light-leak-transition/) | 一团橙、琥珀、洋红的柔光从画面一侧飘进来，在切点那一帧亮到近乎纯白，下一个界面从过曝里显影出来，连着两次，最后落到字标。 |
| [Smash Cut 硬切](https://motionboard.app/zh/recipes/smash-cut/) | 一个满是人群、光束和闪光的嘈杂画面，在一帧里硬切到纯黑，一行白字逐词打出来，随后绿色 LED 在字之间亮起，传感器浮出并缩成标志。 |
| [甩镜转场](https://motionboard.app/zh/recipes/whip-pan-transition/) | 白色无缝背景上，一台粉橘色笔记本的屏幕上写着 Hello Wren。它向左甩出，拖成一道水平的影子，屏幕不同的靛蓝色笔记本从右边甩进来并落定。第二次甩镜带来从上方看的合上的石墨色盖板，第三次带来 Wren 字标。 |
| [滑动转场](https://motionboard.app/zh/recipes/slide-transition/) | 标题下六个应用图标缩向标题，接着珊瑚色面板从右侧推入，带着 Folio 文档窗口，第一个场景同时被推向左边；第二块靛蓝面板带来答案卡片，第三次推入是 Folio 字标。 |
| [流程动画](https://motionboard.app/zh/recipes/process-animation/) | 一个大圆环的四个方位各有一个标签：Draft、Segment、Send、Measure。带短尾巴的圆点一站一站地走，每到一站弹出一张卡片：草稿邮件、受众筛选、定时发送、打开率。最后一张卡片收起后圆环用强调色合拢，接着是 Relay 字标。 |
| [Logo 轮播动画](https://motionboard.app/zh/recipes/logo-carousel/) | 标题 Connects to the tools you already use. 下面是两行白色集成卡片，一张一张升起入场；然后第 1 行向左、第 2 行向右恒速滚动，两侧柔和渐隐，最后出现 Hatch 字标。 |
| [工作流动画](https://motionboard.app/zh/recipes/workflow-animation/) | 一条细线在浅蓝色画面上画开。提示词胶囊打出 Rain on a tin roof, distant thunder，珊瑚红脉冲跑到深色的 Echo v3 卡片，按下 Generate，第二个脉冲到达输出卡片，波形升起，随后上下又分出两张输出卡片，最后是 Echo 字标。 |
| [像素转场](https://motionboard.app/zh/recipes/pixel-transition/) | 深色画面上一张白色统计卡片，四个数字在滚动。方块从左上到右下依次翻转，深色场景变成饱和的蓝色场景，出现标题 See what to improve next，随后是 Pylon 字标。 |
| [文字分割效果](https://motionboard.app/zh/recipes/split-text-effect/) | 白色画面里一个巨大的黑色单词 IMAGINE 从中间裂开；5 张图片卡片扇形叠起，从缝里升起，最上面一张被翻开 4 次，随后牌堆炸开，10 张卡片散落在单词上方和下方；两半合拢，单词变成 Imagine anything.，接着是 Tint 字标。 |
| [照片拼贴动画](https://motionboard.app/zh/recipes/photo-collage-animation/) | 11 张倾斜的照片卡片叠成紧凑的一堆，缓慢旋转并洗牌，然后飞向画面边缘，被画面裁掉一部分，标题 One prompt, a whole scene. 落在空出来的中央，接着是 Foley 字标。 |
| [Datamosh 效果](https://motionboard.app/zh/recipes/datamosh-effect/) | 深色的 Spool 编辑器里有日落预览和彩色时间线，画面降成粗糙的色块，同时一颗橙粉色大光球从左边扫进来。编辑器的像素沿着光球的路线融化、流成彩色拖影，直到干净的青绿色画面切进来，光球落在标题 Make it move. 上方，接着是 Spool 字标。 |
| [电视雪花屏效果](https://motionboard.app/zh/recipes/tv-static-effect/) | 昏暗客厅里的老电视播着灰色、冻结的视频通话。换台后整屏变成雪花，镜头推进屏幕直到机壳消失，画面翻滚一次，落到色彩丰富的 Relay 通话界面，最后是字标。 |
| [剪纸动画](https://motionboard.app/zh/recipes/paper-cutout-animation/) | 四份纸质文件滑入，落成一堆凌乱的纸。一条锯齿撕裂线从上到下穿过纸堆，两半拉开，露出奶油色界面和三个文件夹：Receipts 48、Invoices 12、Tax 2026。绿色纸对勾逐个盖上，标签写着 All sorted，接着 Tidy 的字母一个一个落下，下面是标语 Paperwork, sorted.。 |

### 结尾 (20)

| 配方 | 镜头 |
| --- | --- |
| [旋转 Logo 揭示动画](https://motionboard.app/zh/recipes/rotating-logo-reveal/) | 旋转 Logo 揭示动画让 3D 物体用长缓出旋转，停在轮廓正好是 logo 的角度，或产品的主视角。 |
| [元素汇聚 Logo 动画](https://motionboard.app/zh/recipes/converge-logo-reveal/) | 片尾把多个元素收拢、压缩成一个图标或 logo，位置始终在画面中心。 |
| [Logo 字标展开动画](https://motionboard.app/zh/recipes/logo-wordmark-reveal/) | logo 符号居中，字标从符号背后或中心向两侧展开，可带乱码定格。 |
| [色散文字效果](https://motionboard.app/zh/recipes/chromatic-aberration-text-effect/) | 色散文字让字母的红、绿、蓝通道错开，每条边缘都带彩色重影。这里字标的局部字母被拉长，阶跃式扭曲后回正。 |
| [线条绘制 logo 动画](https://motionboard.app/zh/recipes/line-drawing-logo-animation/) | 低角度微距镜头在纸面上跟着绘图笔移动：先画圆环和经线，再画出每个字母的骨架，粗笔描实后硬切到正面标志，标志虚化，日期和网址逐字打出。 |
| [模糊文字动画](https://motionboard.app/zh/recipes/blur-text-animation/) | 黑场上的大字逐词从重度模糊里变清楚，一行逐词虚化散去，下一行接着出现，背后虚化的写作应用界面随着「对焦」一句变清楚，最后标语变清楚，产品标志落在它下面。 |
| [片尾字幕](https://motionboard.app/zh/recipes/rolling-credits/) | 黑底上一整列字幕向上升起：分组标题下带一小段薄荷绿横条，每组后面是在中缝两侧分开的职位和名字。字幕匀速滚动，随后减速停下，Release 3.0 一行、Juniper 符号和字标停在画面正中。 |
| [贴纸动画](https://motionboard.app/zh/recipes/sticker-animation/) | 一块合上的石板色笔记本盖板放在白底上，十二枚模切贴纸一枚接一枚落下，每枚接触时压扁一下并留下柔和的阴影，直到盖板几乎被盖满。最后拍上来一张白色卡片，上面是 Nimbus 的标志、字标和标语，然后静止。 |
| [流星动画](https://motionboard.app/zh/recipes/shooting-star-animation/) | 蓝黑底上，一个带长拖尾的亮点沿曲线路径飞行，经过时点亮 see、hear、understand、create 四个词，然后沿对角线划过画面，爆开成 Orbit 标记，再落成字标和标语。 |
| [应用图标动画](https://motionboard.app/zh/recipes/app-icon-animation/) | 一个很大的光泽计算器图标从下方升起，落稳时左边被画面裁掉三分之一，缓慢漂移，一道光带扫过图标表面。小标题和两行标题在它旁边淡入，然后图标滑到中央，缩小成 Tally 字标里的标志。 |
| [发光 Logo 动画](https://motionboard.app/zh/recipes/glow-logo-animation/) | 纯黑画面上，副标题 Series 3 独自升起一团由红到紫的柔和光晕。它下滑到自己的位置，Pulse 标志和字标从上方升起，接着引导语 Introducing 和标语 Know your heart. 出现，字卡最后保持静止。 |
| [Logo 片尾动画](https://motionboard.app/zh/recipes/logo-outro/) | 符号单独出现，字标从符号里滑出，组成带标语的字标组合并停留。之后字母从最后一个往前逐个落下，符号缩成一点，画面切黑。 |
| [对勾动画](https://motionboard.app/zh/recipes/checkmark-animation/) | 电视设置界面的标题是 Setting up Halo，一个流媒体盒子图标带着脉冲圈，状态行是 Connecting to Living Room…。图标变成一个大绿圆，对勾画出，一个光圈扩散出去，状态行换成 You're all set，最后是 Halo 字标。 |
| [二维码动画](https://motionboard.app/zh/recipes/qr-code-animation/) | Tide 的浅色结束卡：左边是标志、名字、两行文案和两个商店按钮，右边是一张大的白色卡片。二维码的三个角先落下，其余的点沿对角线填满，Tide 标志在中心弹出，一道扫描光从上到下扫过一次，然后整张卡片定住。码是真的，能打开 motionboard.app；原片 Linear 的卡片是静态的，所以这个搭起来的过程是我们自己的重现。 |
| [敬请期待动画](https://motionboard.app/zh/recipes/coming-soon-animation/) | 黑底上有淡淡的点阵网格，等宽字体的预告打出 NEW KESTREL 和 COMING 2027，每个字母落定前先闪过几个随机字形。停顿后文字故障抖动一次，Kestrel 的 Logo 出现在上方，下面打出 kestrel.app/waitlist 一行小字。 |
| [粒子 Logo 动画](https://motionboard.app/zh/recipes/particle-logo-animation/) | 黑场里，一个由蓝紫色细小粒子组成的球体旋转、收紧，随后向内收拢，沿螺旋汇入一颗四角星标志。粒子交叉淡化成清晰的矢量标志，标志向左滑动，名字 Halcyon 和标语随后出现。 |
| [按钮点击动画](https://motionboard.app/zh/recipes/button-click-animation/) | 白底上依次硬切出三个单词：Design. Build. Launch.。一个很大的蓝色 Publish 按钮放大进入，光标箭头滑到按钮上，点击让按钮压扁并扩出涟漪，标签先变成加载圈，再变成对勾加 Live，最后是 Plume 字标。 |
| [故障效果](https://motionboard.app/zh/recipes/glitch-effect/) | 深色的 Vanta 威胁监控面板上有绿色状态点、实时折线图和三张统计卡。随后画面分几次短爆发崩坏：横向条带左右滑动，矩形色块闪出青、品红和白色，其中一帧掉成全黑。面板崩成黑屏，Vanta 字标以故障方式闪入并干净落定。 |
| [胶片颗粒效果](https://motionboard.app/zh/recipes/film-grain-effect/) | 沙漠公路日落和一辆老式敞篷车，被做成老胶片的样子：颗粒、抖动、闪烁、灰尘和一条游走的划痕。标题 MARLOW presents 在天空上淡入淡出，一块烧灼从右边缘扩大并把画面烧成全白，Marlow 字标在暗色胶片片头上落定。 |
| [CRT 效果](https://motionboard.app/zh/recipes/crt-effect/) | 黑屏先亮起一条亮线，再展开成琥珀色终端。一条部署命令敲出，进度条填满，两行打勾结果出现，画面上有扫描线和柔光。随后画面收成一条线、一个光点，Termloop 字标在暗玻璃上亮起。 |

<!-- recipes:end -->

## 网站

网站使用 TanStack Start，构建时预渲染成静态 HTML，部署在 Cloudflare Workers。

```sh
npm install
npm run dev        # http://127.0.0.1:3000
npm run build      # 生成配方文件，预渲染所有页面，写入 sitemap.xml
npm run deploy     # 构建后执行 cf deploy
```

`scripts/site/recipes.mjs` 在每次 dev 和 build 之前运行。它根据 `content/collections/recipes/` 里的配方文件生成给 Agent 读的配方文件，网站用 `public/r/`，skill 用 `skills/motionboard/recipes/`，并把 `source/` 复制到 `public/source/`。

影片和封面放在 R2，地址是 https://media.motionboard.app。源文件放在 `media/`（不进 git），用 `scripts/site/upload-media.sh [file ...]` 上传。复制、点赞和想要的计数存在 D1，本地首次运行需执行 `npx wrangler d1 migrations apply DB --local`。

## 许可证

MIT，见 [LICENSE](LICENSE)。`source/` 里的复刻是原创作品。原片归各自所有者，网站只在复刻旁边展示很短的参考片段。详见 [NOTICE](NOTICE)。
