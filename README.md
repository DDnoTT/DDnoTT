# gal-XIVRepo

由 D_DNO 个人维护的 Dalamud 插件仓库（仅发布编译产物，不含源码）。

插件名：**gal-XIV**。

在好友名单中显示我对好友的好感度，并在游戏原生好友页上叠加显示。

<img src="images/icon.png" width="160" alt="gal-XIV">

## 主要功能

- 在游戏原生好友页上叠加显示好友好感度
- 旧版 `/fa` 好友好感度窗口保留为 `/fa old` 兼容入口
- `Q 版悬浮窗` 现在是 `/fa` 主窗口：外圈空白透明，动态读取真实好友和好感度；默认使用新版新图底图，好友列表叠在最上层，设置页或 `/fa chibi old` 可切回老板（原版米色纸张背景）
- 新版右下角信封点击后会翻开折页，打开后才弹出星星 / 圆形 / 三叶草收藏夹图标，再点信封空白处收起；提示、设置页面保持原样
- 好友列表支持搜索、翻页、刷新，全部好友都能看；每页 5 位
- 标题栏「提示」显示获取好感度方法；「设置」管理原生好友页叠加、好感度横幅、磨砂玻璃、激活码
- 右键好友可加入星星 / 圆形 / 三叶草收藏夹；点击「收藏夹图标」里的图标只查看该收藏夹，再点一次恢复全部
- 支持右键编辑好感度（需激活码）和 519/998 抽奖；旧版 `/fa` 窗口保留 `/fa old` 兼容入口
- 窗口可从上方标题区右侧、左侧、右侧和底部空白纸面拖动；改「Q 版窗口缩放」时松手后应用，避免抖动
- 新版和老板模式都可在纸面与磨砂玻璃背景之间切换，磨砂强度与玻璃底色可调；好友行左侧只显示该玩家的收藏夹图标，未收藏则不显示
- 新版使用新扣图透明外轮廓；磨砂玻璃下小信封和右下角大信封同样呈玻璃质感；提示/设置标题使用思源宋体 SemiBold
- 磨砂玻璃开关有平滑渐隐渐显过渡；鼠标移入磨砂窗口或启用磨砂时，一道淡淡的霜白流光会扫过玻璃
- 磨砂玻璃模式下点击信封，打开折页动画也使用半透明磨砂玻璃填充；打开时切换到无信封底图，避免背后旧信封重影
- 磨砂玻璃下「好友」「好感度」标题保持实心青灰字色，不显示白色外描边；标题下方、右侧和底部三处残留浅线已融入玻璃
- 底部分页和右下信封附近的纸张底色与其余纸张一致，不再出现突兀的纯白块
- 鼠标悬停好友行时，行内文字、爱心和收藏徽章会弹性放大一点点并微微上浮，移开后回弹到原大小
- 收藏夹星星为暖黄色轮廓、圆形为珊瑚红色轮廓、三叶草为清新绿色轮廓；好友行前的收藏徽章同步，选中收藏夹时的圆环也按对应颜色着色
- 好友 ID 前收藏徽章圆底使用粉彩黄/红/绿和同色细描边，与选中收藏夹圆环同款；两个分组双色拼接、三个分组三色分栏，颜色也更浅
- 收藏夹按钮底板的外圈边界做成几乎不可见的浅淡边界
- 设置页可切换原版 / 新图两套左右小人；新图右侧护目镜小人可切换倒挂或正立，两套小人高度一致
- 动态文字使用高清字体；提示页按方式分组、摘要和缩进排版；今日获取与搜索/刷新/翻页控件放大
- 支持 0–999 好感度、半颗心显示和五颗心显示，悬停可查看精确数值
- 支持副本、私聊、增益、扇巴掌等游戏事件获取好感度；私聊发送和收到 `/tell` 均计入，支持跨服好友；每日获取上限按每个好友单独计算（每个好友 70/天）
- 靠近获取：与好友角色距离 5 米内每 30 分钟 +1；离开 5 米范围超过 1 小时重置计时；计入每个好友每天 70 上限
- 标题栏「提示」内是 **获取好感度方法**；悬停好友行可查看该好友今日获取进度
- 到达 519 / 998 时，在「提示」页的 **抽奖（519/998）** 中点击抽奖，会显示可见的抽奖动画和结果：519 为 50%，998 为 20%
- 获得或减少好感度时，通过游戏原生横幅提示显示「与 xxx 的好感度 +N / -N」，可在「设置」里关闭
- 扇巴掌 1% 触发 +20 时，每个好友每天可触发一次，会向对方发送私聊「是不是想要了」；这条自动私聊不额外计入私聊 +1
- 手动编辑好感度需要作者激活码

