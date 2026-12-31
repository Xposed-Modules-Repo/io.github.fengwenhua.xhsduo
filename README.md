# XHS Duo

> [!IMPORTANT]
> **XHS Duo 安装包获取方式**
>
> 正式签名 APK 可从 [GitHub Releases](https://github.com/Xposed-Modules-Repo/io.github.fengwenhua.xhsduo/releases/latest) 下载并免费试用。正式激活赞助金额为 **29.9 元**。购买前请在「激活」页点击「测试服务器连接」，确认成功后扫码添加 **江南小虫虫**，备注 **「小红书」** 联系作者购买激活。
>
> **同一设备免费试用一次，连续 2 小时，仅包含首页主导航适配。** 图文详情、视频、自定义顶栏和状态区属于正式授权功能。
>
> **授权使用声明：** 经确认存在破解、恶意篡改或绕过授权的行为，将回收相关激活码并撤销授权，包含已付费的授权。法律另有规定的除外。
>
> <a href="previews/support-wechat.png"><img src="previews/support-wechat.png" alt="江南小虫虫的微信赞助二维码" width="240"></a>

小米 18 Fold 的小红书界面适配模块。支持内外屏横竖布局、悬浮玻璃导航、图文与视频操作栏。

## 免费试用与正式激活

| 功能 | 免费试用 | 正式激活 |
| --- | --- | --- |
| 内外屏横竖屏主导航（底部或右侧玻璃导航、滑选、切换标签及发布入口） | 支持 | 支持 |
| 自定义顶栏、时间、电量与信号圆环、系统状态栏适配 | 保留小红书和系统的原生样式 | 支持 |
| 图文详情分栏及互动栏、视频控制栏与虚化、搜索和作者主页等页面适配 | 保留原生布局 | 支持 |
| 授权时长 | 同一设备免费领取一次，连续 2 小时 | 永久激活 |

**领取试用**

1. 安装模块并在 LSPosed 启用小红书作用域，先打开小红书完成设备登记。
2. 返回 XHS Duo 的「激活」页，点击「免费试用 2 小时」，完成联网验证后即可体验。
3. 从领取成功开始连续计时，可在激活页查看试用剩余时间。同一设备重新领取、重装或升级 Duo 都沿用首次截止时间，到期后自动恢复原生界面。

**正式激活**

1. 在 XHS Duo 的「激活」页点击「测试服务器连接」，确认连接成功后，再联系作者购买正式激活。
2. 打开小红书完成设备登记，返回「激活」页点击「复制授权请求」，将完整请求发送给作者。
3. 粘贴作者提供的授权包，再次测试服务器连接，成功后点击激活。

旧版离线激活码需要联系作者确认迁移并获取新版授权包。

## 版本发布说明

**最新更新 · 0.1.145 · 2027-01-01（北京时间）**

- 新增小红书 9.60.2（9602904）适配。
- 首页频道、市集快捷操作与消息页适配外屏右栏，调整作者主页返回键和搜索入口。
- 修复笔记图片左侧被裁、相册页码不全和贴纸偏移，减少退出笔记、切换视频时的画面跳动。
- 消息列表避开横屏镜头，修复部分设置页底部留白。
- 外屏正竖和倒竖默认使用右侧导航。需要底栏时，可在「常规」关闭「外屏竖屏右侧栏」。
- 按住导航项即可预览，松手再切页。改善慢拖和跨多个标签点按时的停顿。
- 新增默认开启的「弱化背景对比」，并在关于页加入微信 Duo。

[下载 0.1.145 正式版 APK](https://github.com/Xposed-Modules-Repo/io.github.fengwenhua.xhsduo/releases/download/146-0.1.145/XHS-Duo-0.1.145.apk) · [SHA-256 校验文件](https://github.com/Xposed-Modules-Repo/io.github.fengwenhua.xhsduo/releases/download/146-0.1.145/XHS-Duo-0.1.145.apk.sha256)

[查看全部版本的更新时间与更新内容](CHANGELOG.md)

## 安装

- **仅适用于小米 18 Fold**。已适配 Android 版小红书 9.56.0（9560805）、9.58.0（9580807、9580905）、9.58.1（9581801）、9.59.0（9590803）、9.59.3（9593803）、9.60.1（9601801）及 9.60.2（9602904）。模块设置页可查看已适配的具体版本和构建号。
- 按上方公告获取 APK，安装后在 LSPosed API 102 管理器启用模块。
- 每个版本首次打开独立应用时会显示软件使用声明，阅读五秒后可确认关闭。
- 按上方「免费试用与正式激活」步骤领取试用或激活。也可通过作者微信反馈使用问题。

## LSPosed 作用域

- **小红书（`com.xingin.xhs`，必选）**。模块在小红书内适配折叠屏布局、玻璃导航和图文、视频操作栏。勾选后重新打开小红书。
- **系统界面（`com.android.systemui`，建议勾选）**。HyperOS 的状态栏、通知和控制中心由系统界面独立绘制。勾选后可以减少自定义时间和圆环启用时，原生时钟、信号、电量在小红书上方转场闪现。仅在适配已开启、小红书位于前台且屏幕解锁时隐藏相关图标。展开后的系统面板可照常使用。内屏默认隐藏顶部多任务三点，点按顶部中央仍可打开菜单。离开小红书时恢复系统图标。
- 修改「系统界面」作用域后需要重新加载 SystemUI，重启手机即可生效。只勾选小红书仍可使用界面适配，部分系统面板转场可能闪过原生图标。

## 效果预览

以下实拍保留原有布局。新版外屏竖屏默认使用右侧栏，关闭后可使用图中的底栏。

以下为正式授权功能的效果预览，截图来自运行 XHS Duo 0.1.47 的小米 18 Fold，均已添加对应姿态的设备外框。点击截图可查看大图。

### 首页与玻璃导航

竖屏的悬浮导航位于底部，横屏移到右侧。沿导航拖动时，选中区域会跟随手指移动。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="previews/cover-portrait-home-framed.webp"><img src="previews/cover-portrait-home-framed.webp" alt="外屏竖屏首页与底部玻璃导航" width="270"></a> | <a href="previews/inner-portrait-home-framed.webp"><img src="previews/inner-portrait-home-framed.webp" alt="内屏竖屏首页与底部玻璃导航" width="270"></a> |
| 横屏 | <a href="previews/cover-landscape-home-framed.webp"><img src="previews/cover-landscape-home-framed.webp" alt="外屏横屏首页与右侧玻璃导航" width="370"></a> | <a href="previews/inner-landscape-home-framed.webp"><img src="previews/inner-landscape-home-framed.webp" alt="内屏横屏首页与右侧玻璃导航" width="370"></a> |

<details>
<summary>查看内屏横屏拖动导航的瞬间</summary>

<a href="previews/inner-landscape-home-drag-framed.webp"><img src="previews/inner-landscape-home-drag-framed.webp" alt="拖动时，右侧导航及玻璃选中区域放大" width="740"></a>

</details>

### 图文详情

横屏左侧看图，右侧阅读正文和评论，可拖动中间的分隔线调整宽度。竖屏从底部操作栏点赞、收藏和查看评论。外屏横屏右上角显示返回和转发。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="previews/cover-portrait-note-framed.webp"><img src="previews/cover-portrait-note-framed.webp" alt="外屏竖屏图文详情，玻璃操作栏悬浮在底部" width="270"></a> | <a href="previews/inner-portrait-note-framed.webp"><img src="previews/inner-portrait-note-framed.webp" alt="内屏竖屏图文详情，图片和正文纵向排列" width="270"></a> |
| 横屏 | <a href="previews/cover-landscape-note-framed.webp"><img src="previews/cover-landscape-note-framed.webp" alt="外屏横屏图文详情，右上角显示返回和转发" width="370"></a> | <a href="previews/inner-landscape-note-framed.webp"><img src="previews/inner-landscape-note-framed.webp" alt="内屏横屏图文详情，左侧图片和右侧正文及互动按钮" width="370"></a> |

### 视频播放

横竖屏的视频操作都集中在右侧。外屏横屏播放时，返回和搜索在右上角，转发与点赞、收藏和评论排在右侧。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="previews/cover-portrait-video-framed.webp"><img src="previews/cover-portrait-video-framed.webp" alt="外屏竖屏视频与右侧操作栏" width="270"></a> | <a href="previews/inner-portrait-video-framed.webp"><img src="previews/inner-portrait-video-framed.webp" alt="内屏竖屏视频与右侧操作栏" width="270"></a> |
| 横屏 | <a href="previews/cover-landscape-video-framed.webp"><img src="previews/cover-landscape-video-framed.webp" alt="外屏横屏视频，右上角显示返回和搜索，右侧展示互动操作" width="370"></a> | <a href="previews/inner-landscape-video-framed.webp"><img src="previews/inner-landscape-video-framed.webp" alt="内屏横屏视频，右侧显示状态圆环及操作图标" width="370"></a> |
