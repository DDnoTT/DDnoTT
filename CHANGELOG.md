# DungeonLootFarm 近期更新日志

> 截至 2026-12-27，最新版本 `1.4.43`。
> 标记「待实机验证」的自动生成路线尚未逐本在游戏内确认。

## 自动路线与副本

- **1.4.43 — Boss 类锚点默认停止锚点**：`boss` 与 `boss_sequence` 步骤的锚点初始化时默认 `StopHere=true`（含自定义新增 Boss 锚点）；到达 boss 锚点就停 Navex，有仇恨时交 BMR 清场，直到无仇恨才继续下一阶段。仍可在编辑器取消“停止锚点”（界面标 `Boss 默认，可取消`）；显式取消保存到新增的 `RouteNonStopAnchors`，重载保持取消，重新勾选恢复默认。内置 Boss、自定义 Boss、取消后往返、`恢复本副本全部默认` 恢复 Boss 默认停止均通过 route smoke；非 Boss 路径锚点默认仍不停止。
- **1.4.42 — 修复在图2/3点试走仍先跑图1锚点导致立刻失败**：1.4.41 的层后缀仍按“层归属”判起点；如果你把 **图1的 automove 锚点 #4 手动设成“地图2”**，图2 本地图试走的列表第一个就是 #4（坐标在图1），而“全部路线试走”从 #0 开始，两者都会从图2 立刻失败。现在当角色所在实际 `ClientState.MapId` 已不是整条路线第一张图时，本/全部/单点试走都会**剪掉玩家前面的旧层锚点，从当前实际地图层离玩家最近的锚点开始**（例：过图后在 #5 附近，本地图试走和从图2点的全部路线试走都从 #5 开始继续到末尾）。在起点图1点时行为不变：全部路线仍从 #0 开始。失败后启动下一次会重置试走状态（锚点列表、索引、BMR 暂停、automove timer 等），不会串状态。顺带修复 **手动改“此锚点所属地图层”会污染自动分层缓存**（导致“恢复自动分层”失效）：手动层只写配置覆盖，自动 k-means 层保持独立；判断旧层/跳过锚点时使用自动层。
- **1.4.41 — “本地图试走”和“单点试走”现在都会沿路线继续过图；编辑器可跟随角色切地图层**：1.4.40 的「本地图试走」只取当前地图层的锚点，因此地图1 的 5 个锚点走完 automove 后就结束（虽然已经过图）；「全部路线试走」包含下一层锚点所以会继续。现在 **「本地图试走」= 从当前地图层第一个锚点开始，按原路线一直走到最后一个锚点**（包含过图后的全部后续层）；「全部路线试走」= 从路线第一步开始。**单点“试走到该锚点（可过图）”也接入同一个试走器**：选中 automove 锚点会先 Navex 到锚点，再执行 `/automove` 真正过图；若选的是另一层锚点，会自动从当前层沿原路线（执行途中 automove/teleport）走到该点，而不是只发一条地面 Navex 路径。新增 **“跟随角色切层”** 复选框（默认开启）：角色过图进入 2/3 层时编辑器自动切换到对应地图贴图与锚点；手动从下拉框选层会关闭跟随，可再勾选恢复。另在每个试走 leg 开始前重新下发 BMR 临时移动暂停（BMR 临时暂停可能随跨层重置），避免过图后 BMR 自动移动抢走 Navex 控制。
- **1.4.40 — 移除错误的 `Query.Ground.IsConnected` 预检查，允许 Navex 跨蓝色连接线寻路**：1.4.39 虽然已改成“先 Navex 到 automove 锚点再 /automove”，但 `TryStartNavexMove` 先用 `Navex.Query.Ground.IsConnected` 预检；这个查询只算地面网格同连通分量，**不包含 Navex 的场景链接/跨越连接线**。而 Navex 的 `Move.To` 实际走 `GroundPlanner.Plan(ground, links, ...)`，是能通过蓝色连接线完成跨区域寻路的。因此把 automove 锚点放在连接线对面时，会在调用 Navex 之前就被错误拒绝（`Navex ground route not connected`），自动刷本和其它 Navex 移动也受同样限制。现在删除这个预检查，直接 `Navex.Move.To`，让 Navex 带 links 的完整 planner 决定；仍保留 `Navex.Nav.IsReady` 检查。若 Navex 异步算路确实失败，试走会报出“未到达锚点 #N 名称/坐标就停止了”，不会误判为网格不连通。`automove` 仍是 Navex 到锚点 → /automove on → 毫秒后 off → 500ms settle → 下一锚点。
- **1.4.39 — 修复试走跳过“走到 automove 锚点”直接执行区域切换的 bug**：1.4.37/38 的试走在处理到 `automove` 步骤时，到达**上一个锚点**就立即发送 `/automove on`，从未用 Navex 走到 automove 锚点所在的坐标。屏幕表现就是：锚点2 后 3 秒就触发 AutoMoveFor，结束后尝试下一个自定义锚点（139.9,119.9,-99.9 附近）报 `Navex ground route not connected`。现在所有 `automove` 锚点先和普通锚点一样 `Navex.Move.To` 到该位置（2.5m 到达判定），到达后才 `/automove on`，按 AutoMoveMs 到点发 off，再等待 500ms（含 BetweenAreas/加载等待）才走下一锚点。试走失败日志/界面会写明锚点索引、名称和 XYZ。`teleport` 自定义点仍直接 `TeleportExact`，不寻路；trial 交互开关功能不变。
- **1.4.38 — 路线试走新增独立开关“执行捡钥匙/开关交互”**：编辑器路线试走区新增复选开关 `试走时执行捡钥匙 / 开关交互（interact / waitobject）`，默认**关闭**（只走锚点）。打开后：`interact` 锚点到达时复用自动流程的 `TryProcessInteractStep`（找 `InteractId` 对象、必要时靠近/传送、设目标、调用 InteractWithObject、自动确认 SelectYesno，按步骤 WaitSeconds 超时）；`waitobject` 锚点到达时等待对应对象出现再继续。开关状态保存到 `config.json` 的 `RouteTestExecuteInteractions`，开始试走时固定读取；其它移动/停止锚点/区域切换行为不变。仍不执行开箱、自动进退本、Boss 逻辑。
- **1.4.37 — 路线试走现在会执行区域切换锚点**：1.4.35 的试走把所有锚点都当成 Navex 目标，`automove` 不执行 `/automove`、自定义 `teleport` 不传送，无法真正跨区域。`StartNextWalkTestLeg` 现在按步骤类型执行：`automove` → 发送 `/automove on`，按 `step.AutoMoveMs` 计时，到点发送 `/automove off` 后继续下一锚点；`teleport` → `TeleportExact` 到传送点，等待 350ms 后继续；其它锚点仍用 Navex 2.5m 到达（停止锚点规则不变）。试走期间若处于 BetweenAreas/剧情加载会等待；停止试走或开始自动刷本时会补发 `/automove off`。注意：普通试走仍**不实际执行 interact/waitobject 交互**（只走到其固定锚点），也不开箱、不自动进退本。
- **1.4.36 — 锚点类别配色与可调规则明确化**：地图编辑器中 **区域切换类**（`automove`、`transition`、`teleport`）统一改为金色，名称/坐标仍可自行调整；其中 `automove`/`teleport` 不走 Navex，不使用停止锚点规则（`transition` 走 Navex，仍可设停止锚点）。**交互类**（`interact`、`waitobject`：捡钥匙、开关、交互对象等）统一用洋红色，保持只读不可调整。地图上方新增颜色图例；选中 automove 时明确提示“区域切换锚点：可改名称和位置，不使用停止锚点规则”。原有蓝=路径、红=Boss、橙圈=停止锚点、绿=玩家不变。
- **1.4.35 — 路线锚点编辑器增加「本地图试走」与「全部路线试走」**：在自动刷本不运行且玩家位于当前副本时，可点两个按钮开始路线试走（只走锚点，不打开宝箱/不交互/不进出本）。「本地图试走」仅按**当前选中地图层**的锚点顺序走；「全部路线试走」按整条路线（跳过已删除锚点）走。`LootFarmController.StartRouteTestWalk` 逐段 `Navex.Move.To`，到达判定为 2.5m；**到达停止锚点立即 StopNavexMove**，若 `InCombat` 则等待无仇恨（期间释放 BMR 移动暂停让 BMR 清场），无仇恨后自动继续下一段；移动途中保持 BMR 移动暂停，并支持“停止路线试走”。开始自动刷本/模块停止时自动收掉路线试走；试走期间编辑器只读。顶部显示当前进度/状态，完成后释放 BMR 暂停。
- **1.4.34 — 修复“用 Navex 试走到该锚点”在停止锚点处不停、原地反复算路**：1.4.33 的停止锚点已在自动路线生效，但编辑器里的“用 Navex 试走到该锚点”直接调用 `Navex.Move.To(tol=0.05)`，绕过了控制器的 2.5m 到达判定；1377 图中你已到停止锚点 0.2m 内，Navex 仍不停重算并连续收到 Move.To。现在 `LootFarmController.Update()` 在非自动运行状态也调用 `UpdateNavexTest()`：试走到目标 **2.5m 内立即 `StopNavexMove`**（与自动路线普通锚点相同），Navex 结束/玩家下线也会清测试状态；开始自动刷本会先停止试走。停止锚点的自动逻辑不变：到达立即停 Navex，有仇恨时交 BMR 清场，直到 InCombat 消失才恢复下一阶段寻路；无仇恨则直接进入下一段。
- **1.4.33 — 锚点编辑器增强：停止锚点 / 删除 / 改名 / 自定义 Boss·传送点 / 多地图层 / 交互点保护**：
  - **停止锚点**：在 waypoint/pull/transition/boss/boss_sequence 锚点可勾选“停止锚点”。到达该锚点立即 `StopNavexMove`；若 `InCombat`（有仇恨），暂停自己的拉怪/移动交 BMR 清场，直到 `InCombat` 消失才重新允许下一阶段寻路；到达时无仇恨则直接继续。`IsGatheringPull` 对抵达的停止锚点返回 false，让原有战斗 gate 生效；自动编译组与手工 pull 均适用。
  - **删除选中锚点**：删除是配置层覆盖（`Deleted`），`IsActiveRouteAnchor` 会让选点、NextUntriedBoss、autoPullGroup 续拉/扩展全部跳过它；保留“恢复已删除锚点”。不改内嵌 lootdata。
  - **改锚点名称**：名称输入框可把 `AutoDuty MoveTo #N` 等改成自己的名称，`RouteAnchorNames` 保存；支持恢复默认名称；列表/日志/聊天提示使用新名称。
  - **新增锚点**：在选中步骤后插入自定义锚点，初始位置=选中锚点，可在地图/XYZ 里移到别处。类型有：路径锚点（waypoint，Navex）、Boss 锚点（boss，Navex + 30 秒等待 Boss）、传送点锚点（teleport，选中后 `TeleportExact` 直接传送，不走 Navex）。`CustomRouteAnchors` 持久化，插入时保持步骤顺序并重新映射既有 `BossStep` 索引。
  - **多地图层**：枚举该 territory 的全部 `Map` 行（例如 656：地图1 n4d4/01、地图2 n4d4/02、地图3 n4d4/03），按 Y 高度自动将锚点分到各层并只显示当前层；顶部可切换地图层；每个锚点可手动改“所属地图层”或恢复自动分层。`RouteAnchorMapRows` 仅影响编辑器显示，不改游戏坐标/寻路数据。
  - **交互地点保护**：`interact` 和 `waitobject` 的锚点在编辑器只读——坐标、地图拖动、名称、停止标记、删除全部禁用，`LootRouteOverrides` 初始化与各 Set 方法也双重拦截。
  - 所有改动只写入用户 `config.json`；“恢复本副本全部默认”会清空坐标/名称/停止/删除/分层/自定义锚点并重新载入该副本内置路线。813 个内嵌锚点数据未改。
