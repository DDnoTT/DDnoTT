# gal-XIVRepo

**DDnoTT 的 Omni Toolbox 在线模块仓库**：好友好感度（FriendAffinityOmni）与刷新无敌（RefreshInvuln）。

> 本仓库的模块都作为 Omni 在线模块维护和更新。

## 订阅地址

- Omni 仓库主页：<https://github.com/DDnoTT/gal-XIVRepo>
- 模块清单 JSON：<https://raw.githubusercontent.com/DDnoTT/gal-XIVRepo/main/OmniToolbox.gal-XIV.json>
- 当前模块：**好友好感度**（`FriendAffinityOmni`）`1.0.8`；**刷新无敌**（`RefreshInvuln`）`1.1.11`
- 清单最低 Omni 版本：`1.1.8.2`；本次使用 Omni `1.2.3.1` / Dalamud API 15 编译

## 安装

1. 在 Omni 的「插件设置 → 在线模块」中加入仓库主页：`https://github.com/DDnoTT/gal-XIVRepo`，或直接填写模块清单链接：`https://raw.githubusercontent.com/DDnoTT/gal-XIVRepo/main/OmniToolbox.gal-XIV.json`
2. 刷新在线模块列表，安装需要的模块：**好友好感度**（`FriendAffinityOmni`）或 **刷新无敌**（`RefreshInvuln`）。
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

## 刷新无敌（RefreshInvuln）

Omni 在线模块「刷新无敌」，版本 `1.1.11`。专注 Boss 机制触发的自动无敌与排序传送刷新流程。

- 坦克在选中的 Boss 读条或小机制触发时自动释放本职业无敌（骑士/战士/暗黑骑士/绝枪战士）
- 仅本机单人测试时也会识别自己的无敌状态（不依赖小队列表包含自己）
- 触发时若无敌动作暂时因动作锁定/时序无法发动，会每 100ms 重试，最多 2 秒
- 本轮实际释放过无敌的坦克参与刷新，按攻击1-4目标标记顺序依次进行
- 轮到自己时直接传送到 **Boss 60m 外**（不寻路）；死亡后自动按返回并确认弹窗，复活后传回 Boss 脚下
- 死亡后优先使用游戏实际返回动作 `Action 6`（自动回退到 `GeneralAction 8`），兼容 `Unconscious` 状态下直接调用失败的问题
- 复活时 Boss 不在视野/对象表内时，使用跳电网前记录的 Boss 位置回传，并在 Boss 加载后按它的实时位置校正落点
- 可按本机顺序号自动上攻击标记并在完成后去掉
- 自动取消本机攻击标记会确认标记消失，未消失时每 500ms 重试
- 本轮所有无敌结束后，攻击标记编号最小的坦克会立即传送；后续轮次等待可调为 3–5 秒
- **完整触发预设**：当前高难 4 人本（异闻 / 异闻零式）+ 70–100 级 4 人本，共 **129 个 Boss / 928 个触发点**；每个 Boss 至少标有一个 **★ 推荐触发点**，中文技能名去重并按 BossMod 源顺序排列
- 支持按分组/副本/Boss 展开，★ 推荐筛选、关键词搜索、Action ID 添加、当前读条捕获、检测延迟、轮次等待、返回延迟、聊天提示等设置
- 提供「取消所有勾选」按钮，一键清空全部 Boss 读条、小机制和额外填写的 Action ID（不影响启用开关和其他设置）
- 分组展开后，副本与 Boss 使用缩进的普通树节点，操作项与小机制再缩进，和大号分组标题形成层级区分
- 设置界面使用 Omni 公共 UI（`OmniControls`、`OmniWindowChrome`、`OmniStyleScope`、Omni UI 字体和宿主主题），并可在 Omni 模块设置页直接调整；`/rinv` 独立窗口保留
- 坦克自动无敌、按顺序号自动上攻击标记都是固定开启，不再提供额外勾选开关
- 专注刷新无敌流程，保持模块单一职责

### 启用与使用

1. 在同一个 Omni 在线模块仓库刷新，安装 **刷新无敌**（`RefreshInvuln`），然后在「树树妙妙屋 → 在线」启用。
2. 首次启用会自动导入已有的刷新无敌配置（如存在）。模块启用后，自动无敌、自动上标记和顺序刷新始终生效，无需再勾选开关。
3. 用 `/rinv` 打开/关闭窗口；也支持 `/omni RefreshInvuln toggle`、`/rinv status`。
4. **请勿同时启用其他会释放无敌或自动传送的插件**，避免重复执行刷新流程。

预设推荐点是按 BossMod 注释中的 tankbuster / raidwide / 较长读条启发式筛选出的候选，方便快速勾选；同一 Boss 下的完整读条列表也可展开后改选。客户端版本更新时技能 ID 可能有变化，以实机为准。

仅在副本机制中需要坦克自动无敌/排序刷新时使用；未经本次重新实机验证。模块配置保存在 OmniToolbox 配置目录的 `RefreshInvuln/config.json`。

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
