# [SIK] DVI Insights 0.4.211

[中文安装包 / Download 0.4.211](https://raw.githubusercontent.com/SIKAdeerMX/-SIK-DVI-Insights/main/%5BSIK%5D%20DVI%E4%BF%A1%E6%81%AF%E5%A2%9E%E5%BC%BA0.4.211.user.js)

By SIKAer · [MIT](https://github.com/SIKAdeerMX/-SIK-DVI-Insights/blob/main/LICENSE) · [Privacy](https://github.com/SIKAdeerMX/-SIK-DVI-Insights/blob/main/PRIVACY.md)

## 中文介绍

0.4.211 的「开箱期望」可以从「收获记录 → 地牢」或地牢记录打开。实际收益与开箱期望都扣除该批钥匙估价。战报标出相差的金额和百分比，偏差越大，数字越醒目。日轮、骑士和飞龙组成一整幅透光彩窗，右上角保留地牢原景。系统开启减少动态效果时保持静止。下方按实际掉落总价列出前三类物品，展示实得数量和期望数量。车速按对应地牢近期成功通关的平均用时计算，旁边标出个人最快纪录。

「高光一批」选取当前筛选范围内净收益相对期望百分比最高的一批。也可以从「明细 → 晒这一批」自己选。点「分享」复制图片，无法复制时可保存 PNG。战报在本机生成，省略角色名和账号 ID，不会自动发送。

游戏能补录近 7 天。记录按角色保存在当前浏览器，清除游戏站点数据会移除历史。「明细」可补记未知钥匙、查看每批掉落并导出全部 CSV。钥匙品质优先取已确认消耗或结算时匹配的选择，其余按手动补记或所选假设估算。收益按当前可用行情估算，不计报名费和战斗补给。「累计」可以推算缺失记录的开箱数，不能恢复当时的掉落。

0.4.201 适配正式服 1.0.8492。离线收支核对食物、药水消耗和库存变化，避免重复扣费。穿戴中的装备不再被误计为消耗。记录不完整时显示已知成本，暂不折算净日利。手机显示离线总结时，家园浮钮暂时收起，关闭总结后原位恢复。

0.4.200 修复连续制作时炼金锅的金币/精华排序、价格列及炼金表按钮闪烁的问题。仓库和市场「我的物品」刷新时保留价值排序和估价。

0.4.199 炼金锅按目标等级估算总用时和材料总需，逐级调整速度，按当前经验加成计算，不含补货时间。多选按勾选顺序重复每批用量，「全部」按当前库存，空库存按一件。炼金锅和钥匙台列出单价、库存、已知在售量、估价及补齐成本。

0.4.198 修复切换标签页后地牢连战可能漏记上趟个人经验的问题，回到前台立即刷新。战斗位和后勤位都按本人上趟所得与用时折算经验/小时。无法确认时显示「上趟经验未记录」。

0.4.197 修复穿戴页装备属性重叠。命中和最大伤害的增益分别显示在对应数值下方，保留游戏原有的数值和悬停说明。

0.4.196 适配正式服 1.0.8119。家园升级和备料排除已锁定的精华与材料。计算快照支持新版分文件加载和炼金计分记录。公会聊天支持长动态换行。

0.4.194 适配正式服 1.0.7418。更新家园点数、炼金和碎片掉率，修正地牢套装的普通战斗预测。制作钥匙时显示日利和经验，增大手机仓库技能筛选按钮。

GitHub 和本地安装包从本版起包含固定更新地址。使用 Stay 导入过旧中文文件的玩家，请用新版覆盖旧脚本一次，并确认只启用一份。管理器的更新检查与游戏内提醒各自独立。

0.4.193 修复部分 WebKit 浏览器的工作、升级和战斗预测。仓库与市场分批显示估值，复用未变化的行情并清理过期报价。多标签页保存时合并观测记录，切换角色时暂停导出旧快照。

0.4.192 适配 1.0.7120。炼金升级按游戏的选料顺序和库存上限计算，生活技能升级计入套装、午餐、速度溢出经验和制作工具省料。

0.4.191 可通过脚本管理器提供的页面窗口读取当前角色，供战斗收入、工作估算和快照导出使用。

0.4.190 修复页面根节点创建前加载脚本时插件入口不显示的问题。

0.4.189 在战斗收入中点一次「掉落」就能查看本趟全部物品和数量。

0.4.188 适配游戏 1.0.6985。炼金表和目标等级估算使用新版逐材料经验与品质速度。生活预测计入钥匙碎片及三种新耳环的对应加成。

0.4.187 炼金表入口沿用炼金锅清空按钮的样式。搜索和升级目标输入框取消聚焦高亮外圈。目标等级从下一等级开始，手动调整后保留输入。

0.4.186 炼金锅和钥匙制作菜单增加期望日利和升级计算，可查看升到目标等级的预计时间及材料缺口。蒸馏按所选材料的实际配比，钥匙按当前品质。炼金表多选项采用底色和细边框。

0.4.185 炼金表入口融入技能页工具栏，表格采用暖白和石墨黑配色。点选项整行即可连续多选，再点一次取消。

0.4.184 在炼金技能页直接打开炼金表。任务、品质、材料条件均可下拉多选，支持按市场在售量排序。家园点数补齐种子、箭矢和新增兑换物品的图标。

0.4.183 技能首领前三种喂料直接显示为紧凑的三行，保留库存和金币/积分。

0.4.182 技能首领的喂料推荐默认收为一行。炼金锅工具栏的「炼金表」列出各材料的经验/小时，支持点击表头排序。

0.4.181 在新版技能首领面板显示前三种喂料，炼金锅可按每单位精华的金币成本排序，并可展开全材料排行。

0.4.180 普通战斗可在收入标题展开本趟物品掉落。按角色保存并续接可核实的离线分段。

0.4.179 减少跑路时家园倒计时的重建与存储写入，跟任务走时只刷新相关行动信息。

0.4.178 缩小地牢和炼金字体规则的匹配范围，连续地牢按每趟个人结算更新经验/小时。

0.4.177 减少药水倒计时引起的界面重建，地牢车速和经验行在战况重绘时保留。

0.4.176 提亮浅色主题地牢战况面板的文字。

0.4.175 释放旧排序节点，地牢按已结算趟数展示平均车速与个人经验/小时。

0.4.174 减少仓库和市场打开时后台行动与经验进度引发的整页刷新。

0.4.173 适配正式服 1.0.6525。同步家园兑换点、炼金产量和未完成地牢装备的禁售估值。生活首领技能页随新版选料更新成本参考。

0.4.172 适配正式服 1.0.6403。战斗预估沿用上一次攻击的剩余进度，计入四件地牢套装攻速。炼金同时统计仓库和背包材料，计算 99 级后的首领精华额外速度。首领精华每件按 0.75 点，跟随精华优先设置。

0.4.171 去除炼金排行表头点按时的文字选区和焦点描边，键盘焦点通过下划线显示。

0.4.170 炼金排行可直接点击金币/精华、金币/件或精华/件排序，再点同一列切换升降序。当前列加粗。

[查看历次更新与修复](https://github.com/SIKAdeerMX/-SIK-DVI-Insights/blob/main/CHANGELOG.md)

[SIK] DVI信息增强为 Deep Vein Idle 补充经验、材料、时间与收支信息，沿用游戏面板和主题配色。

- 游戏「设置」内的 **[SIK] Insights** 专属页管理25个功能开关、药水成本和更新提醒。列表预估与目标升级计算、当前工作与战斗统计、离线收支和行动药水、仓库与市场排序分别控制；关闭后停止对应计算或记录。原生信息面板重复写入优化可单独关闭对照。更改即时生效、保存在当前浏览器，沿用既有配置。

- 当前任务显示有效观测时长，同一任务在近 12 小时内可跨切换、停止与刷新续记；战斗期望按区域、装备和补给配置分开。断线空档不稀释收入，离线收益在结算中单列，并按有效时长折算日利，成本不全时只显示日入。
- 穿戴页整理原生地牢装备评分的排版，评分数值和详细说明由游戏提供。
- 保存最近 30 场本人的已收到 Boss 排名，原生结算缺少个人名次时补充。记录仅存本机。手机家园计时只在地图页显示。
- 公会日志保持原生日志，不再附加统计。成员、日志和公会列表不再铺浅色白底。公会首页在「捐献积分」按钮右侧显示当前挂售价下每分金币最少的捐献物品名称。

- 工作列表显示实际路线预计 XP/h 与期望日利，经验统一 K/M/B 简写，点击“升级计算”查看目标等级的工作次数、耗时与材料缺口；材料表补充逐项估价、材料总估价和补齐成本，按买价与订单深度计算；收支只用箭头展开。
- 展开工作行可直接查看投入计价明细，包括材料稀有度、每日用量、单价及客户端/公开快照/缓存/历史来源。公开快照保留客户端缓存，不误删较近报价；现价缺失或数量不足时继续用有效缓存和历史估价兜底。
- 采集经验与升级时间跟随当前“丢弃采集物”开关，计入减少的仓库往返；丢弃与存仓模式分别缓存，丢弃模式不显示可出售的产物收益。
- 制作支持“稀有优先”，按已有完整配方选品质，缺料按普通材料补齐；同时强化时仍显示主行动收入和经验，强化状态单独显示。
- 规则跟随正式服 1.0.3659：同步新路径算法及新增通道，工作和战斗走到最近一侧；原生分批刷新行动列表时同步恢复缓存日利，减少文字闪动。已确认原生菜单因固定模拟时钟漏算世界增益，经验率恢复独立实际路线预估，保留原生阵亡警告；升级计算继续使用同一增益规则。战斗补给同步出发前补回已吃食物，农田顺序同步分区收割规则。角色状态跟随服务器快照采用的新对象；有效观测时长不凭墙钟空增，并行强化不计入主任务耗材。农田显示 0–200% 进度，自动收获仍按 100% 估算；代工订单收益暂不估算。
- PC 原生战斗浮窗内增加可折叠的 DPS 与承伤统计，手机顶部原生血条恢复血量数字。DPS 按怪物有效掉血计算，承伤按已收到的受击事件统计，缺数据显示未知，重连重新观测。制作升级计算增加分品质的材料成本、税后即卖和挂售单价参考，缺价保留未知。
- 当前任务依次显示每天收入、期望日入、期望日利；期望日入为未扣消耗的期望产值。每天收入超过期望日入时显示静态金色高亮。普通战斗补充 EPH、食物续航；普通工作和战斗的药水默认显示当前品质最先到期的实际图标与时长，名称保留在提示中，待机和单独强化时也保留生效药水摘要，按时间计时；八种药水图标均内嵌，不依赖仓库是否打开；瓶子与倒计时紧邻显示，点击展开按剩余时间排序的列表。
- buff 弹层对齐名称、时间轴和剩余时长，保留未生效的灰色图标；药水显示当前生效品质的单瓶价格，时长提示明确为“当前品质剩余时间”。饱食与扎根优先从近期报价量足够的食物中比较续24小时总成本，名称后只加“数量个”，费用另列金币/d；公开快照标估价。保留历史与缓存估价，悬浮提示简列续24小时、价源和报价时间。到期后仍保留推荐并标记未生效；原生战斗倒计时保持。扎根、饱食和药水的右侧剩余时间统一使用 d/h/m/s 两个相邻单位，世界增益与祝福同步，不足一分钟只显示 s。
- 选怪主行显示当前状态下未来一小时的预计总经验（各战斗技能合计），保留原生阵亡警告；下方补充路线模拟的折算日利，展开查看食物与药水成本，以及一小时内战斗、移动、补给回血和停战后闲置的时间。日利与成本并非全天保证值。首领伤害窗适配新版原生皇冠、奖杯、名次变化、伤害占比与个人行，保留紧凑样式。补给默认收起，顶部加入／显示入口统一按钮样式。首领开战播放 6 秒全屏烟花，Esc 可收起，鼠标操作不受阻挡。
- 选怪展开区提供战斗升级计算，选择近战、远程、魔法、防御或生命技能及目标等级，按当前路线经验估算升级时间，包含移动、补给和回血。
- 战斗期望收入包含按攻击机会与各品质概率计算的随机坐骑掉落；实际掉落收入单独记账。铁人账号按商人计价，普通账号保留买卖分价、税费和有限订单深度。
- 手机市场优化输入框和触摸操作，减少 Safari 输入时自动放大及滑动物品时的重复估价刷新，保留滚动与双指缩放。
- 世界首领同一次召唤的动画跨刷新去重；价值排序在打开快速出售、选择物品和筛选时保持，仅切换原生排序时退出。
- 家园新增外观美化、购点素材点价和点数行情三个独立开关：紧凑等高建筑卡片、状态筛选及下一等级有效缺口，原生购买/升级/建造控件保留；行情按材料、物品、技能和品质筛选，每类前五项，显示原生贴图、已知买单和有来源的挂牌参考，参考不代表利润或成交保证。不自动购买、代填或远程升级。
- 家园地图标签的弹窗遮挡使用原生处理；右上角计时按剩余时间排序，手机显示最近完工项目。房间建成、设施升级后显示一次可关闭的提醒，已记录工程支持离线补报，取消工程不误报。
- 战斗列表刷新时保留浏览位置和已展开明细，减少滚动回跳，兼顾手机窄屏。
- 物品提示补充求购、挂售和商人价格；买入缺价时可参考已接收的公开历史成交与一天内的报价缓存。被动行情接收增加兜底，切到后台及时保存价格，收到成交价后刷新期望日利；缺价时列出具体物品。
- 仓库和市场“我的物品”的整堆估值按税后求购和商人价计算；仓库保留官方排序下拉框与独立价值排序按钮；分类筛选保留价值排序，锁定物品保持原位。市场同类物品按各品质分别计价后汇总；仓库按钮和数量操作区统一棕金样式。
- 农田和隐藏花园采用自适应卡片，保留每田原生作物下拉框与实时成熟状态；升级计算中的农田明细显示当前作物、成熟时间、浇水和下次播种，窄屏自动换行。仅调整信息布局，种植仍是单田参考，不含跨田移动与花园清障。公会用进度和缺口表达升级与成员名额，仓库操作保留。
- 公会恢复原来的按钮、等级徽章、公告纸和奖励架呈现。公告、规则与招募默认阅读，原生保存确认后退出编辑，草稿只在页面内存保留。三种世界首领各用一套中英文名称艺术字：矿脉巨像为矿晶、霜冻利维坦为冰霜、余烬飞龙为余烬主题，仅三处短闪光，无牌匾。伤害榜支持三位数及更长名次。经验球使用原生 MC 贴图；食物跟随当前实际进食物品，药水图标跟随当前品质最先到期的实际药水。全部素材内嵌。
- 仓库默认不显示金额，点击价值排序后在左上角显示整堆估值；市场“我的物品”点击“价值排序”后显示整堆价值（最多两位小数），估值字体、字号和颜色与对应原生数量一致，数量位置保持原生不变；切换原生排序会隐藏估值并恢复原生顺序与数量样式。
- 离线总结汇总掉落产值、金币变化与材料、食物、药水成本。有完整离线前记录时显示净收益。
- 自动跟随游戏的中文 / English 设置，适配浅色与深色主题。
- 改善原生字体、数字、按钮与提示框，减轻字重；修正制作分类布局和深色行动面板，保留原生进度条颜色。默认文字提示变为跟随主题的小浮层，农田不弹出重复状态。
- 右侧快捷栏提供 Alice战斗模拟器入口，点击后在新标签页打开。
- 数字使用 K/M/B；中文收支速率为金币/d，英文为 coins/d，经验为 XP/h。

在 Tampermonkey 中安装脚本后刷新游戏。已有测试版用户请用新版全部内容覆盖旧脚本，不同时运行两份。离线净收益需要安装后留下离线前快照；缺价或消耗记录不全时保留产值，不把未知成本当成零。

脚本进行本地计算，行情同时使用客户端已收到的报价和官方公开规划器快照；后者每 5 分钟匿名读取一次，共享缓存，不上传角色数据。除该公开接口外不增加游戏查询，不自动工作、进食、喝药、交易或修改队列。买卖两侧按报价时间合并，新数据优先；API 无完整深度，使用时标估价，批量成交可能不同；仓库即卖估值仍使用实际收到的报价和商人价。`≈` 表示估价。食物比较全部品质，按额外续一天的整数购买数量计算，不扣已有时长。种植预测目前采用单田模型，不含跨田路线与隐藏花园清障耗时；当前普通战斗使用实测速率与概率期望，选怪列表从当前位置与当前血量起算一小时，使用真实食物库存、携带量、补给与泉水路线，计算增益到期和经验升级。按 16 个固定模拟种子取平均，以概率期望计价掉落；折算日利是该小时流量的 24 倍投影，不保证能持续一天。未来任务奖励、活动箱与房屋升级未预测；战斗支持按已收到的家园布局模拟离家路径，工作升级计算暂不支持动态家园路径。首领战收益和强化目标尚未支持。

作者 SIKAer，MIT 开源。这是社区工具，与 Deep Vein Idle 官方没有隶属关系。游戏名称、机制数据及原有界面素材的权利归各自权利人。隐私与本地缓存说明见随附 [PRIVACY.md](https://github.com/SIKAdeerMX/-SIK-DVI-Insights/blob/main/PRIVACY.md)。

- 轻量更新提醒重新打开页面时检查 Greasy Fork 公开版本信息，随后每小时检查、失败后 15 分钟重试；跨标签共享一分钟最短间隔。设置独立挂载，显示运行版本、立即检查与更新页面入口。有新版时显示独立小提示，手机切换界面也可见；可关闭自动检查或忽略当前版本。不强制更新，不上传角色数据。

## English description

In 0.4.211, open Expected loot from Loot log → Dungeons or the dungeon run log. Both actual and expected profit deduct the estimated cost of each batch's keys. The card shows the difference in coins and as a percentage. Larger deviations get larger type. The native dungeon scene fades into a bright stained-glass window depicting a knight facing a dragon. The percentage gently pulses unless reduced motion is enabled. See actual and expected counts for the top three drops by total value, average clear time and your personal best for the displayed dungeons.

Best selects the batch with the highest relative net result within the current filters. Pick a specific batch in Batches. Share copies the card as an image, with PNG download available if copying fails. The card omits character names and account IDs and stays local until you send it.

The game supplies up to seven days of opening history. Imported records stay in the current browser by character until site data is cleared. Use Batches to review drops, enter missing key tiers or export all records as CSV. Estimates use confirmed keys, matched selections, manual entries or the selected assumption in that order. Pricing uses available quotes and excludes entry fees and supplies. Lifetime can estimate the number of chests used but cannot recover missing drops.

0.4.201 supports game build 1.0.8492. Away reports check food and drink consumption against inventory changes to avoid charging twice. Equipped items no longer count as spending. Incomplete records show known costs and omit daily net profit. On phones, the Home button steps aside during the away report and returns to its saved position when the report closes.

0.4.200 fixes flicker in the cauldron’s coins-per-essence sorting, price column and Alchemy table button during repeated crafting. The bank and My items in the market retain value sorting and estimates during refreshes.

0.4.199 estimates the time and materials needed to reach your target Alchemy level. Cauldron speed updates each level, with current XP bonuses and no restocking time. Batches repeat in pick order. All uses current stock or one item when empty. The cauldron and key bench show unit prices, inventory, known listings, material value and restocking costs.

0.4.198 fixes missing personal XP during consecutive dungeon runs in a background tab and refreshes the panel when you return. XP per hour uses your own payout and the duration of the last run, including camp work. If the payout cannot be verified, the panel says so.

0.4.197 fixes overlapping stats in the Worn panel. Accuracy and max hit buffs appear below their respective values. The game’s numbers and tooltips stay intact.

0.4.196 supports game build 1.0.8119. Home upgrade estimates exclude locked materials and essence. Calculation snapshots track the new client files and alchemy records. Long guild announcements wrap on narrow screens.

0.4.194 supports game build 1.0.7418. Updated home points, alchemy, fragment yields and dungeon set bonuses in combat forecasts. Key crafting now shows estimated profit and XP. The skill filters in the mobile bank have larger touch targets.

GitHub and local installers now include stable update links. If you imported an earlier file into Stay, replace it once and keep a single active copy. Manager updates work independently of in-game notices.

0.4.193 fixes work, level and combat forecasts in affected WebKit browsers. Large inventories and markets render value labels in batches. Unchanged prices are reused and expired public quotes are discarded. Tabs merge saved observations and snapshot export checks the current character.

0.4.192 supports game build 1.0.7120. Alchemy level plans follow the game's material order and stock limits. Skilling plans account for outfit and lunch bonuses, XP from excess speed, and crafting tool refunds.

0.4.191 reads the current character through the page window supplied by the userscript manager for combat income, work forecasts and snapshot export.

0.4.190 restores startup when the script loads before the page root exists.

0.4.189 shows all items and quantities from the current combat run with one click on Loot.

0.4.188 supports game build 1.0.6985. Alchemy rankings and level estimates use the updated per-material XP and rarity rates. Work forecasts include expected key fragments and the applicable bonuses from the three new earrings.

0.4.187 styles the alchemy table shortcut like the cauldron’s Clear button and removes focus halos from the table search and alchemy target fields. The target starts at the next level and keeps manual edits through refreshes.

0.4.186 adds daily profit and target-level estimates to the cauldron and key bench. Preview time and material shortfalls using the selected distilling mix or key tier. Selected filters have a tinted background and thin outline.

0.4.185 places the alchemy table alongside the skill page tools and adds warm ivory and graphite themes. Click or tap anywhere on a filter option to toggle it and keep choosing.

0.4.184 opens the alchemy table from the Alchemy skill page. Select multiple essences, qualities and material filters and sort by the quantity for sale. The home points table includes game icons for seeds, arrows and new exchange items.

0.4.183 shows the top three skill boss feeds immediately, with stock and coins per point on each row.

0.4.182 folds skill boss feed picks into one line and adds sortable XP/h to the Alchemy table in the cauldron toolbar.

0.4.181 shows the three best-value feeds in the skill boss panel and a sortable cost-per-essence column inside the cauldron. The full material catalog remains available.

0.4.180 tracks confirmed loot for the current combat task, including matching offline segments. Expand Loot in the income header to see item icons and quantities.

0.4.179 reuses home countdown rows during travel, batches unchanged timer saves, and refreshes only the active task when walking along a route.

0.4.178 scopes dungeon and alchemy typography and updates personal XP/hour from each dungeon run's settlement.

0.4.177 avoids rebuilding potion countdown rows and keeps dungeon pace and XP visible through native panel repaints.

0.4.176 improves text contrast in the native dungeon combat panel in the light theme.

0.4.175 releases obsolete sorting nodes and shows dungeon pace and personal XP per hour after each completed run.

0.4.174 reduces full-page scans during background activity and XP progress updates while the bank or market is open.

0.4.173 supports live build 1.0.6525. It updates Home conversion values, Cauldron yields and valuation for untradeable unfinished dungeon gear. The skilling boss cost reference follows the new skill panel's feed preview.

0.4.172 supports live build 1.0.6403. Combat forecasts carry swing progress between monsters and account for four-piece dungeon set speed. Cauldron forecasts include carried materials and the Boss essence speed bonus above level 99. Boss feed estimates use 0.75 points per essence and follow the Essence First setting.

0.4.171 removes accidental text selection and focus outlines from the Cauldron ranking headers. Keyboard focus is shown with an underline.

0.4.170 makes the three cost and yield column headers clickable in the Cauldron rankings. Click the active column again to reverse its sort direction.

[Earlier releases and fixes](https://github.com/SIKAdeerMX/-SIK-DVI-Insights/blob/main/CHANGELOG.md)

- Open game **Settings → [SIK] Insights** for 25 feature switches, potion costs and update reminders. Separately control list forecasts and target-level calculations, current work/combat statistics, offline accounting, action potion details, and bank/market value sorting. Disabled functions stop their calculations or recording. Native information-panel write deduplication can be switched off for comparison. Changes apply immediately and persist in this browser; existing preferences are retained.

- Active tasks show observed duration and resume matching samples from the last twelve hours across task switches, stops and reloads. Combat expectations separate zone, equipment and food configurations. Unobserved gaps are excluded; offline settlements remain separate and show a daily profit estimate over effective duration, or income only when costs are incomplete.
- The Worn panel aligns the native dungeon gear score with the other stats. The game provides the score and its tooltip.
- The latest thirty received personal boss ranks can supplement empty native personal results. Mobile Home timers stay on the map tab and hide under dialogs.
- The guild log stays native and no longer adds statistics. Member, log and guild-list pages no longer use the light paper background. The guild home page shows the best-value donation item immediately to the right of Donate points.


[SIK] DVI Insights adds XP, material, time and income information to Deep Vein Idle's existing interface, using the game's theme colors.

- Work rows show real-route projected XP/h in K/M/B notation and estimated daily profit. Open Level calculator to plan attempts, time and materials for a target level. Material tables include per-item estimates, total material value and the cost to cover shortages, using purchase prices and order depth; financial breakdowns expand with a chevron.
- Expanded work rows show input rarity, projected daily consumption, unit price and each price source. Public snapshots retain client purchase caches; missing quotes or volume still fall back to valid cached prices and trade history, marked as estimates.
- Gathering XP and level-time estimates follow the current discard setting and account for fewer bank trips. Discard and bank modes use separate caches; discarded outputs are excluded from sale income.
- Crafting supports Best first, selecting complete recipes from owned stock and filling shortages with Normal materials. Concurrent enhancement keeps the main action income and XP visible, with a separate enhancement status line.
- Rules follow live client 1.0.3302, including updated path costs and the new passage. Cached profit estimates are restored during native list redraws to reduce flicker. The native menu loses active world buffs when it resets the simulation clock; independent XP forecasts correct this while preserving native death warnings. Level calculations use the same buff rules. Combat forecasts replace meals eaten before departing a bank; farming field selection follows the new harvest groups. State follows the newly adopted snapshot object; observation time does not grow from wall time alone, and parallel enhancement is excluded from primary-task material counts. Farming remains a single-field reference and commission income remains unestimated.
- Responsive field and garden cards retain the original per-field crop dropdowns and live maturity updates. Calculator details show current crops, time remaining, watering and next crops in read-only cards. Farming estimates remain single-field references, excluding travel between fields and garden clearing.
- The original desktop combat HUD gains collapsible DPS and damage-taken statistics; mobile restores numeric HP inside the original top health bar. DPS uses effective enemy HP loss; damage taken uses received hit events and stays unknown without data. Measurements reset after reconnects. Crafting calculators show per-quality material costs and after-tax unit revenue, retaining unknown prices.
- Boss animations remember the same summon across reloads. Quick sell and item selection retain local value sorting; switching native sort exits it. Home timers sort by remaining time and show completion notices; no upgrade overview or added gameplay controls.
- The active task shows daily income, expected income before consumption costs, and expected profit. Daily income gains a static gold highlight when it exceeds expected income. Normal combat also includes EPH and food endurance; both work and combat show a potion summary with the actual icon of the active potion whose current rarity expires first, and its name in the tooltip. Idle time and standalone enhancement retain active potion timers. All eight native potion icons are embedded and remain visible with the inventory closed; icon and countdown stay together. Click to expand the sorted duration list.
- Home map labels stay below skill panels and dialogs. Home timers sort by time remaining; the mobile pill names the next completion. A dismissible notice confirms completed rooms and station upgrades, including previously recorded jobs completed while away. Cancelled jobs do not trigger success notices.
- The buff sheet aligns names, timelines and remaining durations, retaining inactive grey icons. Potions show a per-bottle price for the active quality. Well fed and Well rooted prioritize recent quotes with enough stock before comparing full 24-hour costs. The compact label shows the food name and quantity in pieces; cost is separate in coins/d. Public snapshots remain estimates. History and cached budgets remain available, with 24-hour duration, sources and quote age in the tooltip. Recommendations remain after buffs expire, and native combat timers are preserved. Food buffs and potions use the same two-unit remaining time format: days/hours, hours/minutes, minutes/seconds, or seconds alone.
- Monster rows show projected total XP over the next hour from the actual character state, retain native death warnings and add route-based daily profit. Details show projected food/potion costs and time spent fighting, travelling, resupplying/healing or idle after stopping. Daily profit and costs are projections, not guarantees. Boss windows retain the new native crowns, cups, rank movement, damage shares and your own row, with compact typography. Food controls fold by default, and Join/Show pills use consistent buttons. Native boss-start announcements trigger six seconds of full-screen fireworks, dismissible with Esc without blocking pointer input.
- Expanded monster rows offer a combat level calculator for melee, ranged, magic, defense or health and a target level. Estimates use the current route's XP rates, including travel, restocking and healing.
- Expected combat income includes random mount drops based on attack opportunities and quality probabilities; actual drops are accounted for separately. Ironman accounts use merchant valuation. Normal accounts retain separate buying/selling prices, tax and finite order depth.
- Mobile market inputs and touch controls reduce Safari's automatic input zoom and repeated valuation refreshes while scrolling items, retaining scrolling and pinch zoom.
- Combat-list refreshes retain your scroll position and expanded details, reducing scroll jumps on narrow mobile layouts.
- Item tooltips show buy offers, sell listings and merchant prices. Received public trade history and cached asks from the last day can help estimate missing purchase prices. Passive market capture has a fallback, saves prices when the page moves to the background and refreshes expected profit when trade prices arrive; missing prices identify the specific items.
- Bank slots and the market's My items view calculate stack values using bids after tax and vendor prices. Bank keeps its native dropdown beside search and its original Sort by value button on the right; filters preserve local value sorting and locked bank items stay in place. Grouped market tiles add values priced separately for each quality. Bank buttons and quantity controls use the same brown and gold style.
- Compact farming tiles and guild pages with level arrows, progress percentages, remaining XP/points, compact contribution values with comparison bars, and an event timeline. Guild lists retain their native icons and show visible positions and capacity meters. Warehouse operations remain native.
- Guild pages retain the previous native buttons, level emblem, notice paper and reward shelf. Notices, rules and recruitment default to reading mode. Native Save acknowledgement closes editing; drafts stay only in page memory. Vein Colossus, Frost Leviathan and Ember Wyrm each have Chinese/English name artwork in mineral, frost and ember themes, with three brief sparkles and no plaque. Damage rankings support three-digit and longer ranks. Native Minecraft XP orb art is embedded; provisions use the current food and the actual potion icon with the shortest remaining time.
- Bank hides amounts by default and reveals stack estimates after Sort by value. Market My items reveals stack values after Sort by value in the upper left with up to two decimal places, as plain numbers without a background, matching the font, size and color of the corresponding native quantity and keeping its position; switching native sorting restores the native order and quantity display; quick sell retains value sorting.
- Away summaries value item drops and coins, deducting materials, food and potion costs when a matching pre-away snapshot is available.
- Three independent Home controls add compact native building cards, state filters, next-level point shortfalls and sourced material prices. The material view includes native item art, known bids and listing-price references. Native purchase, upgrade and build controls are retained; no automatic purchases, input filling or remote upgrades. References are estimates rather than guaranteed profit or sales.
- Automatically follows the game’s English / Chinese language setting and light / dark theme.
- Refines typography, numbers, buttons and tooltips with lighter text weights. Fixes crafting category layouts while retaining the native dark task panel and progress colors. Plain text tooltips follow the theme; farming tiles omit duplicate status tips.
- A sidebar shortcut opens Alice Combat Simulator in a new tab.
- Compact K/M/B numbers, coins/d income rates and XP/h experience rates.

Install with Tampermonkey, then reload the game. If updating a test version, replace its entire contents rather than running both copies. Offline net accounting needs a snapshot captured after installation. Missing costs are not treated as zero.

The script calculates locally and combines received client quotes with the officially documented public market snapshot, fetched anonymously every five minutes with shared caching and no character upload. It makes no other game queries, automates no gameplay and does not modify task queues. Fresh client quotes and depth take priority; older native sides and cached observations compare timestamps independently with the snapshot. Public snapshots never delete the client purchase-price fallback. Public top prices lack full order depth and remain estimates; bulk execution may differ. Bank liquidation labels retain received quotes and vendor prices; `≈` marks estimates. Food recommendations compare all rarities using whole-item purchase budgets for an additional day, without subtracting existing buff time. Farming uses a single-field model, excluding inter-field travel and hidden-garden obstacle clearing. Active combat uses measured rates and expected loot; Monster-list simulations start from current position and HP, use finite food stocks and carrying policies, travel to banks/fountains, account for buff expiry and XP level-ups, and average 16 deterministic samples. Loot is valued by probability expectation. Daily profit projects the next hour’s flows by 24; it does not guarantee day-long supplies or performance. Quest rewards, seasonal boxes and future room upgrades are excluded; combat includes Home doors and exit portals using received room layouts; work-level calculators do not yet support dynamic Home paths. Boss income and enhancing plans are not supported.

By SIKAer, licensed under MIT. An independent community tool, not affiliated with Deep Vein Idle. Game names, mechanism data and original interface assets remain the property of their respective owners. See [PRIVACY.md](https://github.com/SIKAdeerMX/-SIK-DVI-Insights/blob/main/PRIVACY.md) for local storage details.

The embedded XP orb texture is from [Mojang's official Bedrock samples](https://github.com/Mojang/bedrock-samples/blob/main/resource_pack/textures/entity/experience_orb.png), © Mojang AB, all rights reserved, subject to the [Minecraft EULA](https://www.minecraft.net/eula). Original game and Minecraft assets are not covered by the plugin's MIT license.

- A lightweight update reminder checks official Greasy Fork metadata on page startup and then hourly, retrying failures after 15 minutes, with a shared one-minute minimum interval. Independently mounted settings show the running version, Check now and an update-page link. A standalone notice stays visible across mobile panels. No forced installation or character uploads.

