# DDnoTT

**DDnoTT 的 Omni Toolbox 在线模块仓库**：好友好感度（FriendAffinityOmni）、刷新无敌（RefreshInvuln）与 4 人本掉落助手（DungeonLootFarm）。

> 本仓库的模块都作为 Omni 在线模块维护和更新。
>
> 近期变更见 [CHANGELOG.md](./CHANGELOG.md)。

## 订阅地址

- Omni 仓库主页：<https://github.com/DDnoTT/DDnoTT>
- 模块清单 JSON：<https://raw.githubusercontent.com/DDnoTT/DDnoTT/main/OmniToolbox.DDnoTT.json>
- 当前模块：**好友好感度**（`FriendAffinityOmni`）`1.0.8`；**刷新无敌**（`RefreshInvuln`）`1.1.11`；**4人本掉落助手**（`DungeonLootFarm`）`1.17.0`
- 清单最低 Omni 版本：`1.1.8.2`；本次使用 Omni `1.2.3.1` / Dalamud API 15 编译

## 安装

1. 在 Omni 的「插件设置 → 在线模块」中加入仓库主页：`https://github.com/DDnoTT/DDnoTT`，或直接填写模块清单链接：`https://raw.githubusercontent.com/DDnoTT/DDnoTT/main/OmniToolbox.DDnoTT.json`
2. 刷新在线模块列表，安装需要的模块：**好友好感度**（`FriendAffinityOmni`）、**刷新无敌**（`RefreshInvuln`）或 **4人本掉落助手**（`DungeonLootFarm`）。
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

## 4人本掉落助手（DungeonLootFarm）

Omni 在线模块「4人本掉落助手」，版本 `1.17.0`，覆盖 **71–100 级 4 人本**：7.0（91–100 级）13 个、6.0（81–90 级）13 个、5.0（71–80 级）13 个，共 39 个副本、262 个宝箱、2076 种道具、**316 步 / 367 个锚点**。路线数据版本 11：676、649、651、656、659、661、655、737、652、746、692、777 保留完整路线；其余有路线的 26 个副本只保留一个名为“开始锚点”的普通路径锚点，981 仍为空路线。

