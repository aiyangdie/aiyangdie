![艾阳 aiyangdie · 支付商户合规、微信生态、AI 应用与全栈开发](assets/banner.jpg)

你好，我是**艾阳**。我专注于**商户合规、微信支付和小程序开发**。

一笔订单可能散落在聊天记录、支付流水和售后工单里。我做的工具帮商户把这些记录对起来，弄清申诉还缺哪些凭证、付款有没有成功、退款该退到哪里。

[试用申诉助手](https://appeal.aikex.ink) · [代表项目](#代表项目) · [全部公开项目](#全部公开项目) · [怎么合作](#怎么合作)

## 代表项目

<table>
<tr>
<td width="38%" valign="middle"><a href="https://github.com/aiyangdie/merchant-appeal"><img src="assets/profile-appeal.jpg" alt="商户申诉助手 · 整理对话、票据和待补材料" width="100%"></a></td>
<td width="62%" valign="middle">
<h3><a href="https://github.com/aiyangdie/merchant-appeal">商户申诉助手</a></h3>
<p><strong>收到平台通知，先核对材料。</strong> 助手结合 AI 和规则，从对话中提取行业、违规类型和交易信息，列出已有凭证与待补材料，生成申诉说明草稿。</p>
<a href="https://appeal.aikex.ink">在线试用</a> · <a href="https://github.com/aiyangdie/merchant-appeal/blob/main/server/knowledgeBase.js">材料清单生成逻辑</a>
</td>
</tr>
<tr>
<td width="38%" valign="middle"><a href="https://github.com/aiyangdie/independent-mall"><img src="assets/profile-checkout.jpg" alt="独立商城 · 核对商品订单与微信支付回执" width="100%"></a></td>
<td width="62%" valign="middle">
<h3><a href="https://github.com/aiyangdie/independent-mall">独立商城</a></h3>
<p><strong>防止重复下单，核对微信支付结果。</strong> 顾客重复提交时，系统会识别已有订单。支付通知迟迟没到时，可主动向微信查单。社区版默认模拟支付，接入微信扫码支付需配置商户参数。</p>
<a href="https://github.com/aiyangdie/independent-mall/blob/main/src/Checkout/Checkout.php">下单逻辑</a> · <a href="https://github.com/aiyangdie/independent-mall/blob/main/src/Payment/WechatPaymentGateway.php">微信支付实现</a>
</td>
</tr>
<tr>
<td width="38%" valign="middle"><a href="https://github.com/aiyangdie/locker-service-portal"><img src="assets/profile-locker.jpg" alt="储物柜会员服务 · 按原收款记录退款" width="100%"></a></td>
<td width="62%" valign="middle">
<h3><a href="https://github.com/aiyangdie/locker-service-portal">储物柜会员服务</a></h3>
<p><strong>一次退款，可能对应多笔收款。</strong> 会员通过 H5 或微信小程序申请退款。审核通过后，后台按原收款记录逐笔退款。驳回时，系统恢复会员余额和每笔收款的可退额度。</p>
<a href="https://github.com/aiyangdie/locker-service-portal/blob/main/backend/src/main/java/cn/locker/WechatRefunds.java">退款处理</a> · <a href="https://github.com/aiyangdie/locker-service-portal/blob/main/backend/src/test/java/cn/locker/PaymentFlowTest.java">支付与退款测试</a>
</td>
</tr>
</table>

> 申诉助手提供材料整理和规则梳理。申诉由商户核实后自行提交，审核结果由平台决定。

### 其他代表作

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/aiyangdie/sms-verify-kit"><img src="assets/profile-sms.jpg" alt="短信验证工具包 · 手机验证消息与安全锁" width="100%"></a>
<p><strong><a href="https://github.com/aiyangdie/sms-verify-kit">短信验证工具包</a></strong></p>
接入阿里云号码认证，支持登录、注册和手机绑定。提供四种语言的 SDK 和 HTTP 网关。
</td>
<td width="34%" valign="top">
<a href="https://github.com/aiyangdie/lan-share"><img src="assets/profile-lan.jpg" alt="LanShare · 手机与电脑双向传输文件" width="100%"></a>
<p><strong><a href="https://github.com/aiyangdie/lan-share">LanShare</a></strong></p>
手机与电脑在同一局域网互传文件，支持网页、Windows 和 Android。<a href="https://aiyangdie.github.io/lan-share/">项目主页</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/aiyangdie/mc-aikex-ink"><img src="assets/profile-voxel.jpg" alt="像素方块世界 · 方块小岛与瀑布" width="100%"></a>
<p><strong><a href="https://github.com/aiyangdie/mc-aikex-ink">像素方块世界</a></strong></p>
用 Three.js 渲染体素世界，通过 WebSocket 同步玩家和方块变化。<a href="https://mc.aikex.ink">进入游戏</a>
</td>
</tr>
</table>

## 怎么合作

如果你需要开发商户工单系统、接入微信支付，或搭建小程序和管理后台，欢迎联系我。合作时先确认业务流程、接口条件和验收标准，再联调、部署，交接代码与维护说明。

**邮箱**　[aike1015@qq.com](mailto:aike1015@qq.com)

来信可以先写清楚业务场景、现在卡在哪一步、希望系统做什么。涉及订单或客户信息时，请先脱敏。

## 全部公开项目

按用途展开查看源码和演示。Fork 与筹备中的项目单独列出。[在 GitHub 浏览全部仓库](https://github.com/aiyangdie?tab=repositories)

<details>
<summary><strong>商户服务、支付与电商</strong></summary>

![商户服务与电商 · 从收银、打包到手机查价](assets/profile-commerce.jpg)

| 项目 | 用途与入口 | 技术 |
| --- | --- | --- |
| [merchant-appeal](https://github.com/aiyangdie/merchant-appeal) | 从商户对话提取申诉信息，生成材料清单和说明草稿。[试用助手](https://appeal.aikex.ink) | React · Node.js |
| [independent-mall](https://github.com/aiyangdie/independent-mall) | 商品、购物车、订单、微信扫码支付与售后退款。 | PHP 8.2+ |
| [locker-service-portal](https://github.com/aiyangdie/locker-service-portal) | 储物柜会员中心、订单查询、原路退款和客服工单。 | Spring Boot · MySQL · 微信小程序 |
| [sms-verify-kit](https://github.com/aiyangdie/sms-verify-kit) | 短信验证码发送与核验，提供多语言 SDK、命令行和网关。 | PHP · Node.js · Python · Go |
| [PhonePriceVista](https://github.com/aiyangdie/PhonePriceVista) | 把批发报价单做成按品牌、机型和规格筛选的比价页。[比价页](https://phone.aikex.ink) · [Pages](https://aiyangdie.github.io/PhonePriceVista/) | React · TypeScript |

</details>

<details>
<summary><strong>微信生态、移动应用与管理系统</strong></summary>

![微信生态与移动应用 · 视频、消息和日程管理](assets/profile-mobile.jpg)

| 项目 | 用途与入口 | 技术 |
| --- | --- | --- |
| [KnowledgeLinkerX](https://github.com/aiyangdie/KnowledgeLinkerX) | 用二维码集中展示微信小程序、QQ 小程序和公众号。[导航页](https://knowledge.aikex.ink) | HTML · CSS |
| [douyin-app](https://github.com/aiyangdie/douyin-app) | 竖屏短视频应用，支持本地播放、视频上传和后台审核。 | Expo · React Native · SQLite |
| [ai_toolkit](https://github.com/aiyangdie/ai_toolkit) | 在手机上做单位换算、记笔记、跟踪习惯和格式化 JSON。 | Flutter · Hive |
| [student-course-system](https://github.com/aiyangdie/student-course-system) | 教务管理演示，涵盖排课、选课名额、退课与成绩管理。 | Spring Boot · Vue · MySQL |
| [WexOpen](https://github.com/aiyangdie/WexOpen) | 带图形界面的 Windows 微信启动工具，可选择启动数量。 | Python |
| [wechat-dual-open](https://github.com/aiyangdie/wechat-dual-open) | 轻量版 Windows 微信双开启动器。 | C · Win32 |

</details>

<details>
<summary><strong>局域网互传、设备与开发工具</strong></summary>

![开发工作台 · 电脑、开发板和无线设备](assets/profile-devices.jpg)

| 项目 | 用途与入口 | 技术 |
| --- | --- | --- |
| [lan-share](https://github.com/aiyangdie/lan-share) | 同一局域网下的设备发现与文件互传。[项目主页](https://aiyangdie.github.io/lan-share/) | Node.js · Electron · Android |
| [internal-chat](https://github.com/aiyangdie/internal-chat) | 浏览器点对点聊天与分块文件传输。[打开聊天](https://chat.aikex.ink) | WebRTC · WebSocket |
| [gj-adb-bridge](https://github.com/aiyangdie/gj-adb-bridge) | 在 Windows 本机连接网页工具与 Android 无线调试服务。 | C# · WebSocket |
| [xiaozhi-kit](https://github.com/aiyangdie/xiaozhi-kit) | 用命令行或网页控制台查看 ESP32 设备、串口日志和配网状态。 | Python · FastAPI · React |
| [cursor-boost](https://github.com/aiyangdie/cursor-boost) | 分析 Cursor 运行日志，定位配置、缓存和工作区问题。 | Python · PowerShell |
| [SysPulse](https://github.com/aiyangdie/SysPulse) | 查看电脑硬件负载，测试 CPU、内存和磁盘性能。 | Python · Rich |
| [train-monitor](https://github.com/aiyangdie/train-monitor) | 跟踪 GPU、训练进程、日志进度和模型检查点。 | Python · Tkinter |
| [wifi-speed-test](https://github.com/aiyangdie/wifi-speed-test) | 查看 Wi-Fi 信息，测试网络延迟、上传和下载速度。 | Python · Tkinter |
| [Computer-Auto-Installation-Tools](https://github.com/aiyangdie/Computer-Auto-Installation-Tools) | 合并批处理脚本，管理 WinGet 清单和软件批量安装。 | Batch · Python |
| [DropIt-Advanced-Profiles](https://github.com/aiyangdie/DropIt-Advanced-Profiles) | 给 DropIt 配置按文件类型归档的规则。[规则下载页](https://dropit.aikex.ink) | INI |
| [yourusername-pony-swf-player](https://github.com/aiyangdie/yourusername-pony-swf-player) | 在本地打开 SWF 文件，也可通过 Ruffle 播放。 | Python · Tkinter |

</details>

<details>
<summary><strong>AI 应用与内容工具</strong></summary>

![AI 与内容工具 · 文档、模型与知识整理](assets/profile-ai.jpg)

| 项目 | 用途与入口 | 技术 |
| --- | --- | --- |
| [-ContractAI](https://github.com/aiyangdie/-ContractAI) | 选择模板、填写合同要素，用 Gemini 生成多语言草稿并导出 Markdown。 | React · TypeScript |
| [CodeCraft-AI-](https://github.com/aiyangdie/CodeCraft-AI-) | 介绍 AI 编程助手的静态页面，支持复制提示词。[展示页](https://codecraft.aikex.ink) | HTML · JavaScript |
| [ziwei-ai](https://github.com/aiyangdie/ziwei-ai) | 基于 iztro 排盘，提供 AI 问答和本地解读。[演示](https://aiyangdie.github.io/ziwei-ai/) | React · Cloudflare Pages |
| [ziwei-chat](https://github.com/aiyangdie/ziwei-chat) | 紫微排盘、格局识别、合盘与典籍检索。 | Next.js · TypeScript |

</details>

<details>
<summary><strong>浏览器工具与展示页</strong></summary>

![浏览器工具 · 图片压缩、书签和网页处理](assets/profile-browser.jpg)

| 项目 | 用途与入口 | 技术 |
| --- | --- | --- |
| [QuickCompress](https://github.com/aiyangdie/QuickCompress) | 在浏览器里批量压缩图片，多个文件打包成 ZIP。[压缩图片](https://compress.aikex.ink) | JavaScript · JSZip |
| [ictupian](https://github.com/aiyangdie/ictupian) | 与 QuickCompress 共用同一套前端实现的图片压缩站。[另一入口](https://img.aikex.ink) | JavaScript · Web Worker |
| [qrcode](https://github.com/aiyangdie/qrcode) | 把网址生成二维码并下载为 PNG。[生成二维码](https://qr.aikex.ink) | QRCode.js |
| [Bookmark-Validator](https://github.com/aiyangdie/Bookmark-Validator) | 读取浏览器导出的书签文件，逐条检查链接能否连接。[检查书签](https://bookmark.aikex.ink) | JavaScript · Fetch |
| [Dynamic-Background-Navigator](https://github.com/aiyangdie/Dynamic-Background-Navigator) | 按类别展示常用网站的拟态风格导航页。[网址导航](https://nav.aikex.ink) | HTML · CSS |
| [-Xin-Qing-Yi-Zhan](https://github.com/aiyangdie/-Xin-Qing-Yi-Zhan) | 心情驿站 React 版，可切换语句和主题。[打开](https://xinqing.aikex.ink) | React · Tailwind CSS |
| [Mood-Station-H5-Version](https://github.com/aiyangdie/Mood-Station-H5-Version) | 心情驿站轻量网页版，记住上次选择的主题。[打开](https://mood.aikex.ink) | HTML · JavaScript |
| [Zodiac-Showcase](https://github.com/aiyangdie/Zodiac-Showcase) | 按四种元素展示十二星座，带流星背景动画。[展示页](https://zodiac.aikex.ink) | HTML · CSS · JavaScript |

</details>

<details>
<summary><strong>游戏与互动体验</strong></summary>

![游戏与互动体验 · 卡丁车、赛道与手柄](assets/profile-games.jpg)

| 项目 | 用途与入口 | 技术 |
| --- | --- | --- |
| [mc-aikex-ink](https://github.com/aiyangdie/mc-aikex-ink) | 支持多人房间和世界存档的浏览器体素沙盒。[联机入口](https://mc.aikex.ink) · [Pages](https://aiyangdie.github.io/mc-aikex-ink/) | Three.js · Node.js |
| [neon-kart](https://github.com/aiyangdie/neon-kart) | 俯视角竞速游戏，支持双人联机与 Windows 桌面版。[开跑](https://aiyangdie.github.io/neon-kart/) | JavaScript · PeerJS · Electron |
| [wilderness-survival](https://github.com/aiyangdie/wilderness-survival) | 荒野生存，分别维护 2D 经典版和第三人称 3D 版。[选择版本](https://aiyangdie.github.io/wilderness-survival/) | Canvas · Three.js |
| [cf-game](https://github.com/aiyangdie/cf-game) | 浏览器第一人称游戏，包含波次挑战、自制音效和成长存档。[试玩](https://aiyangdie.github.io/cf-game/) | Three.js · Web Audio |
| [wechat-whack-a-mole](https://github.com/aiyangdie/wechat-whack-a-mole) | 微信打地鼠小游戏，随机出现、点击计分、本地保存最高分。[项目页](https://mole.aikex.ink) | 原生微信小程序 |
| [feiji](https://github.com/aiyangdie/feiji) | 太空街机游戏，随得分改变难度。[试玩](https://feiji.aikex.ink) | Canvas |
| [retro-games-hub](https://github.com/aiyangdie/retro-games-hub) | 支持键盘与触屏操作的复古贪吃蛇。[游戏厅](https://games.aikex.ink) | Canvas |
| [honor-zone](https://github.com/aiyangdie/honor-zone) | 使用第三方数据对比四个平台的英雄战力，另有本地排行榜演示。 | Flask · MySQL · Redis |

</details>

<details>
<summary><strong>Fork 与学习参考</strong></summary>

![Fork 与学习参考 · 从笔记到代码分支](assets/profile-forks.jpg)

以下仓库均为 Fork，原项目和作者信息见各仓库的上游链接。

| 项目 | 用途 | 技术 |
| --- | --- | --- |
| [MakeMyClip](https://github.com/aiyangdie/MakeMyClip) | 商品主图视频制作工具，包含片段分析、解说词生成与剪辑导出。 | Python |
| [file-transfer-go](https://github.com/aiyangdie/file-transfer-go) | 用取件码连接两端，支持文件传输与屏幕共享。 | Go · Next.js · WebRTC |
| [minimind](https://github.com/aiyangdie/minimind) | 小型语言模型的预训练、指令微调、LoRA 和偏好优化。 | Python · PyTorch |
| [minimind-v](https://github.com/aiyangdie/minimind-v) | 在语言模型上加入视觉编码和投影层，训练图文对话模型。 | Python · PyTorch |
| [MiniMind-in-Depth](https://github.com/aiyangdie/MiniMind-in-Depth) | 从分词器到模型蒸馏的 MiniMind 中文源码教程。 | Markdown |
| [spec-kit](https://github.com/aiyangdie/spec-kit) | 为 AI 编程工具提供项目规范、模板和工作流。 | Python |
| [tubatoolsPlugin](https://github.com/aiyangdie/tubatoolsPlugin) | 图吧工具箱社区插件、元数据检查与硬件报告。 | Python |

</details>

<details>
<summary><strong>筹备项目与旧主页</strong></summary>

![筹备项目与旧主页 · 浏览器原型与设计草图](assets/profile-concepts.jpg)

| 项目 | 用途 | 状态 |
| --- | --- | --- |
| [env-installer](https://github.com/aiyangdie/env-installer) | 跨平台开发环境安装器的设计计划。 | 仅项目说明 |
| [NovaBrowser](https://github.com/aiyangdie/NovaBrowser) | 浏览器隐私设置与权限管理的设计构想。 | 仅项目说明 |
| [aiyangtongxue](https://github.com/aiyangdie/aiyangtongxue) | 保留旧用户名的个人主页说明。 | 仅项目说明 |

</details>

<details>
<summary><strong>我的开发经历</strong></summary>

- **2025 年春季**　从微信打地鼠、贪吃蛇和图片压缩工具起步，随后做了手机报价页和装机工具。
- **2025 年下半年**　通过 MiniMind 学习模型训练与微调，尝试用 Gemini 生成多语言合同草稿。
- **2026 年 2 月起**　开始做商户申诉助手，把对话里的交易信息和凭证整理成清单。后来陆续做了短信验证工具包、独立商城和储物柜会员服务。
- **业余时间**　用 LanShare 解决手机和电脑互传文件的问题，也在尝试用 Three.js 做多人联机游戏。

</details>

---

[联系我](mailto:aike1015@qq.com) · [查看全部仓库](https://github.com/aiyangdie?tab=repositories) · [回到代表项目](#代表项目)