## 仓库插件列表

| 名称 | 作者 | 游戏版本 | 描述 | 备注 |
|------|------|----------|------|------|
| gal-XIV | D_DNO | 7.5 | 在好友名单中显示我对好友的好感度，并在游戏原生好友页上叠加显示 | /fa 打开新版 Q 版悬浮窗；/fa old 打开旧窗口 |

## 命令

| 命令 | 功能 |
|------|------|
| `/fa` | 打开或关闭新版 Q 版悬浮窗 |
| `/fa native` | 开关原生好友页好感度叠加 |
| `/fa chibi` | 打开或关闭 Q 版好友悬浮窗 |
| `/fa chibi on` / `/fa chibi off` | 开启 / 关闭 Q 版好友悬浮窗 |
| `/fa chibi new` / `/fa chibi old` | 切换新版新图悬窗 / 老板（原版 Q 版背景）；`boss` / `classic` 也可作为老板别名 |
| `/fa chibi reload` | 重新加载悬浮窗使用的图片资源 |
| `/fa old` | 打开旧版 /fa 窗口（兼容入口） |

## Q 版悬浮窗图片接口

悬浮窗背景、左右两只小人、心形图标都在插件目录的 `assets/` 中：

- `assets/chibi_bg.png`：纸面窗口背景（外圈纸面已透明化；静态好友文字、心形头像、收藏夹图标已去掉）
- `assets/chibi_bg_glass.png`：磨砂玻璃版窗口背景（设置里启用磨砂玻璃时使用）
- `assets/chibi_bg_new.png`：新版悬浮窗的新图背景（新小人、信封和手绘背景；外圈已透明化）
- `assets/chibi_bg_new_glass.png`：新版悬浮窗的磨砂玻璃版背景（信封区域同样为磨砂玻璃）
- `assets/chibi_bg_new_glass_open.png`：新版磨砂玻璃信封打开时使用的无信封背景（供折页动画使用）
- `assets/chibi_fav_plate.png`：新版右下角信封里的收藏夹按钮底板
- `assets/chibi_left.png` / `assets/chibi_right.png`：左右两只小人
- `assets/chibi_left_alt.png` / `assets/chibi_right_alt.png`：新图小人（图二睡猫 / 图一护目镜猫，右侧护目镜小人默认倒挂）
- `assets/chibi_right_alt_upright.png`：图一正立版本
- `assets/heart_full.png` / `heart_half.png` / `heart_empty.png`：心形图标
- `assets/fav_star.png` / `fav_circle.png` / `fav_clover.png`：统一风格的收藏夹线稿图标

左右小人、位置和背景可以通过配置项替换，不需要重新编译插件：

- `ChibiLeftImagePath` / `ChibiRightImagePath`：留空则使用 `assets/` 默认图片
- `ChibiLeftX` / `ChibiLeftY` / `ChibiLeftHeight`：左小人位置和高度（1600×1280 设计稿坐标）
- `ChibiRightX` / `ChibiRightY` / `ChibiRightHeight`：右小人位置和高度
- `ChibiBackgroundImagePath`：留空则使用默认背景
- `ChibiUseNewLayout`：是否使用新版悬浮窗（默认开启）；关闭回到老板背景
- `ChibiWindowScale`：悬浮窗整体缩放（默认 `0.55`）
- `ChibiFrostedGlass`：是否启用磨砂玻璃背景（默认关闭）
- `ChibiFrostedBlur`：磨砂强度系数 `0–1`（默认 `0.7`）
- `ChibiFrostedOpacity`：玻璃底色系数 `0–0.7`（默认 `0.15`，越低越透）
- `ChibiUseAlternateCharacters`：是否使用新图小人（默认否）
- `ChibiAltRightUpsideDown`：新图右侧护目镜小人是否倒挂（默认是）
- `ChibiAltLeftX` / `ChibiAltLeftY` / `ChibiAltLeftHeight`：新图左小人位置和高度
- `ChibiAltRightX` / `ChibiAltRightY` / `ChibiAltRightHeight`：新图右小人位置和高度