- **掉落映射与图标**：按版本分组 → 副本 → 宝箱/补充来源 → 道具图标逐级展开；图标、名称取自游戏 Item 表（`Icon` / 名称），不内嵌大图
- **黄金平原帕戈尔赞草原完整路线（1.17.0，已实机验证）**：777 黄金平原帕戈尔赞草原从单一开始锚点升级为 **26 步 / 26 锚点** 的完整路线（80 级，领地 938）：**20 个路径点步骤（其中 12 个为非 Boss 清怪停点）、1 个交互锚点（对象 2011495，等待 10 秒）、2 个等待锚点（进本开场等待 6 秒、骑龙后原地等待 35 秒）和 3 个 Boss 停止锚点（阿姆鲁克、魔导要塞、真月巴哈姆特）**。入口使用真实开始锚点 `[-827.65, 2.76, 278.05]`；旧 AutoDuty 的 3 个 `killzone` 清场步全部改为“到达即停、清完再走”的清怪停点，入口第一波、上坡龙群、空气墙前怪群、一号 Boss 后各波、二号 Boss 前及终局各波均设有停点。骑龙段使用新增的 `holdInPlace` 等待：不向等待锚点启动 Navex，原地计时 35 秒让游戏演出完成，避免演出中导航失败而回退传送。终局采用 AutoDuty `(938) Paglth'an` master 的飞行后路径（终局落脚点、黄昏庭园、终局中路、终局前波、真月巴哈姆特）。全库当前 **316 步 / 367 锚点、39 个 Boss 刷新点、11 个 interact/waitobject 步骤**；12 个完整路线，其余 26 个副本各保留一个开始锚点，981 仍为空路线。路线数据版本为 **11**，迁移先备份 `config.before-baked-routes-v11.json`，清理旧覆盖并按 250 个已烘焙/已裁剪自定义锚点 ID 清单保留烘焙后新增的自定义锚点；目标和其他设置不变。**实机单趟验收通过（2026-12-28 16:32–16:44）**：`Targets=0` 下 `/dloot test 777` 只进入 1 次，摘要 `完成=True`、`进入次数=1`、锚点选择 `26/26`、战斗内导航重试 2 次、用时 687.9 秒，摘要运行日志 938 条（停止时共 940 条）。三个 Boss 都按清怪/演出进度正常刷新并击杀；最终 Boss 锚点在 16:43:54 以 `duty_completed` 结束，16:43:58 自动退本并停止。全程没有任何 Navex `stalled/start_failed/timeout` 回退传送（既有“优先开宝箱”功能产生的数次瞬移开箱均立即返回原位，不参与路线推进；骑龙演出由游戏脚本位移）。
- **单趟测试模式（1.16.0）**：路线锚点地图编辑器的副本选择下方新增 **「测试此副本（单趟）」** 按钮，聊天命令为 **`/dloot test <副本ID>`**。测试直接使用选中的副本和当前进本方式启动，**不读取、不添加也不修改目标道具**，无需先找未拥有道具；沿用正常排队、进本、路径/停止锚点、BMR、Roll 和自动退本流程。测试状态只保存在内存，不写配置；副本完成退本后立即停止，**不会重排或跑第二趟**，并强制自动退本。运行日志额外写入 `test_once_start` / `test_once_complete` 和「单趟测试摘要」（副本、是否完成、进入次数、锚点选择数/总数、战斗内导航重试、用时和日志条数）；正常「开始自动刷本」保持不变。**实机完整单趟验证通过（2026-12-28 15:28–15:34）**：`Targets=0` 下 `/dloot test 659` 只进入 1 次，摘要 `完成=True`、锚点 `15/15`、战斗内导航重试 7 次、用时 345.5 秒；自动退本后立即停止，之后没有第二轮排队，`Targets` 仍为 0、路线版本仍为 10。中途手动离本时也会立即停止、不重排。
- **12 个完整路线 + 其余副本单一开始锚点（1.15.2 起，1.17.0 加入 777）**：当前内置 **316 步 / 367 锚点**。完整路线：**676 21步/71锚点、649 18/18、651 22/22、656 29/29、659 15/15、661 24步/25锚点、655 21/21、737 33/33、652 20/20、746 魔术工房玛托雅工作室 40/40、692 魔法宫殿宇宙宫 21/21、777 黄金平原帕戈尔赞草原 26/26**。692 路线在用户实测后修正：用真正的入口 `[0.25,0.00,378.37]` 作为“开始锚点”（1.14.0 误用深入约 147 米的 `[-0.90,0.00,231.60]`，该点降为普通“入口大厅路径点”）；新增 **6 个清怪停点** `[-106.60,0.05,282.87]`、`[-0.11,0.05,224.04]`、`[77.34,-14.00,29.80]`、`[-0.14,-14.05,-18.14]`、`[32.60,8.05,-232.09]`（清怪停点 5）、`[32.60,8.05,-232.09]`（清怪停点 6，等待 8 秒），并把原路径点 5、6、9 设为停止锚点。全路线共 **9 个非 Boss 停止锚点 + 3 个 Boss 停止锚点**：到达后 Navex 停下，战斗中交给 BossModReborn 清怪，无仇恨后再继续，用于通过需要清怪才打开的门/结界；停点 5 负责第一波，停点 6 在相同坐标接住清完后延迟出现的第二波。**2026-12-28 实机复测通过：01:50:52 进本、01:57:03 完成，615 条运行日志，Navex 位移停滞警告 0 次。**其余 26 个有路线的副本只保留一个 **“开始锚点”**（普通路径点，不停止、不交互、不自动前进）；834 仙人刺谷没有历史起点，使用其第一个宝箱坐标 `[-150.68,-175.80,42.25]` 作为开始锚点；981 仍保持空路线。升级 v11 会先备份为 `config.before-baked-routes-v11.json`，清空旧覆盖并移除已烘焙/已裁剪的自定义锚点，烘焙后新增的自定义锚点保留；目标和其他设置不变。手动地图显示层不烘焙，迁移后按高度自动分层。
- **等待锚点（1.11.0）**：编辑器和独立悬浮窗都新增 **＋ 等待锚点**；添加前可先填“新等待锚点秒数”（默认 5 秒，范围 0.1–3600 秒，支持小数），添加后选中该锚点还能在“等待时间（秒）”里继续修改。到达后原地等待设定时间再继续，自动刷本和路线试走都生效；等待期间不交 BMR、不追怪、不临时开箱，不是停止锚点。地图/列表用绿色显示，导出默认路线会保留等待秒数。自动路线还支持 `holdInPlace` 原地等待：等待步骤不为等待锚点启动 Navex，而是从角色当前位置立即开始计时；777 的骑龙演出使用它原地等待 35 秒。
- **升级迁移保护（1.15.2）**：烘焙/裁剪迁移只清理已烘焙或已被裁剪的旧覆盖和清单内自定义锚点，**清单外新增的自定义锚点会保留**并在新默认上继续生效；旧配置仍先备份为 `config.before-baked-routes-v11.json`，目标和其他设置不丢。
- **原始交互目录（手动补回）**：1.9.0 的 **21 个交互/等待物件目录**仍保留；因其他副本只保留单一开始锚点，**启动时不再自动补回交互点**。需要时可在路线编辑器顶部点 **“补回本副本原始交互点（缺失 N 个）”** 手动补回，按原路线相邻步骤定位、按 `kind + InteractId` 去重并同步更新 `RouteStepOrders`；原“＋交互锚点”按钮继续用于以后新增的对象。当前内置只在保留的完整路线里保留 11 个 `interact` / `waitobject` 步骤，746 另有 6 个等待锚点。
- **地图层单独计算与连线（1.7.1）**：地图编辑器按锚点高度自动分到该副本的各地图层；路线折线只在同一地图层内连接，遇到其他层锚点会断开，不再跨层画长白线。手动分配层仍优先于自动；顶部新增 **“按高度重新分层（清除 N 个手动层）”** 可一次清除当前副本的 `RouteAnchorMapRows` 并按高度重新计算。
- **步骤顺序重排（1.4.52–1.4.53）**：地图编辑器选中锚点后，用 **↑ 上移步骤 / ↓ 下移步骤 / 置顶 / 置底** 调整整步顺序。步骤及其中全部锚点一起移动，不改坐标；`StepIndex` 自动连续重排，`BossStep` 按原目标步骤身份重映射。顺序按副本保存到 `config.json` 的 `RouteStepOrders`，重载/更新后保持；新增锚点仍按当前选中步骤插入，重置副本会清掉顺序覆盖。**全部锚点已删除的步骤仍可用于恢复，但不参与序号、计数和上下移；重排只按仍有效的步骤移动，不会再被隐藏步骤卡住。**
- **路线锚点地图编辑器（1.4.32–1.4.53）**：主窗口「路线锚点地图编辑器」按钮或 `/dloot route` 打开。选副本 → 列出全部步骤/锚点 → **点列表或地图圆点只选中；按住圆点拖动超过3px才移动该锚点（保留 Y）；点地图空白只取消选中、不移动锚点**；也可直接输入 XYZ 或“使用我当前坐标”→恢复默认。多地图副本自动枚举全部地图层（如 656 的地图1/2/3），按高度自动分层，顶部可切层，也可手动改锚点所属层；**“跟随角色切层”默认开启，过图后自动切到新地图层**。支持改锚点名称、标记/取消“停止锚点”（到达即停 Navex；有仇恨时等无仇恨再开始下一段）；**Boss / boss_sequence 锚点默认就是停止锚点，可手动取消（保存到 RouteNonStopAnchors），重置恢复默认停止**、删除选中锚点（可恢复；**已删除锚点默认从列表消失**，有删除项时可勾选“显示已删除锚点（N）”查看/恢复）、在当前步骤后新增路径锚点/Boss 锚点/传送点锚点（新增 Boss 也默认停止）。颜色：蓝=路径、红=Boss、**金=区域切换（automove/transition/teleport，可调）**、**绿=等待锚点（可设秒数）**、**洋红=交互（interact/waitobject；内置只读，自定义与自动补回的可编辑）**、橙圈=停止锚点。**内置路线（截至 1.17.0）**：当前内置共 **316 步 / 367 锚点**；**676 / 649 / 651 / 656 / 659 / 661 / 655 / 737 / 652 / 746 / 692 / 777** 保留完整路线；其余有路线的 26 个副本只保留一个“开始锚点”（834 使用其第一个宝箱坐标），981 保持空路线。升级 v11 时先备份 config.before-baked-routes-v11.json，清理旧覆盖后按新默认加载，目标和其他设置保留。**路线试走（1.4.35–1.4.42）**：**「本地图试走」从当前地图层开始沿原路线一直走到底（会跨过硬链接/automove 继续走后续地图层）；「全部路线试走」从路线第一步开始，但角色已在后续地图层时会剪掉旧层锚点、从当前层离你最近的锚点继续**；**普通锚点和 `automove` 锚点都先用 Navex 寻路到该锚点位置（2.5m到达），Navex 的带 links 寻路可跨蓝色连接线，不能用仅网格的 IsConnected 预检拒绝**；到达后 automove 才执行 `/automove on`（按 AutoMoveFor 毫秒数计时后 `/automove off`），等500ms再走下一锚点；自定义 `teleport` 会直接 `TeleportExact`；走的过程中暂停 BMR 自动移动（每个试走 leg 前重新下发，防跨层后 BMR 抢控制），到达停止锚点时停 Navex、有仇恨等清完无仇恨后继续，可随时“停止路线试走”。**“试走时执行捡钥匙 / 开关交互（interact / waitobject）”是独立复选开关，默认关闭**；打开后会实际交互 interact 对象（含 SelectYesno 确认）并等待 waitobject 对象出现。 **“试走到该锚点（可过图）”单点也使用同一试走器**：选 automove 锚点会走到它并执行 /automove 过图；选另一层锚点会从当前层沿路线执行途中区域切换后走到该点。改动保存到用户配置覆盖，不修改内嵌路线、不随插件更新丢失。自动刷本运行期间只读。地图上的连线只是步骤顺序，实际红线仍由 Navex 实时重算。
- **导出默认路线文件（1.4.46）**：编辑器按钮 **“保存默认路线文件（全部副本）”** 把当前所有编辑合并成一份完整 `lootdata.json`，写到 `<Omni配置目录>\DungeonLootFarm\exports\lootdata.json`（**全部 39 个副本地图**都包含，不是只导当前副本），连同 `route-editor-config.json` 配置快照和 `README.txt`。后续可把该文件覆盖 `DungeonLootFarm\Data\lootdata.json` 作为内置默认。导出会真正移除已删除锚点并重编号步骤/锚点/ BossStep 引用；停止锚点用 `stopHere`、取消 Boss 默认停止用 `defaultNonStop` 写入，等待锚点秒数随步骤写入，并可在新版本加载时沿用。烘焙默认后请清掉 config.json 的该副本路线覆盖/自定义项（含等待秒数覆盖 `RouteAnchorWaitSeconds`），避免旧覆盖叠加。
- **锚点添加：编辑器内按钮 + 独立悬浮窗（1.8.0，1.11.0 增加等待锚点）**：主窗口「＋ 锚点添加悬浮窗」、编辑器内「打开锚点添加悬浮窗」或 `/dloot add` 打开展示；**编辑器选中锚点后的“添加锚点（当前坐标）”区和悬浮窗都有六个按钮：路径 / Boss / 传送点 / 路径·停止 / 交互 / 等待**。全部取玩家当前完整 XYZ，插入当前选中步骤后、归到当前地图层，新锚点自动选中；等待锚点还有“新等待锚点秒数”输入（默认 5 秒，0.1–3600，支持小数）。自定义交互锚点优先读取当前目标，否则读取 10 米内最近的可交互 EventObj/宝箱，保存对象 BaseId，自动刷本会靠近、选中并交互（如 649 的贝壳王冠 2009760）。需先选中锚点并人在该副本内；主窗口关闭时悬浮窗仍可独立显示。
- **路线执行与 BMR / 停止锚点规则（1.7.0）**：自动刷本已**删除 AutoPullGroup 自动拉怪链**，与路线试走器一样严格按地图编辑器的步骤顺序、步骤内锚点顺序逐锚点执行；`AutoPullGroup` 仅作为旧数据字段保留，运行时不参与逻辑。**只要当前不在停止锚点且还有未走锚点，就不会转去追最近的怪或原地等首领阶段**。停不停只看地图编辑器里该锚点的 **“停止锚点”勾选**：取消勾选后，即使有仇恨也继续由 Navex 前往下一锚点，不因 Boss 第三阶段、寻路停滞/超时、计划中断或空气墙而停或交 BMR；手动路线同样生效。到达勾选的停止锚点时停止 Navex，并至少停留 3 秒等待目标；**普通停止锚点索敌半径 20 米，Trigger 锚点保持 70 米，非停止路线保持 40 米**；有目标或仇恨时交 BMR 清场，直到 `InCombat=false` 才继续下一锚点。Boss/boss_sequence 锚点改为看真实 Boss 状态：Boss 活着的读条/转场/不可选中阶段继续等，Boss 阵亡后下一只出现仍会识别；没有任何存活战斗 NPC 且脱战 5 秒后才跳过，不再固定空等 30 秒。Boss/boss_sequence 锚点默认勾选停止，可在编辑器里取消。旧 `DeferMovementInCombat` 开关已默认关闭并迁移旧配置。
- **拥有状态**：已拥有（背包/装备/兵装库）图标亮色，未拥有灰暗；已拥有的目标在开始时会跳过
- **目标多选与优先级**：点击图标可勾选/取消多个目标，目标列表按勾选顺序排列并可用 ↑/↓ 调整；跨副本按目标顺序自动生成刷本队列
- 开始按钮旁提供「取消勾选」按钮，可一键清空全部目标；如果自动流程正在运行，会同时停止
- 勾选/取消道具或切换搜索时，副本和宝箱的展开状态保持不收起
- **进本方式五选一**：解限单刷 / 亲信与剧情辅助器（Duty Support，AgentDawnStory）/ 亲信战友（Trust，AgentDawn）/ 组排进入 / 智能管控
- **亲信 / 剧情辅助器**：自动打开 Dawn Story 界面并登记当前副本；副本必须已解锁对应剧情辅助器
- **亲信战友**：自动打开 Dawn 界面，尝试自动选择3名等级足够的亲信队员并登记；如果自动选人失败，可以在亲信界面手动选好3人后让插件继续登记
- **解限单刷**：单人由插件设置「解除人数限制」并排队进入；多人时由队长客户端自动操作，其他队员等待队长入本
- **组排进入**：普通 Duty Finder，不解除人数限制。无论是哪个等级段，队伍不足4人（不是4人小队）时插件显示红字并禁止开始；排队过程中人数降到不足4人也会立即停止
- **智能管控**：单人时，91–100级目标自动使用亲信 / 剧情辅助器；其余（91级以下）目标自动解除人数限制进入，1–4人队均可，由队长客户端自动打开 Duty Finder 并排队，非队长客户端等待队长开本；4人小队时91–100级目标不再跳过，改为普通组排；2/3人队的91–100级目标仍跳过，继续执行后续其他目标；若全部目标都被跳过则显示红字。1.11.2 修复了多人队被误判为非队长而一直卡在“等待队长”的问题。
- **队伍变更**：未在排队时会立即按当前队伍重新计算队列；正在排队时若队伍人数变化会提示先取消当前排队，取消后自动重新计算
- **不可解限提示**：91–100级7.0副本在「解限单刷」模式下会被禁止开始，并提示改用组排进入或智能管控
- **自动流程**：进入副本后优先检测并传送到尚未打开的宝箱旁尝试开箱 → 自动 Roll 点 → 根据目标是否达成或副本是否结束自动退本 → 下一轮/下一个副本
- **自动 Roll 点选项**：目标物品需求，其余物品可选「贪婪」或「放弃」；关闭自动 Roll 后等待手动 Roll
- **自动丢弃非指定物品**：本次进本后 Roll 到的非目标物品会自动丢弃；只处理新获得的独立物品格，堆叠到已有物品堆中的物品不会自动丢弃（避免误丢已有道具）
- **无怪时试传刷新点（测试）**：没有可攻击小怪、没有宝箱且副本未完成时，传送到该副本尚未尝试的 MobSpawn 刷新点。刷新点设置了 `order` 时按 order 从小到大，同 order 的多个锚点视为同一波；选中该波离玩家最近的一个锚点后，整组标记已尝试，不再逐个传送。未设置 order 的副本回退到最近距离。同一轮进入中不重复尝试已试过的点，出本重进后重置
- **触发等待点**：部分刷新点支持 `waitSeconds`。传送到等待点后每 0.25 秒检测一次可攻击目标，怪物一出现就立即继续；到配置时间仍未出现才尝试下一个点。水滩村各波的等待上限参考 UTH 预设的 Delay（1–30 秒）。`/dloot scan` 会额外记录 `spawn_pick`（所选 order、距离、选择模式、剩余点数量）以及 `spawn_wait_start` / `spawn_wait_end`（等待秒数、实际等待时长和结果）
- **顺序优先与波次隔离**：有 `order` 的副本只把玩家 40m 内的可攻击目标当成当前波次，避免后续波虽然已经可攻击却把插件从等待点拉走；范围内没有目标时才按 order 找下一个刷新点。没有 `order` 的副本保持全局最近逻辑
- **直接传送**：未发现可开宝箱且不在战斗中时，扫描并传送到附近的小怪，选择目标并触发普攻；完整战斗需要已有的循环插件（如 BossModReborn 自动循环 / PromeRotation / Wrath Combo）接管
- **BossModReborn 自动移动兼容**：进入战斗后停止反复传送到小怪/Boss 脚下，也不覆盖当前有效目标，位置移动交给 BossModReborn 的 Automovement 处理；脱战后继续按 MobSpawn 刷新点推进。可在设置中关闭
- **自动 Roll 点 / 自动退本**：处理完 Roll 点后自动退本；若目标未达成则重新排队继续，支持每本最大挑战次数（0 = 不限）
- **配置开关**：自动 Roll 点、其余物品贪婪/放弃、自动丢弃非指定物品、自动退本、优先开箱、传送到宝箱旁、传送到小怪、无怪时传送 MobSpawn 刷新点、战斗中交给 BossModReborn 自动移动均可单独调整
- **命令**：`/dloot` 打开或关闭窗口；`/dloot route`（或 `/dloot map`）打开路线锚点地图编辑器；`/dloot start` 开始；`/dloot stop` 停止；`/dloot status` 查看状态
- **单趟测试命令**：`/dloot test <副本ID>` 从指定副本直接启动一次单趟测试；不依赖目标列表，退本后自动停止，不会再次排队
- **诊断扫描**：`/dloot scan` 开始记录当前副本的对象、位置和状态变化，再次输入停止；日志写到桌面的 `dloot-scan-*.jsonl`，不会自动传送或操作，供定位传送点和交互对象