- **1.4.32 — 路线锚点地图编辑器**：窗口里新增「路线锚点地图编辑器」按钮，或输入 `/dloot route` / `/dloot map`。选择有路线的副本后显示全部步骤/锚点列表，并用该副本的 `TerritoryType.Map` 真实游戏地图贴图（`ui/map/..._m.tex`）按 `pixel=(worldXZ+mapOffset)/100*SizeFactor+1024` 投影绘制所有锚点（按步骤类型着色，连线仅表示步骤顺序，实际红线仍由 Navex 实时寻路）。可在列表或地图圆点上选中锚点：点空白/拖动空白把选中锚点移到鼠标处并保留 Y；也可直接输入世界 XYZ，“使用我当前坐标”取当前完整 XYZ（须人在该副本内）。支持恢复单锚点默认/本副本全部默认、用 Navex 试走到选中锚点、停止试走。改动只进 `config.json` 的 `RouteAnchorOverrides`（键 `副本ID:锚点索引`），不修改内嵌 `lootdata.json`，重载/更新后由 `LootRouteOverrides.Initialize` 重新应用；自动刷本运行时禁止编辑。地图贴图不可用会退回坐标网格并允许用 XYZ/当前坐标编辑。内置路线数据不变（813 锚点）。
- **1.4.31 — 有仇恨时不提前关闭 Navex，把一波拉到底交给 Navex 自己重算完成**：1.4.30 在 656 的 13:15:19 从 MoveTo#1 自动续拉 MoveTo#2（autoPullGroup 采集链）。Navex 在 13:15:23.508 刚完成第 1 次脱困重算（2 步→6 步），0.85 秒后我们的 3 秒无进展计时器就对它 `StopNavexMove()`→`AbortGatherMoveForBlocked()`→交 BMR，结果只拉了第一个点。修复：新增 `ContinueAggroWavePullWithNavex`；在**自动编译副本、`InCombat` 有仇恨、且处于自动路线接近（`IsRouteApproachActive`）或 autoPullGroup 采集（`IsGatheringPull`）**时，若 Navex 的 `Move.CurrentPlanID` 仍等于本次 plan（即 Navex 自己还没放弃），无进展/移动超时只重置 3 秒窗口并延长 15 秒超时，**不 StopNavexMove、不交 BMR**；让 Navex 自己按多次避障重算跑到 `CurrentPlanID=0`（StuckAborted/到达等），随后才走原本的撞墙停手交 BMR。普通 3 秒判定与脱战重试最多 2 次仍保留（供 Navex 无当前 plan/旧版无 IPC 的回退），手工路线不走此逻辑。
- **1.4.30 — 修复避暑离宫马利卡大井（656）战斗中抢开远房宝箱后卡住**：02:14:57 实机日志显示，拉怪途中 `FindOpenableChest` 扫描到 105m 外下一区域的宝箱，`TryHandlePriorityChest` 立刻 `TeleportNear` 过去开箱，再 `TeleportExact` 回原位；开箱掉落的两件非指定物品触发“等待脱战后自动丢弃”，该分支在战斗中每帧提前 `return`，于是被 `IsGatheringPull()` 暂停移动的 BMR 与未重启的 Navex 一起停住约 45 秒。修复：① **战斗中不开启新的宝箱任务**（已在进行中的开箱—回传仍会完成并回到原位），战斗结束才视为优先宝箱；`holdForChest` 同样不再因远处的未开宝箱在战斗中暂停 BMR。② 待丢物品在战斗中延后处理但**不再截断移动**，仅在脱战后阻塞并把队列清完，Navex 在拉怪途中会继续沿路径走到怪群/空气墙。路线与数据不变（仍是 1.4.29 的空气墙波次逻辑、813 锚点）。
- **1.4.29 — 按[怪物集群]→[一波怪]模型重做自动路线拉怪**：定义以空气墙为边界：进战后继续沿路线拉 2～3 个怪物集群（每个 3～5 只），撞到空气墙才停，把这一波怪全清掉，墙开后继续下一波。控制器在**自动编译路线**前往当前锚点（`waypoint`/`boss`/`boss_sequence`/`transition`，非 `autoPullGroup`）期间，`InCombat` 不再把移动交 BMR：`UpdateBmrMovementControl` 保持暂停 BMR，`Update` 的两个战斗中 gate 在 `IsRouteApproachActive()` 为真时让 Navex 继续拉、并跳过战斗中通用 Resolve 以免提前结算步骤。Navex 进度改用 best-remaining：比历史最近距离再近 0.25m 才算进展；3 秒无净进展视为空气墙。战斗中撞墙：`StopRouteApproachAtWall` 用 `wave_wall_stop` 结束当前接近步骤，停 Navex、交 BMR 清这一波、不传送；脱战后的无进展不再直接停止或传送，而是从当前位置重新算路，最多重试 2 次（每次 0.5s），三次仍无进展才带原因停止人工处理。不恢复手放检查点，651 仍是 7 步/7 锚点、总锚点 813。661/676 等手工路线因 `AutoCompiled=false` 不走新逻辑。
- **1.4.28 — 彻底撤回 651 专项检查点，保留 1.4.21 的拉到怪逻辑**：1.4.27 的 10 个 651 检查点把 `Boss#1` 挤到后头，结果在检查点途中就把老一打死，之后控制器又选择已死的 `Boss#1` 锚点并空等 30 秒。按实机反馈移除全部 651 手放分段点，数据恢复 1.4.21 时的 651（7 步/7 锚点、总锚点 813、autoPullGroup 182 个均不含 651），控制器保持 1.4.21：普通 waypoint 战斗不丢失、脱战续走到同一锚点，不采用 1.4.22–1.4.26 的 approach active / best-remaining / 停墙扩展。**行为等同 1.4.21**（仅版本号/文档/描述更新）。
- **1.4.27 — 回退到 1.4.21 的 Navex 寻路思路，但保留 651 分段检查点**：按实机反馈，撤销 1.4.22–1.4.26 累积的“到点前继续拉 / best-remaining 空气墙停手 / boss-transition 停手扩展”，控制器恢复 1.4.21 的 Navex 进度判定（位置变化≥0.5m）与 Fallback/AbortGather 处理、恢复 `UpdateBmrMovementControl` 和战斗中 block 的原条件；保留 1.4.21 已有的 waypoint 跨战保留、1.4.20 开箱回传、1.4.19 同厅 autoPullGroup。**651 的 10 个手放分段路点保留**（含 z≈512 用于拉回漏掉的隆卡石蒺藜），但**取消这 10 个点的 autoPullGroup**，只作为普通 waypoint 检查点：1.4.21 节奏下遇战停手、脱战续走同一个检查点、到达后才进入下一个，确保每一段都被经过清怪。651 共 17 步/17 锚点，总锚点 823；其它路线行为等同 1.4.21。
- **1.4.26 — 651 红线路补上漏掉的隆卡石蒺藜**：1.4.25 整段拉怪已能连续走到 z≈410.8，但在 20:41:10 战斗结束时，位于 `(4.9, 0.2, 491.8)` 的隆卡石蒺藜仍在 40.9m 外（刚超出 40m 索敌），所以留下它一个。只给 651 的 9 个手放分段点前再加第 10 个 `(4.9, 0.0, 512.0)`（取自 1.4.25 日志中该怪徘徊/被拖动的起点附近），纳入同一 `autoPullGroup` 连拉段。651 由 16→17 步、总锚点 822→823；其它路线和规则不变，待实机验证。
- **1.4.25 — 仅 651 红线路补 9 个分段路点**：只修改文明古迹奇坦那神影洞：在 `AutoDuty MoveTo#0`（z≈516）与 `Boss#1`（z≈315）之间，根据 1.4.21 实机实际走过的可通行轨迹插入 9 个手放 waypoint（z≈484.8、465.4、450.3、421.6、403.5、385.0、366.8、348.5、325.8，x/y 取日志坐标），并为这 9 个点启用 `autoPullGroup`，让控制器在这段按 15–31m 短段连续拉怪并依次重寻短路径。其它 34 条自动路线、661/676、`autoPullGroup` 原有判定、1.4.24 的受阻停手/不传送均未改。651 从 7 步/7 锚点变为 16 步/16 锚点（12 waypoint + 3 boss + 1 transition），总锚点 813→822；该分段仍需实机验证。
- **1.4.24 — 空气墙停手覆盖 boss/transition 接近段**：1.4.23 虽然正确地在 z≈617 停掉 `MoveTo#0`，但清完怪后前往 `Boss#1` 时，20:22:50 战斗刚结束仍沿战斗中的旧路径走，20:22:53 在 z≈495 停滞；上一版受阻判定只匹配普通 waypoint，Boss 步骤仍走 `FallbackFromNavexStage` 传送，所以看起来仍在顶墙/穿墙。现在 `StopWaypointApproachAtWall`（同一套 best-remaining 3 秒无净进展判定）适用于 `waypoint`、`boss`、`boss_sequence`、`transition`：战斗中用 `route_wall_stop` 结束当前等待并交 BMR、不传送；非战斗时停止自动流程并提示“Navex 无净进展，已停在空气墙前：…”不再反复重试或回退传送。**没有**恢复“战斗中继续向 Boss 开 Navex”的实验，1.4.23 的到点前聚怪仅仍限普通 waypoint。
- **1.4.23 — 拉怪遇到空气墙立即停手，不再硬顶**：1.4.22 的 651 日志显示战斗从 z≈656 开始追怪到 z≈617 后被屏障挡住，角色在 x≈-15…-0.7 反复横跳 13 秒，旧的“位置变化≥0.5m 就算有进展”被来回晃动骗过；直到被判定 stalled 后又 `FallbackFromNavexStage` 传送到 waypoint。现在 Navex 进度改用“距离目的地的最好成绩”：只有比历史最近距离再近 0.25m 才刷新进度，3 秒无净进展就判定受阻。普通 waypoint 接近途中一旦受阻且仍在战斗，立即结束当前 waypoint 等待、停止 Navex，**不走回退传送**，把战斗/移动交给 BMR；脱战后正常选下一路点。没有受阻时仍保持 1.4.22 的“到点前继续聚怪、到点才停”。
- **1.4.22 — waypoint 到点前战斗中继续聚怪，到点才停手**：1.4.21 的 651 日志显示 waypoint 虽不再被消费，但一进战斗就把移动交 BMR 停在半路（z≈656），后面的怪仍没聚成同一波。新增 `IsWaypointApproachActive()`：普通 `waypoint` 在尚未到达锚点（Navex pending/移动中）时，即使 `InCombat` 也保持暂停 BMR、继续 Navex 向集合点走；到达锚点后该状态自动结束，才把移动交 BMR 停下清怪。脱战后仍由 1.4.21 的保留状态继续下一个路点。这样既不是 1.4.18 的遇战即停，也不是 1.4.17 的无限跨点连拉；`autoPullGroup` 的额外同厅连拉、1.4.20 恢复的开箱回传行为不变。
- **1.4.21 — `waypoint` 不再因半路战斗被提前消费**：1.4.20 的 651 奇坦那神影洞日志显示，首个 waypoint 锚点在 z=516，但 z≈657 就遇到第一波；进战后 `ResolveWaitingSpawnDuringCombat` 把该 waypoint 标为已完成，清完怪直接跳到下一个 Boss 锚点 z=315，导致后面隆卡人偶/石獒等沿途怪没打。现在普通 `waypoint` 也加入跨战斗保留集合：战斗中只停 Navex、交 BMR，不结算/超时该路点；脱战后从当前位置继续 Navex 到同一个锚点，到达后才完成。1.4.20 恢复的开箱回传原位行为、`autoPullGroup` 同厅一波拉都保持不变。
- **1.4.20 — 回退开箱后不回传的改动，恢复 1.4.18 的开箱流程**：1.4.19 的 `chest_resume` 清掉当前 waypoint 后，649 打 Boss1 后会跳过 `MoveTo#5`／`MoveTo#6` 沿途的怪，还让 Navex 绕回箱子边卡住。按实机反馈撤回：`TryReturnFromFinishedChest` 恢复开完优先宝箱后 `TeleportExact(returnPosition)` 回原位，并由原位重新走当前路线；不再中断/取消旧路点。保留 1.4.19 的 `autoPullGroup` 同厅短段一波拉（仅几何相邻 waypoint 的选路标记），661/676 不动。
- **1.4.19 — 同厅一波拉（开箱续路改动已在 1.4.20 撤回）**：AutoDuty 普通 `MoveTo` 仍是 `waypoint`，编译器会给**相邻、水平距离≤42m、垂直高差≤6m**的连续 waypoint 标记 `autoPullGroup`；控制器只对这些同厅短段启用原来的一面拉接续，长走廊/台阶/电梯/竖向断点仍停车清怪。649 最终厅 `MoveTo17→18→19`（41.2m、32.0m）现在会一波拉；boss1 后 `MoveTo5→6`（56.5m）、`6→8`（96.7m）等仍为分段清怪。全 35 条自动路线共 182 个短段 waypoint 获得该标记（几何启发式，仍需实机验证）。1.4.19 当时还把开箱后改为从箱子处继续、不回传；实机发现会跳过沿路怪，1.4.20 已恢复回传原位。
- **1.4.18 — 自动生成路线战斗中停止穿怪赶路**：1.4.17 日志显示进入战斗后控制器仍把后续 AutoDuty `MoveTo` 当作 661 的 `pull` 连续拉怪路点，边打边 Navex 上楼梯、穿过多波小怪吃伤害。编译器现在把普通 AutoDuty `MoveTo` 生成为 `kind=waypoint`，不再参与 `pull` 的连续接续；到达/接敌时若已 `InCombat`，会停止 Navex 并把移动交给 BossModReborn，脱战后再继续下一个 waypoint。手写的 661/676 `pull` 路线不变。
- **1.4.17 — 修复远端 Boss 被路旁小怪提前「达标」**：根据 649 水妖幻园多恩美格禁园实机日志，清理第二场后附近还有小怪，控制器却在 **158.2 米外**选中待走到的最终 Boss 步骤，0.25 秒后又用玩家附近的小怪判定 `targetable`，把 Boss 锚点标记已尝试，随后不再往上走。现在只有 Boss 锚点真正在玩家附近时，pristine Boss 步骤才优先于普通附近敌人；战斗中若当前 Boss 步骤距离锚点超过 `TriggerHostileSearchRadius`（70m），`ResolveWaitingSpawnDuringCombat` 不用路边小怪提前结算、也不跑 30 秒超时，脱战后继续正常 Navex 走到 Boss 锚点。手写 661/676 的近距离 Boss 流程保持原逻辑。
- **1.4.16 — 修复特殊等待步骤被战斗/完成事件提前结束**：`interact`、`waitobject`、`killzone` 在战斗中不再被普通刷新点逻辑清掉，脱战后继续交互/等待/清场；`automove`、`jump` 遇战会立即 `StopAutoMove()` 发 `/automove off` 并结束该步，副本完成事件也先停自动前进，不再留下命令继续跑。
- **1.4.15 — 撤回误入插件的简介文案**：恢复源码、三份在线清单的原始 Description，以及 manifest 原 Punchline 和 README 模块描述；1.4.14 的简介仅用于外部频道发布，不是插件功能。
- **1.4.13 — 日志文件名可辨认**：日志名改为 `dloot-v<版本>-<副本ID>-<副本名>-<时间>.jsonl`，例如 `dloot-v1.4.13-0661-创造机构阿尼德罗学院-20261226-184500.jsonl`。
- **1.4.12 — 日志归位**：运行日志改存 `pluginConfigs\OmniToolbox\DungeonLootFarm\`，不再写桌面；旧的 `dloot-scan-*.jsonl` 已迁入该目录。
- **1.4.11 — 日志自动清理**：启动时执行一次，之后每 24 小时清理最后写入超过 24 小时的 `dloot-*.jsonl`；跳过正在录制的文件。
- **1.4.10 — 自动记录**：`/dloot start` 成功后自动开始录制，`Stop` / 队列完成 / 异常停止时自动结束，不再需要手动 `/dloot scan`。
- **1.4.9 — 编译 785 魔导神门巴别塔**：忽略 AutoDuty 当前也不处理的旧式 `WaitFor['x,y,z;半径']`，有 canonical AutoDuty 路径的副本全部完成编译。
- **1.4.8 — 等对象出现 + 清场**：新增 `waitobject`（ObjectSpawned 条件）与 `killzone`（KillInRange）；加入 714、777、826。自动生成候选 34 条。
- **1.4.7 — 支持 Jump**：新增 `jump` 步骤并接受 Jump 后的 `WaitFor(IsReady)`；加入 787。自动生成候选 31 条。
- **1.4.6 — 支持 WaitFor(Combat)**：新增 `waitcombat`；`IsReady` 的回溯允许跨过 `Wait` / `StopForCombat`；加入 784、789、896。自动生成候选 30 条。
- **1.4.5 — 支持 AutoMoveFor**：实际发送 `/automove on` / `/automove off` 并按毫秒计时；加入 649、656、659、823、827、844、869。自动生成候选 27 条。
- **1.4.4 — 支持交互后的 IsReady**：接受 `Interactable → Wait → WaitFor(IsReady)`；加入 652、746、786。自动生成候选 20 条。
- **1.4.3 — 通用 Interactable**：按 BaseId 靠近并交互对象，等待其消失，处理 SelectYesno；加入 737、792、825。自动生成候选 17 条。
- **1.4.2 — StopForCombat 启发式**：沿用本插件自己的战斗中移动策略，不逐个还原 AutoDuty 的 StopForCombat 开关；加入 655、783、824、1008、1011、1027、1028、1064。自动生成候选 14 条。
- **1.4.1 — 带位置的 WaitFor(IsReady)**：编译为过渡锚点；加入 829。自动生成候选 6 条。
- **1.4.0 — 通用 AutoDuty 路线编译器**：首批 5 条自动候选：651 奇坦那神影洞、692 魔法宫殿宇宙宫、794 乐园都市笑笑镇、822 间歇灵泉哈姆岛、831 前哨基地先锋营。之后逐版补齐交互、自动前进、跳跃、等待对象、等待战斗、清场等动作，最终覆盖 35 条自动生成路线；仅剩 981 噩梦乐园迷途鬼区、834 荒野秘境仙人刺谷没有上游 AutoDuty 路线。

## 661 创造机构阿尼德罗学院

- **1.3.33 — 补拉后面漏掉的怪**：战斗中沿有序 `pull` 路点继续走，不再要求下一路点在 40m 内还有可选目标；修复「恶魔装甲」那一波没直接拉上的问题。
- **1.3.32 — 修复 Boss 阶段空等**：Boss 前置步骤不再抢跑自动攻击；先选中 `boss_sequence` 首个锚点，避免打完两阶段后又空等不存在的阶段 30 秒。
- **1.3.31 — 老一出口与最终升降台**：Boss1 死亡后的出口纹章与最终 Boss 前升降点改为 `transition`；它们无 Navex 路时按触发点回退，不再陷入空气墙重试循环。
- **1.3.30 — 空气墙中止**：集合拉怪接续路段 Navex 失败、3 秒无进展或超时后，不传送穿墙；取消该路点的已尝试标记并交给 BMR，脱战后重新同一点。
- **1.3.29 — 锁血 / 上天阶段**：记录已出现过 Boss 的 EntityId；Boss 暂不可选中期间保持等待，不提前走后续路线。
- **1.3.28 — 老一多 Boss**：裂口鲨 + 原祖鲨改为 `boss_sequence`，只消耗当前锚点，下一个 Boss 仍保留。
- **1.3.27 — Boss1 入口纹章**：第一波清完后重新 Navex 到走廊纹章，踩上等待触发传送。
- **1.3.26 — 修复连续接续没有真正移动**：接续下一路点时 `_triggerTravelStage` 必须为 1，而不是 0。
- **1.3.25 — 按可选中怪动态一波拉**：撤销按攻略想象硬编码的墙/遭遇分组，改为沿 AutoDuty 路点前进并依据下一路点附近可选小怪决定是否继续；不进入 Boss 步。

## 状态说明

- 676 遇袭集落水滩村与 661 创造机构阿尼德罗学院保留手工验证路线。
- 1.4.0 起自动生成的 35 条路线通过编译、数据断言和 smoke，**尚未逐本实机验证**。
- `StopForCombat` 与固定 `Wait` 为启发式/忽略处理；自动生成路线遇到实际情况可能还需要按日志补齐。
- `AutoMoveFor`、`Jump` 会发送真实的游戏聊天命令/动作；停止或退本时会发送 `/automove off` 清理。
