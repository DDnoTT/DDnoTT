# gal-XIVRepo

**FriendAffinityOmni** — gal-XIV 好友好感度的 **Omni Toolbox 在线模块**。

> 项目已完整迁移到 Omni 在线模块，**本模块会继续维护和更新**；不再发布独立 Dalamud 插件。  
> 如果你还装有原版 gal-XIV 独立插件，请先停用或卸载，再启用本模块。

## 订阅地址

- Omni 仓库主页：<https://github.com/DDnoTT/gal-XIVRepo>
- 模块清单 JSON：<https://raw.githubusercontent.com/DDnoTT/gal-XIVRepo/main/OmniToolbox.gal-XIV.json>
- 当前模块：**好友好感度**（`FriendAffinityOmni`）`1.0.8`
- 清单最低 Omni 版本：`1.1.8.2`；本次使用 Omni `1.2.2.6` / Dalamud API 15 编译

## 安装

1. 在 Omni 的「插件设置 → 在线模块」中加入仓库主页：`https://github.com/DDnoTT/gal-XIVRepo`，或直接填写模块清单链接：`https://raw.githubusercontent.com/DDnoTT/gal-XIVRepo/main/OmniToolbox.gal-XIV.json`
2. 刷新在线模块列表，安装 **好友好感度**（`FriendAffinityOmni`）。
3. 首次安装后模块默认关闭，请到 Omni 的「树树妙妙屋 → 在线」手动启用。
4. 启用后可用 `/omni FriendAffinityOmni toggle` 或 `/fa` 打开 Q 版悬浮窗；在 Omni 的模块设置里也能打开悬浮窗和好友好感度设置页。

## 主要功能

- **Q 版悬浮窗**：好友列表、搜索、翻页、刷新，每页 5 位；右键编辑好感度、收藏夹和渡情劫
- **原生好友页叠加**：在游戏原生好友页上直接显示好感度
- **收藏夹**：星星、圆形、三叶草三组，图标为手绘蜡笔风；好友 ID 前的徽章按收藏夹着色，双分组双色拼接、三分组三色分栏
- **好感度成长**：副本、私聊、增益、扇巴掌、靠近等事件分别计算；每日上限按每个好友单独统计（70/天）
- **外观**：纸面 / 磨砂玻璃切换、磨砂信封与打开折页动画、玻璃流光、好友行悬停弹性缩放、新版 / 老板 Q 版小人
- **好感度显示**：0–999；Q 版窗口使用手绘蓝边粉心，按空、1/4、1/2、3/4、满五档显示；悬停查看精确数值
- **渡情劫**：好感度到达 519 或 998 时普通获取不会越过；在窗口里渡情劫，519 成功率 50%、998 成功率 20%，成功 +1，失败不变，不占每日上限；失败后该好友需等待 1 小时才能再次渡情劫，冷却期间界面显示剩余时间
- **提示与反馈**：提示页按获取方式分组；获得或减少好感度时显示游戏原生横幅，可在设置中关闭
- **设置与配置**：Q 版窗口缩放、原生好友页叠加、好感度横幅、磨砂强度/底色、左右小人切换、作者激活码等

## 命令

以下命令在 Omni 模块启用后可用：

| 命令 | 功能 |
|------|------|
| `/fa` | 打开或关闭 Q 版悬浮窗 |
| `/omni FriendAffinityOmni toggle` | 通过 Omni 命令打开或关闭 Q 版悬浮窗 |
| `/fa native` | 开关原生好友页好感度叠加 |
| `/fa chibi on` / `/fa chibi off` | 开启 / 关闭 Q 版悬浮窗 |
| `/fa chibi new` / `/fa chibi old` | 切换新版新图悬浮窗 / 老板背景；`boss` / `classic` 也可作为老板别名 |
| `/fa chibi reload` | 重新加载悬浮窗使用的图片资源 |
| `/fa old` | 打开旧版 `/fa` 窗口（兼容入口） |

## 本地数据与 IPC

- 模块只在本机读写配置和本地 IPC，**不发起任何网络请求，也不包含跨玩家同步**。
- 配置保存在 OmniToolbox 配置目录下的 `FriendAffinityOmni/config.json`。
- 首次启动会把原版 `pluginConfigs/FriendAffinity.json` 的数据转换后导入到 Omni 版自己的配置目录，之后两者相互独立；原配置文件不会被修改。
- 界面图片已内嵌在模块 DLL 中，首次启用时释放到 `FriendAffinityOmni/assets/`。
- 保留以下本地 IPC 接口，供其他本机插件调用：
  - `FriendAffinity.GetAffinity`
  - `FriendAffinity.GainAffinity`
  - `FriendAffinity.GainAffinityFor`
- **请先停用或卸载原版 gal-XIV 独立插件**，避免 `/fa` 命令和 `FriendAffinity.*` IPC 重名。

## 说明

- 本仓库现在作为 Omni 在线模块仓库使用，模块清单在仓库根目录的 `OmniToolbox.gal-XIV.json`；`TreeHouseModules.json` 是同内容的兼容副本，供仓库主页订阅使用。
- 旧的独立插件仓库列表 `pluginmaster.json` 和旧 Release 不再作为安装入口，请改用上面的 Omni 在线模块。
- 使用前请先备份自己的配置；如加载失败，请把 Omni 日志里的模块报错发出来。

## 链接

- GitHub：<https://github.com/DDnoTT/gal-XIVRepo>
- Omni 模块清单：<https://github.com/DDnoTT/gal-XIVRepo/blob/main/OmniToolbox.gal-XIV.json>
- 模块文件：<https://github.com/DDnoTT/gal-XIVRepo/blob/main/Modules/FriendAffinityOmni.dll>

## 免责声明

本模块为第三方 Omni 在线模块，使用风险自担。