说明与来源：

- 本模块**不依赖、不联动 AutoDuty**。
- 自动解限、传送、自动 Roll 点和退本属于强自动化功能，尚未完成实机验证；请先在低风险场景测试。
- 宝箱坐标与掉落补充数据来自 [Critical-Impact/LuminaSupplemental](https://github.com/Critical-Impact/LuminaSupplemental)（GPL-3.0）的 DungeonChest / DungeonChestItem / DungeonBossChest / DungeonBossDrop / DungeonDrop / MobDrop / MobSpawn 数据；原始社区数据由 Tracky / FFXIVGachaSpreadsheet 收集。模块内嵌的是筛选后的 71–100 级子集。
- 遇袭集落水滩村已按 `/dloot scan` 日志校正：`-63` 的自负（`order 4`）和 `-40` 的喧哗（`order 5`）保持分开，避免整波标记已尝试后跳过第二波；**1.3.11 删除误加的 `-93.67, 103.17` 地图外锚点**（它来自 UTH「拉亲信」坐标；Navex 到该点也返回 `Status=Partial`，不可步行到达）。Boss1 之后直接走向实际下一波小怪 `-19.12, 1.1, 125.35` 等 `水滩村格雷姆林`/`得到宽恕的欺骗`。Boss2 触发点前移到实测可选中位置 `78.8, 0, -32`。水滩村共 71 个刷新锚点、21 个顺序组。
- **Boss 房外触发**：4 个触发锚点（触发Boss1/2/3、触发老三小怪）放在对应 Boss/小怪波之前（`order` 7/14/16/21），最多等待 1 秒并轮询可攻击目标。
- **需要触发的 Boss 自动走进房**：清完前置波后，Boss 触发点 `order 7/13/20` 不再瞬移到触发点。Navex 依次走 ① 房外触发入口 ② 若配置了 `triggerMoveTo` 则走触发线（Boss1 的 `-11.8, 0.2, 281.1` → `-12.3, 0.2, 279.4`，终点再沿原方向延伸 1.2m 到 `-12.639, 0.2, 278.249` 确保真正穿过去）③ 走进 Boss 房到达 Boss 锚点。到达 Boss 锚点后才开始 1 秒、70m 的 Boss 可选中检测，并把 Boss 组标记已尝试；普通波次仍是 40m。
- **Navex 精确度**：`Move.To` 容差从 0.25 收紧到 0.05，入口/触发线的到达判定为 0.1m；中间两段到点后不调用 `Move.Stop`，直接开始下一段。Boss 房段因为锚点会被 Boss 碰撞体挡住，到达判定为 2.5m，进入该范围后等待可选中目标。
- **全 Navex 试作（1.3.8）**：对全部 39 个副本，MobSpawn 锚点与远距离小怪都不再直接传送，而是先 `Navex.Move.To` 实际走过去；普通锚点到达判定 2.5m，触发入口/触发线仍为 0.1m。Navex 移动按距离给超时（`距离/4+3` 秒，5–120 秒）；失败或超时再回退原有传送。
- **提前开箱传送往返（1.3.9）**：可提前打开的宝箱仍用 `TeleportNear` 直接传到宝箱旁（不走 Navex），传送前记录玩家原位与目标宝箱 EntityId；开箱后目标不再可开，就 `TeleportExact` 传送回原位，原有 `_triedSpawnAnchors` / order / 等待状态不变，继续之前的任务。
- **水滩村 Route 重构（1.3.10 第一步）**：新增独立 `tools_setup/water_village_route.json`（稳定 `stepId`，每步的 `kind`、`anchors`、`waitSeconds`、`path`、`bossStep`）。`lootdata.json` 的 676 号副本新增 `Route` 数组。控制器选下一步与整步标记已改为优先按 `Route` 的锚点集合执行，Boss 触发步骤的下一 Boss 也由 `bossStep` 决定；旧的 `Order`/`Trigger` 字段暂留作兼容兜底。1.3.11 移除地图外锚点后为 21 步 / 71 锚点，全部引用且不重复。
- **触发点等待修复（1.3.12）**：Boss2/Boss3 这类没有 `triggerMoveTo` 的触发步骤，Navex 走到触发点后先按步骤 `waitSeconds`（1 秒）等待并轮询，再经路线选择进入 Boss 房；不再到达触发点后立刻走向 Boss 锚点而跳过触发等待。实测 1.3.11 中 Boss2 正常、Boss3 因跳过该 1 秒未出现。
- **优先开箱抢占（1.3.13）**：把 `TryHandlePriorityChest` 提到 `_waitingSpawnIndex` 和所有 Navex 状态之前。`PreferChests && TeleportToChests` 时，即使正在 Navex 等怪或走向下一锚点，也先 `Move.Stop`、保存当前 stage 与原位、`TeleportNear` 开箱；开完后 `TeleportExact` 回原位，触发阶段设 `_waitingNavexStartPending=true` 从原位重走同一阶段，普通敌人 Navex 则清掉让索敌重算。宝箱仍不走 Navex。
- **开箱→Roll→丢弃→目标检查顺序（1.3.14）**：`UpdateInDuty` 每次先 `CaptureAwardedLoot → TryProcessLoot`（自动 Need/Greed 并等 Roll 结果）→`TryProcessDiscards`（自动丢弃）→`AreCurrentTargetsOwned`（当前副本全部已选目标都在背包才退本）→`TryHandlePriorityChest` → 等待/Navex 状态。修复1.3.13中开完箱先走/先开下一个箱而导致 Roll 和自动丢弃被拖住的问题；每个箱子开完立即处理 Roll 与丢弃，再决定继续开箱、继续路线或退本。
- **同 ID 堆叠也能自动丢弃（1.3.15）**：以前 `TryFindNewBagSlot` 只要看到该槽位进本前就是同一物品就跳过，后来获得的同 ID 垃圾会堆进旧槽位而永远不丢。现在快照记录槽位数量，当前数量比进本时多也会当作新掉落丢弃；丢弃完把该槽基线移除，之后同 ID 再进也继续丢。检测到非指定掉落时写入日志“加入自动丢弃队列”。
- **按背包增量抓取本箱非目标物品（1.3.16）**：不再依赖 `Loot` 窗口的 `RollResult.Awarded` 来捕获（实际 roll 结算时拿不到该状态，日志从未出现“加入队列”）。`CaptureAwardedLoot` 改为每 tick 扫描背包 1–4，直接按进本数量快照做增量：槽位是新的或数量比进本时多、且物品不是任何已选目标，就加入 `_pendingDiscardItems`。流程仍是每箱 → 自动 Roll 等结果 → 自动丢弃完 → 才检查目标/开下一个箱/继续路线。
- **自动协调 BossModReborn 移动（1.3.17）**：新增设置「脱战时自动暂停 BossModReborn 自动移动（有仇恨时放行）」，默认开启。非战斗时通过 `BossMod.Config.SetTemporary` 给 `ai.ForbidMovement` 加 `DungeonLootFarm` 的临时暂停覆盖，让 Navex 独自寻路；进入战斗且开启「战斗中交给 BossModReborn 自动移动」时 `ClearTemporary` 归还用户自己的设置并立刻 `Navex.Move.Stop`，避免两套移动争抢。脱战立即恢复暂停，停用/退本/开始下一轮时清除覆盖，不永久改 BMR 配置。只在战斗中使用 BMR 的 Automovement，非战斗不运行。
- **战斗中继续完成等待判定（1.3.18）**：1.3.17 把进战让位提前后，`_waitingSpawnIndex` 的等待分支在战斗中被跳过，Boss 已经可选中也不会 `FinishSpawnWait`，战斗结束后要空等满 WaitSeconds（例如 Boss1 后额外多等约 30 秒）。现在进战让位时仍每 tick 用 70m/40m 范围检查可选中目标，或在超时后正常 `FinishSpawnWait`，然后才返回等待 BMR 打完；脱战后直接走向下一步，不再重新走回已打过的锚点等满计时。
- **战斗中先开箱，BMR 暂停到箱子处理完（1.3.20）**：优先开箱仍然是进战后的第一优先动作，不再因为 `inCombat` 跳过。只要存在可开的箱子或还有未完成的 `_chestReturnPosition`，即使处于战斗也保持 BMR 的 `ForbidMovement` 临时暂停：停止 Navex → `TeleportNear` 开箱 → Roll/丢弃 → 回原位；全部箱子处理完才清除暂停并让 BMR 接手战斗。若 BMR 曾把玩家带离箱子，`_chestReturnPosition` 状态下距离仍 >2.5m 会再次 `TeleportNear`，不会原地卡住。1.3.19 的“战斗中不切箱”已被此行为取代。
- **开完箱立刻回原位，不被战斗中的 Roll/丢弃等待阻塞（1.3.21）**：1.3.20 里回原位的判断排在 `TryProcessLoot` / `TryProcessDiscards` 及“等待脱战后自动丢弃”的 `return` 之后。战斗中如果还有待确认的替换物品，会一直停在箱子旁直到丢失仇恨才回原位。现在 `TryReturnFromFinishedChest` 在 `UpdateBmrMovementControl` 后、任何 Roll/丢弃/退本判断之前执行：保存的宝箱不再可开后立刻 `TeleportExact` 回原位并清状态，随后才处理 Roll / 丢弃，BMR 也会在回原位后恢复。等待点/路线状态保持原有顺序。
- **创造机构阿尼德罗学院（661）路线初版（1.3.22）**：原 30 条 MobSpawn 坐标与副本真实世界坐标不一致（和副本宝箱坐标/自动路线完全对不上），已改用 AutoDuty `(841) Akadaemia Anyder` 的真实世界坐标路线：36 步、37 个锚点（AutoDuty 的 3 处 Boss，首场裂口鲨/原祖鲨合并为一个 Boss 步的两个锚点），跳过纯入口点、宝箱点与 WaitFor；普通路径点等待上限 2 秒，Boss 30 秒。路线文件 `tools_setup/akadaemia_anyder_route.json` 同时作为 661 的 spawn 覆盖。**初版基于 AutoDuty 路径，尚未实机验证，等待时间/触发点需按实测修正**。
- **阿尼德罗学院不再每个路点停 2 秒（1.3.23）**：AutoDuty 的 MoveTo 只是连通的导航路点，不属于独立波次。跳过入口点后，把 33 个普通路线点和对应 spawn 的 `waitSeconds` 从 2 改为 0（3 个 Boss 步仍为 30 秒）；到达路点后 `_nextActionAt=+100ms` 直接发起下一段 Navex，不必等满 2 秒超时，玩家看到的就是沿 AutoDuty 路径连续寻路。遇到可攻击目标/进战仍按原有检测停下打，打完接着走向下一路点。尚未把多个锚点合成真正的一波拉 wave，需要先把分组坐标确定下来。
- **阿尼德罗学院一波拉（1.3.24）**：新增 `kind = "pull"` 的集合拉怪步；661 从 36 个逐点步压缩为 15 步，其中 6 个 pull 波次：遭遇1–3（4 个路点）、遭遇4（7 个）、遭遇5–6（6 个）、遭遇7–8（1 个）、遭遇9–10（5 个）、遭遇11–12（4 个），依据 Gamerescape 攻略的墙/门分段与 AutoDuty 宝箱触发点划分。pull 步内的路点按顺序依次走：`PickNextUntriedSpawn` 对 pull 步取第一个未尝试锚点，选中时只标记当前路点；到达中间路点后 `TryContinueGatherPull` 直接设置下一路点并继续 Navex，期间即使已经进战也保持 BMR 暂定、不交给 BMR；到达最后路点后才清除暂停，让 BMR 接管击杀。3 个 Boss 步（30 秒等待）和墙后的纯赶路步仍保留。**该分组为依据攻略路线推断，尚未实机验证**。
- **阿尼德罗学院按可选中怪动态一波拉（1.3.25）**：撤销 1.3.24 按攻略硬编码的 6 个墙/遭遇分组，恢复为 36 个单锚点路点（33 个 `kind=pull` + 3 个 Boss）。到达每个路点后、让 BMR 接手前，用 `FindNearestHostile(下一路点, 40m)` 检查下一路点附近是否还有**可选中、未死亡的敌对目标**：有就自动扩展到下一路点并继续 Navex（即使已在战斗，BMR 仍保持暂停），没有或下一步是 Boss 就停下让 BMR 清当前这一波。这样不需要假设墙的位置：门/墙后的怪不可选中时自然停，开放区域则可一路连续拉多波。1.3.24 的固定分组已被此动态逻辑取代。
- **修复一波拉连续寻路没有真正出发（1.3.26）**：`TryContinueGatherPull` / `TryExtendGatherPull` 接续下一路点时把 `_triggerTravelStage` 写成了 0，而 pending 分支只为 stage 1/2/3 计算 Navex 目的地；结果连续拉时只把后续路点标成已尝试，却没有 `Move.To`，一会儿就直接跳到后续组的锚点，看起来“没成功/漏点”。现在两个 helper 都设置 `_triggerTravelStage = 1`，会真正 Navex 走向沿途每个集合点；“下一路点 40m 内存在可选中怪”才继续的动态判断不变。
- **阿尼德罗学院 Boss1 触发纹章（1.3.27）**：清完第一波后需要踩一下走廊上的发光纹章才会传送进 Boss 场并触发裂口鲨/原祖鲨。`dloot scan` 显示纹章处 `EventObj` 在 `(-305.01, -23, 264.00)`，与 AutoDuty 最后小怪路点 `(-304.87, -23, 264.09)` 重合。新增第 12 步 `pad_boss1`（位于第一波结束与 Boss1 之间），`waitSeconds=2`：清完一波、脱战后会重新 Navex 到纹章中心站住等待，触发传送/出现后再进入 Boss 步。这样修复 1.3.26 到达过纹章但当时战斗未结束、Boss 未激活后直接去 Boss 锚点的问题。总计 37 步 / 38 锚点，其中 33 pull + 1 纹章 + 3 Boss。
- **多 Boss 同一场战斗不急着走（1.3.28）**：老一实际是裂口鲨+原祖鲨两个 Boss 同场。AutoDuty 的两个 Boss 动作合成一个 `kind=boss_sequence` 步（两个锚点）；选中该步只标记当前 Boss 锚点，不再一次把两个都标成 tried。第一个 Boss 可选中/击杀后如果战斗结束或进入转换，下一步仍会先取同一步的第二个 Boss 锚点并等待其出现，不会去后面的清怪路线。普通 Boss 步和集合拉怪 `pull` 步逻辑不变。
- **Boss 锁血/上天阶段保持等待（1.3.29）**：`FinishSpawnWait("targetable")` 遇到 `kind=boss` 或 `boss_sequence` 的步骤时记录实际 Boss EntityId 到 `_bossHoldEntities`。之后 Boss 变成不可选中（上天/锁血/阶段转换）时，`FindNearestHostile` 会返回 null，但 `TryHoldForBossPhase` 会检查已记录的 Boss 对象是否仍未死亡，仍存活就停在 `Boss 暂不可选中 / 锁血上天中，等待它重新可选中…`，**不会选下一条路线或去下一波**；Boss 重新可选中会继续战斗，确认死亡后才解除保持。这个检查对所有 Boss 路线步生效，不只 661 老一。
- **空气墙拦截（1.3.30）**：动态一波拉中，Navex 仍可能把路算成 Complete（路径穿过尚未打开的空气墙），角色实际走不过去。现在在集合拉怪移动遇到 Navex 起步失败、无进展超时或移动超时时，不再走 `FallbackFromNavexStage`（不能传送穿墙），而是 `AbortGatherMoveForBlocked`：停 Navex、把当前被墙挡住的锚点从 `_triedSpawnAnchors` 移除以便墙开后重试、清 `_gatherStepIndex`，交还 BMR 清掉当前已拉到的这一波。等脱战、空气墙打开后，路线选择会再次选中这个未尝试锚点继续拉。非集合拉怪（Boss 房等）原有的 Navex fallback 逻辑未改。
- **Boss 后出口传送点不再被当空气墙（1.3.31）**：老一死后仍要踩发光出口纹章才能离开 Boss 场，AutoDuty 的下一路点 `ad_move_15` `(-305.03,-30.4,188.11)` 就是这个纹章；`dloot scan` 同时看到该坐标的 `EventObj`，且无任何 Boss 存活。此前它被标成 `pull`，Navex 从 Boss 场到纹章 `IsConnected=false` 后触发 1.3.30 的“空气墙等待-重试”循环，角色不动。现把 AutoDuty 中 `MoveTo` 后紧跟 `WaitFor(IsReady)` 的两处出口/升降点标成 `kind=transition, waitSeconds=3`：清完前一波后先选该点；Navex 无路时按原有非 pull fallback `TeleportExact` 到传送点并等待 3 秒触发（有路时 Navex 走到也一样等待）。分别是 13 号 `ad_move_15`（Boss1 出口）和 34 号 `ad_move_41` `(1.407,-29.236,-304.274)`（最终 Boss 前升降台）。这一步不是“可穿墙的拉怪锚点”，所以不适用 1.3.30 的绕墙重试。当前 661：31 个 pull、2 个 transition、1 个 Boss1 入口纹章、3 个 Boss 步，共 37 步 / 38 锚点。
- **修复 Boss 前置步骤抢走 Boss 阶段导致多等 30 秒（1.3.32）**：从入口纹章传进 Boss 场后，`FindNearestHostile` 会在还没选择 `boss_sequence` 步骤时直接开打第一阶段；打完第一阶段后控制器才补选第一个 Boss 锚点，再打第二阶段，最后又选第二个锚点空等 30 秒 timeout。`dloot scan` 实证：17:20:35 选 anchor11 → 17:20:37 开打；17:20:49 杀死第二阶段后又选 anchor12 → 17:21:21 timeout → 17:21:25 才选出口 `transition`。修法：新增 `NextUntriedStepIsPristineBoss`，当路线中第一个未完成步骤是“尚未消耗任何锚点的 Boss / boss_sequence 步”时，先不自动攻击，让正常 route selection 选中该 Boss 步并标记其第一个锚点；一旦该步已有锚点尝试过，后续阶段仍允许正常攻击，避免把一个真正的多阶段 Boss 误判为已完成。这样老一从进入 Boss 场就归 `boss_sequence` 管，打完实际阶段后不再等幽灵阶段 30 秒。
- **战斗中不再因下一路点 40m 内无怪而提前停拉（1.3.33）**：`dloot scan` 显示到达路线点 39 `(2.76, -38, -243.23)` 后，后面院子里的可选怪 `恶魔装甲` 在 `(8.53, -38, -252.28)`，离下一路线点 40 `(0.107, -34.13, -296.22)` 为 **44.9m > 40m**，于是 `TryExtendGatherPull` 的旧条件“下一路点 40m 内必须有可选中怪”拒绝接续，角色转去自动打身边这只，看起来后面的怪没有直接一起拉。现在只要 `InCombat=true` 且下一路线步仍是 `pull`，就沿有序路点继续接续拉，不再要求目标落在下一路点 40m 圆内；脱战状态仍保留 40m 可选中探测用于提前连拉。穿空气墙由 1.3.30 的停滞/超时中止兜底，Boss/纹章/过渡步仍不会自动接续。
- **通用 AutoDuty 路线编译器与首批自动生成路线（1.4.0）**：新增 `tools_setup/build_autoduty_routes.py`。对 37 个有 canonical AutoDuty 路径的目标本按 territory 匹配 `(territory) *.json`（排除日文前缀的 tank/other 变体），只编译现有控制器语义能覆盖的动作组合：`MoveTo` → `pull`，`Boss`（同坐标连续合并）→ `boss`/`boss_sequence`，`MoveTo` 后紧跟 `WaitFor IsReady`（坐标为零）→ `transition` + 3 秒，`TreasureCoffer`/`Revival`/注释/`Rotation`/`BossMod` 忽略，最后一个动作后的尾随 `Wait` 忽略。任何 `Interactable`/`AutoMoveFor`/`Jump`/`StopForCombat`/非 IsReady 的 WaitFor/位置不为零的 WaitFor 等会让该副本**不出路线并进入报告**，不会假装支持。首批编译成功并嵌入的 5 个：651 文明古迹奇坦那神影洞（7 锚点/1 transition）、692 魔法宫殿宇宙宫（13）、794 乐园都市笑笑镇（54）、822 间歇灵泉哈姆岛（21/6 transition）、831 前哨基地先锋营（9）。这些是自动生成候选，尚**未实机验证**；676 水滩村、661 阿尼德罗学院继续保留手工验证路线。通用编译器报告写入 `tools_setup/autoduty_route_report.json`（32 个未生成的原因）；2 个无 canonical AutoDuty 路径的是 981 噩梦乐园迷途鬼区、834 荒野秘境仙人刺谷。
- **支持带位置的 WaitFor(IsReady) 中转点（1.4.1）**：AutoDuty 的 `WaitFor(IsReady)` 若 Position 非零，本身也是“走到该点再等待加载/传送”的路线点。编译器把它单独生成 `transition` 锚点（3 秒）；固定 `Wait` 暂时不生成强制等待步骤（避免假装精确计时，纯等待路线若因此仍缺其它动作则仍会拒绝）。由此新增 **829 神圣禁地深空天坑**（12 锚点：6 pull + 3 transition + 3 boss，待实机验证）。自动生成候选共 6 个，其余 31 个仍未生成，原因见报告。
- **`StopForCombat` 启发式忽略，新增 8 条候选路线（1.4.2）**：AutoDuty 把 `StopForCombat false` 当“战斗中继续走”，`true` 当“战斗停下”，但它的默认与控制器自己的 `pull`/非 `pull` 规则并不一一对应。编译器现在**不把 `StopForCombat` 单独做步骤**，而是完全沿用本插件已验证的决策：`pull` 步在战斗中继续接续、遇到非 `pull`（Boss/transition）就交给 BMR，空气墙/停滞另有 1.3.30 兜底；固定 `Wait` 也继续忽略（迟到或漏掉的时间不保证）。因此纳入更多**待实机验证**的候选：655 异界遗构希尔科斯孪晶塔（30 锚点/8 transition）、783 异形楼阁佐特塔（19/2）、824 通天绝壁沃刻佐莫山（15/5）、1008 废弃据点玉韦亚瓦塔实验站（27/1）、1011 军工要地克吕提俄斯魔导工厂（17/4）、1027 王城古迹永护塔底（24/2）、1028 永久幽界中央终端（21/3）、1064 遗忘行路雾之迹（7/1）。总计自动生成 14 条，仍未实机验证；剩余 23 个本因 `Interactable`/`AutoMoveFor`/`Jump`/`WaitFor Combat`/`ConditionAction` 等未生成（含 2 个无 AutoDuty 路径：981、834），详见 `tools_setup/autoduty_route_report.json`。
- **支持通用 Interactable 交互步骤（1.4.3）**：`LootRouteStep` 新增 `interactId`，编译器把 AutoDuty `Interactable` 转为 `kind=interact` 步骤（动作 Position 为零时复用上一锚点位置），`waitSeconds=10` 作为等待对象出现的上限。控制器新增 `TryProcessInteractStep`：到点后按 `BaseId == interactId` 找可交互对象、距离 >2.5m 先 `TeleportNear`，然后选中并 `InteractWithObject`；出现 `SelectYesno` 时确认，对象消失后结束本步继续路线。由此新增 **737 暗影决战诺弗兰特**（12 锚点/1 interact id 2011119）、**792 最终幻想末世终迹**（14 锚点/2 interact 2011767、2011768）、**825 魂魄工厂创生设施**（18 锚点/4 transition/1 interact 2013731）。自动生成候选现为 **17 条**，仍全部待实机验证；剩余 20 个本未生成，详见报告。
- **接受 Interactable 后的 WaitFor(IsReady)（1.4.4）**：AutoDuty 常在 `Interactable` 后紧跟 `WaitFor(IsReady)`，等待交互触发传送/加载。1.4.3 的 `TryProcessInteractStep` 已经等对象消失，且主循环会在 `BetweenAreas`/cutscene 时提前等待，因此编译器接受这种组合（不再要求 IsReady 前一步必须是 MoveTo）。新增 **652 末日暗影亚马乌罗提**（16 锚点/3 transition/1 interact 2009984）、**746 魔术工房玛托雅工作室**（31/4 transition/6 interact：2011290、2011293、2011291、2011354、2011292、2011355）、**786 星海深幽寻因星晶镜**（7/1 transition/1 interact 2011758）。自动生成候选现为 **20 条**，其余 17 个本未生成（含 2 个无 canonical 路径），全部待实机验证。`AutoMoveFor` 仍明确拒绝：它是 `/automove` 强制前进，不能用传送或普通寻路冒充。
- **实现 AutoMoveFor（/automove on/off）（1.4.5）**：`LootRouteStep` 新增 `autoMoveMs`；编译器把 `AutoMoveFor(ms)` 生成为 `kind=automove` 步骤，先到动作坐标，到达后通过 `UIModule.Instance()->ProcessChatBoxEntry("Utf8String.FromString("/automove on"))` 发送游戏命令，计时 `ms` 后发 `/automove off`，再继续路线。生命周期的 `Start`/`EnterDuty`/`Stop`/`BeginLeave` 都会在已启动时调用 `StopAutoMove` 发 off，避免停止后角色继续前进。新增 **649 水妖幻园多恩美格禁园**（17 锚点/1 automove 3000ms/1 interact 2009760）、**656 避暑离宫马利卡大井**（25/4 automove：2000,2000,4000,3000）、**659 伪造天界格鲁格火山**（6/2 automove：3000,1000）、**823 异界深渊月面地下溪谷**（26/4 automove：6500×3,17000）、**827 忆中金曦亚历山德里亚**（20/2 automove：8000,5000）、**844 近东秘宝阿尔扎达尔海底遗迹群**（15/2 automove：3000,9000 + 1 interact 2012779）、**869 异界孤城特罗亚宫廷**（17/3 automove：5000,7000,3000）。自动生成候选现为 **27 条**，剩余 10 个本未生成，全部待实机验证。
- **支持 WaitFor(Combat) 与交互后的等待链（1.4.6）**：新增 `kind=waitcombat` 步骤：到达锚点后停在那里等进入战斗，一旦 `InCombat` 变真就在顶部完成等待（保留 BMR 接管），把连续 `WaitFor(Combat)` 合并成一个；它没有超时，也不会把旁边“可选中”的小怪当成完成条件。`WaitFor(IsReady)` 的前置回溯现在也能穿过 `Wait` 与 `StopForCombat`，用于“Interactable→等1秒→IsReady”的加载顺序。新增 **784 电脑梦境斯提格玛四**（27 锚点/3 transition/2 interact：2011703、2011704）、**789 末日树海万相森国**（7/1 automove 5000ms/1 waitcombat）、**896 雪山奥窟冥魂石洞**（7/2 transition/1 waitcombat）。自动生成候选现为 **30 条**，剩余 7 个本未生成（714 ConditionAction；777 KillInRange+ModifyIndex；785 特殊 WaitFor；787 Jump+IsReady；826 ConditionAction；981/834 无 canonical AutoDuty 路径）。全部待实机验证。
- **支持 Jump 动作（1.4.7）**：`LootRouteStep` 新增 `jumpMs`，编译器将 AutoDuty `Jump(ms)` 生成为 `kind=jump` 锚点，并接受 Jump 后 WaitFor(IsReady)。控制器 `TryProcessJumpStep`：ms>0 时先 `/automove on`，到时用 `ActionManager.UseAction(GeneralAction, 2)` 起跳，约 300ms 后 `/automove off` 并继续；停止/退本同样补发 off。新增 **787 创造环境极北造物院**（23 锚点：14 pull + 5 transition + 1 jump 200ms + 3 boss）。自动生成候选现为 **31 条**，仍全部待实机验证；未生成只剩 6 个：714、826（ConditionAction）、777（KillInRange+ModifyIndex）、785（特殊 WaitFor）、981/834（无 canonical AutoDuty 路径）。
- **支持等待对象出现与 KillInRange（1.4.8）**：`ConditionAction ObjectSpawned;<id>;false&ModifyIndex;-1` 的语义是“对象不存在就回跳重试”，即等待该 BaseId 对象出现。新增 `kind=waitobject`（复用 `interactId` 存对象 BaseId），无超时地等到对象出现后继续；`ConditionAction` 的锚点用动作本身坐标，零坐标时取最近一个带位置 AutoDuty 动作的坐标。`KillInRange(range)` 新增 `kind=killzone` + `killRange`：走到锚点后反复选取 `spawn.Position` 为中心 range 内最近可选中敌人交给 BMR/自动攻击，清空后才进入下一步；ModifyIndex 忽略（本路线中是 Interactable→IsReady→Wait 后回头重试，控制器交互步骤已直接等对象消失）。新增 **714 黑风海底阿尼德罗追忆馆**（14 锚点/1 waitobject 11481）、**777 黄金平原帕戈尔赞草原**（15 锚点/3 killzone 半径20,30,40/1 interact 2011495）、**826 丛林竞流生息河岸**（12 锚点/3 transition/1 waitobject 16784）。自动生成候选现为 **34 条**，仍全部待实机验证；只剩 **785 魔导神门巴别塔**（特殊 WaitFor）、**981 噩梦乐园迷途鬼区 / 834 荒野秘境仙人刺谷**（无 canonical AutoDuty 路径）三个未生成。
- **编译 785 魔导神门巴别塔（1.4.9）**：其路线里最后的未知动作是旧式 `WaitFor['400.10, 0, -177.38;20']`。对照 AutoDuty 当前 master 的 `WaitFor` switch，只识别 `Combat/OOC/IsValid/IsOccupied/IsReady/DistanceTo/ConditionFlag/BNpcInRadius/Addon`，这个 “坐标;半径” 字符串没有匹配分支、在 AutoDuty 本身就是空操作；因此编译器现在明确忽略该旧式语法。785 编译为 **24 锚点：14 pull + 2 transition + 2 interact（2011745、2011746）+ 3 个独立 waitcombat 战斗波 + 3 boss**。自动生成候选现为 **35 条**，仍全部待实机验证；只剩两个没有 canonical AutoDuty 路径的副本：**981 噩梦乐园迷途鬼区、834 荒野秘境仙人刺谷**。
- **自动记录自动刷本日志（1.4.10）**：用户实测时不再需要手动反复 `/dloot scan`。`LootFarmController.Start()` 成功后若尚未录制，会自动调用 `Plugin.ScanRecorder.Start()` 新建 `桌面\dloot-scan-<时间>.jsonl` 并 `_autoScanStarted=true`；`Stop()`（手动停止/队列完成/出错停止等）只在自己启动过录制时自动 `Stop()` 并 Chat/日志告知路径与条数。若用户先前已手动 `/dloot scan`，控制器不会抢占，也不会在停止时关掉手动扫描。录制内容与原有 scan 相同（对象快照、controller events、玩家移动、InCombat等）。
- **自动清理超过 24 小时的运行日志（1.4.11）**：`LootScanRecorder.CleanupOldLogs(TimeSpan.FromHours(24))` 扫描桌面与插件配置目录下匹配 `dloot-scan-*.jsonl` 的文件，只删除 LastWriteTimeUtc 早于 cutoff 的旧文件；当前正在录制（IsRecording）的文件与其它文件不动。`DungeonLootFarm` 在插件启动后第一次更新立即执行一次，之后每 24 小时执行一次（`_nextLogCleanupUtc`），有删除时写一条插件日志。
- **日志改存到在线插件的4人本掉落助手目录（1.4.12）**：`LootScanRecorder.Start()` 的新日志路径由桌面改为 `PluginInterface.ConfigDirectory\DungeonLootFarm\dloot-scan-<时间>.jsonl`（本机为 `…\XIVLauncherCN\pluginConfigs\OmniToolbox\DungeonLootFarm\`）；自动/手动 `/dloot scan` 与自动刷本录制都写到这里。旧桌面 `dloot-scan-*.jsonl` 已迁移到该目录；24 小时清理仍会同时检查桌面和插件目录的旧格式日志，避免历史残留。
- **日志文件名包含插件版本与副本（1.4.13）**：新日志命名为 `dloot-v<插件版本>-<副本ID4位>-<副本名>-<yyyyMMdd-HHmmss>.jsonl`，例如 `dloot-v1.4.13-0661-创造机构阿尼德罗学院-20261226-184500.jsonl`；自动刷本在开始排队时用计划刷的副本名/ID，手动 `/dloot scan` 用当前 territory 对应的副本，不在副本时写 `地图<territory>` 或 `未知副本`。文件名非法字符替换为 `_`。24 小时清理匹配前缀改为 `dloot-*.jsonl`，旧 `dloot-scan-*` 日志也能被清理；之前已迁移到插件目录的旧日志不改名。
- **Navex 无路快速回退（1.3.9）**：调用 `Move.To` 前先用 `Navex.Query.Ground.IsConnected` 检查起终点是否连通，不连通直接走传送回退；若已经返回 plan 但实际没有路径（Navex 日志 `Status=Partial`），移动中 3 秒内玩家位移不足 0.5m 就记 `outcome=stalled` 并立即回退，不再等 40–120 秒超时。修复 Boss1 后去 `-93,103` 时 Navex 无路径、空等约 40 秒的问题。
- **Navex 容错**：每段 5 秒超时、`Navex.Nav.IsReady` 未就绪、`Move.To` 返回 0 或 IPC 失败时 `Move.Stop`；触发入口/触发线回退到原来的小步传送，Boss 房段失败则原地等待可选中并回退到普通顺序传送。`触发老三小怪`（不是立即接 Boss）仍保持原传送等待逻辑。
- **Navex 触发日志**：`boss_trigger_move_start` / `boss_trigger_move` 记录 `strategy`（`navex` 或 `teleport_steps`）、`phase`（`trigger_entry` / `trigger_line_end` / `boss_room`）、`toPos`、`outcome`、`planId`、`elapsedSeconds`、`navexError` 等；`boss_trigger` 另带 `triggerMoveStrategy`。
- **触发日志**：触发锚点的 `spawn_wait_start` / `spawn_wait_end` 带 `trigger` 字段；等待期间检测到可攻击目标后，额外写一条 `boss_trigger` 事件，包含 `triggerName`、`triggerPos`、`order`、`waitedSeconds`、`targetName`、`targetEntity`、`targetPos`。
- 配置保存在 OmniToolbox 配置目录的 `DungeonLootFarm/config.json`。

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
| `/dloot` | 打开或关闭 4 人本掉落助手窗口 |
| `/dloot route` / `/dloot map` | 打开路线锚点地图编辑器 |
| `/dloot test <副本ID>` | 按副本直接启动单趟测试（不依赖目标列表，完成后自动停止） |
| `/dloot start` / `/dloot stop` / `/dloot status` | 开始自动刷本 / 停止 / 查看状态 |
| `/dloot scan` | 开始/停止诊断扫描；日志写到桌面 `dloot-scan-*.jsonl` |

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

- 本仓库现在作为 Omni 在线模块仓库使用，模块清单在仓库根目录的 `OmniToolbox.DDnoTT.json`；`TreeHouseModules.json` 是同内容的兼容副本，供仓库主页订阅使用。旧文件 `OmniToolbox.gal-XIV.json` 保留作兼容。
- 旧的独立插件仓库列表 `pluginmaster.json` 和旧 Release 不再作为安装入口，请改用上面的 Omni 在线模块。
- 使用前请先备份自己的配置；如加载失败，请把 Omni 日志里的模块报错发出来。

## 链接

- GitHub：<https://github.com/DDnoTT/DDnoTT>
- Omni 模块清单：<https://github.com/DDnoTT/DDnoTT/blob/main/OmniToolbox.DDnoTT.json>
- 模块文件：<https://github.com/DDnoTT/DDnoTT/blob/main/Modules/FriendAffinityOmni.dll>

## 免责声明

本模块为第三方 Omni 在线模块，使用风险自担。