磨砂玻璃模式固定使用内置的 `assets/chibi_bg_glass.png`（老板）或 `assets/chibi_bg_new_glass.png`（新版；信封打开时用 `chibi_bg_new_glass_open.png`），不跟随 `ChibiBackgroundImagePath`。

新版悬浮窗固定使用 `assets/chibi_bg_new.png`；新旧小人和位置设置只对老板生效；提示页和设置页内容不变。

新图左小人较宽，按旧版高度显示时左侧超出画面的部分会被裁掉，以免挡住好友列表；需要调整位置可修改 `ChibiAltLeft*`。

替换图片后可在游戏里执行 `/fa chibi reload`，或重新加载插件。

## Omni 在线模块（预览）

本仓库根目录也提供 `TreeHouseModules.json`，可作为 Omni 在线模块仓库。当前模块版本 `1.0.0`，完整移植 gal-XIV v0.11.11.0 的 Q 版悬浮窗、原生好友页叠加、成长结算、收藏夹和设置。

### 安装与启用

1. 在 Omni 的「插件设置 → 在线模块」中加入本仓库地址：`https://github.com/DDnoTT/gal-XIVRepo`
2. 刷新在线模块列表，安装模块 **好友好感度**（`FriendAffinityOmni`）。
3. 首次安装后该模块默认关闭，进入 Omni 的「树树妙妙屋 → 在线」手动启用。
4. 启用后可用 `/omni FriendAffinityOmni toggle` 或原来的 `/fa` 开关 Q 版悬浮窗；在 Omni 的模块设置里也能打开悬浮窗和好友好感度设置页。

### 注意

- 要使用 Omni 版，请先停用或卸载原版 gal-XIV 插件，避免 `/fa` 命令和 `FriendAffinity.*` IPC 重名。
- 模块首次启动会把原版本地配置复制到 Omni 版自己的配置目录，之后两者各自独立；原配置不会被修改。
- 模块只在本机读写配置和 IPC。**暂不包含跨玩家同步，也不发起任何网络请求**；`FriendAffinity.GetAffinity`、`FriendAffinity.GainAffinity`、`FriendAffinity.GainAffinityFor` 这三个本地接口保持可用。图片资源已内嵌在模块 DLL 中，首次启动释放到 Omni 的配置目录。
- 最低 Omni 版本 `1.1.8.2`；本次在 Omni `1.2.2.6` / Dalamud API 15 的环境中编译。

## 安装

1. 游戏内输入 `/xlsettings`
2. 切到 **实验性（Experimental）** 标签页
3. 在 **自定义插件仓库（Custom Plugin Repositories）** 中填入下面的插件源地址并点 `+`
4. 打开 `/xlplugins`，搜索 **gal-XIV** 安装

插件源：

```text
https://raw.githubusercontent.com/DDnoTT/gal-XIVRepo/main/pluginmaster.json
```

备用（jsDelivr）：

```text
https://cdn.jsdelivr.net/gh/DDnoTT/gal-XIVRepo@main/pluginmaster.json
```

## 链接

- GitHub：<https://github.com/DDnoTT/gal-XIVRepo>
- 插件列表：<https://raw.githubusercontent.com/DDnoTT/gal-XIVRepo/main/pluginmaster.json>

## 发布

插件包放在 [Releases](https://github.com/DDnoTT/gal-XIVRepo/releases) 中，版本 `v0.11.11.0`。

本仓库只发布编译产物，不包含源码。

## 免责声明

本插件为第三方插件，使用风险自担。/fa 命令和好友好感度窗口保留为插件内置功能。
