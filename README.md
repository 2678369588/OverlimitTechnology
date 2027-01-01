# 超限科技：百倍核心

**Overlimit Technology: 100× Core**. A RimWorld 1.7 mod by Albinoctilux.

![RimWorld 1.7](https://img.shields.io/badge/RimWorld-1.7-2f6f9f?style=flat-square)
![Harmony required](https://img.shields.io/badge/Harmony-required-e07b39?style=flat-square)
![Biotech optional](https://img.shields.io/badge/Biotech-optional-3fa34d?style=flat-square)
![Steam Workshop](https://img.shields.io/badge/Steam-Workshop-1b2838?style=flat-square)

![Preview](docs/Preview.png)

![Shuli wing-flap three-view](docs/cover-wings.gif)

![Skill showcase](docs/cover-skills.png)

作者：Albinoctilux ｜ 支持版本：RimWorld 1.7 ｜ 必需：Harmony ｜ 可选：Biotech、MonolynRace（其他官方 DLC 均为可选，缺 DLC 自动降级）

[Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3858141374) · [中文](#中文) · [English](#english) · [更新日志](CHANGELOG.md)

---

## 中文

### 这是什么

《超限科技：百倍核心》为 RimWorld 1.7 增加一条“超限”科技线。所有超限科技的产物，都以驱动宇宙加速膨胀产生的熵增为代价：机器不烧燃料，靠推高熵值换取时空能，再用它完成转化、提取和凝结。

研究「超限技术」一次解锁全部内容。内容去掉了故障、EMP 瘫痪、自爆、短路和风化这些常见麻烦，各物品与建筑的市场价值也对齐原版同级物品，避免财富虚高推高袭击点数。

### 内容一览

| 类别 | 内容 |
|---|---|
| 研究 | 「超限技术」一项研究解锁全部内容 |
| 材料 | 超限钢（矿脉 / 深钻 / 冶炼）、超极布料（种植 / 批量纺织） |
| 建筑 | 超限发电机、超限蓄电池、超限控温器、超限炮塔、超限工作台、超限工具柜、次元收纳器、熵提机 |
| 武器 | 贯雷、引雷者（标准 / 雷暴）、冷光、血肉弥撒（五种模式；不需 Anomaly） |
| 植入物 | 超限之心、超限脊柱、超限机控芯片、情绪稳定芯片 |
| 装备 | 超限头盔、超限装甲、超限护盾腰带（成人与儿童通用）、实验服（仅枢璃可穿） |
| 农业 | 超极棉、高产土豆、产肉土豆（每株收成刚好一组） |
| 机械体 | 超限远程机、超限近战机、研析机（需 Biotech，只能孕育） |
| 角色 | 枢璃·熵零（仿生种；生成与回归按钮默认正常显示，可在模组设置里改为仅神模式） |

### 物品图鉴

![物品图鉴 1：建筑与材料](docs/guide-1-buildings.png)

![物品图鉴 2：武器与装备](docs/guide-2-weapons.png)

![物品图鉴 3：机械体](docs/guide-3-mechs.png)

![物品图鉴 4：设施与作物](docs/guide-4-facilities.png)

![物品图鉴 5：植入体](docs/guide-5-implants.png)

### 玩法要点

- **材料与工作台**：超限钢能从地表矿脉开采、用深钻井钻取，也能在工作台批量冶炼，还能像普通金属一样用于建造原版墙、门、自动门、武器与装备（超限钢造的门和自动门是冷钢蓝防爆门门扇，与超限钢墙同色系：普通门带深色竖直长方形门把手，自动门带深色方形门把手；超限钢造的墙、门和自动门会发出 1 格白光（光照上限 50%），还能像电缆一样导电，墙和普通门不耗电，自动门照常耗电）；超极布可以种超极棉，也能用普通布料、皮革或毛料（人皮除外）批量纺织。超限工作台负责全部超限配方，还能把有毒垃圾变成中性胺（需 Biotech）。
- **建筑**：超限发电机默认输出一千万瓦，蓄电池默认储能一千万瓦时，数值可在模组设置中调整；超限控温器不耗电、不烧燃料，可把房间锁定在 -273～200 ℃ 之间的任意温度；超限炮塔自供电、覆盖整张地图，免疫 EMP，不会自爆，受损后会自动修复，每约 4 秒恢复 250 点耐久；超限工具柜给旁边的工作台提供 +500% 工作速度系数，每台工作台最多连一个。
- **次元收纳器与熵提机**：次元收纳器容量 2000 组，存入后物品本体、堆叠数字和品质文字全部隐藏，检查面板只显示容量与外观；箱内自带冷藏，会腐烂的物品放进去就不再腐烂；「内容」页签可以搜索，也可以丢出一部分或全部；外壳有金属面和宇宙面两套贴图，可随时切换。熵提机是一台 2×2 的提取机台，在「订单」页签里下达矿物提取单后，殖民者用采矿技能作业，不需要任何原料，也不要求地图上有对应矿床；订单列表会自动收录全游戏可开采矿脉的产物，作业时顶面会切换成发光的宇宙面。
- **武器**：贯雷三十连发、全图射程，每发附带 EMP；引雷者可切换五连发标准模式和连续射击的雷暴模式，雷暴每发只扣一点无视护甲与减伤的真实伤害，并持续引落闪电，被雷暴射击或落雷命中的敌人移动速度会被压到 0.5 格/秒（持续 3 秒，重复命中刷新）；冷光是一把半秒一击的能量长剑；血肉弥撒可在射击、心灵冲击、心灵错乱、生物突变和帝王业火炮之间切换，帝王业火炮沿用原版炼狱魔王的攻城炮，弹丸重着色为深红 / 猩红，与暗红枪身呼应。冷光的命中音效是劈砍加中后段电弧，选中或装备时有出鞘声。血肉弥撒不需要 Anomaly：配方用 20 个额外的高级零部件替代 10 个暗黑超凡碎片（合计 25 高级零部件），生物突变在启用 Anomaly 时把目标变成血肉兽、没有 Anomaly 时改为一次 200 点钝击重创，帝王业火炮的瞄准特效与音效也换成本模组自带的副本。全部超限武器不会对殖民者（友方）造成伤害，可在模组设置「超限科技」里关闭「超限武器不伤害殖民者（友方）」来允许友伤。玩家殖民者手持这几把武器时会亮起纯视觉冷光细电弧：引雷者炮身电弧最密，偶尔落下一道细雷丝到炮口；贯雷从枪管延伸到枪口；冷光挥砍时刃上电弧拉长；血肉弥撒缠绕暗红到鲜红的钩状血光闪电，炮口偶尔迸出短促红弧；千羽风暴的翼片拖着冷白电弧，不影响伤害、判定和光照。
- **植入物与装备**：超限之心强化几乎全部身体机能，并加速自愈与免疫恢复；超限脊柱把部件效率提到 125%，并把所有伤害的承受系数压到三成；超限机控芯片提供 +500 机械带宽，并让机械师的指挥范围覆盖全图；情绪稳定芯片彻底阻断精神崩溃。超限头盔和超限装甲成人与儿童都能穿，穿上后身体与内层衣物不显示；超限护盾腰带约可挡三百点弹丸伤害，不占衣物层，可以边开枪边挨打，EMP 不会击溃或清零护盾；实验服是最外层（Shell）外套，只有枢璃能穿，研究 +5%、异常研究 +10%。
- **作物**：超极棉、高产土豆、产肉土豆在 -100～200 ℃ 都能生长，一株收成刚好一组。
- **机械体**：全部只能通过机械体培育器孕育，不会野生生成，免疫 EMP。超限远程机保留搬运机的作业能力，固定装备全图射程并附带 EMP 的「贯雷」；超限近战机同样保留搬运作业，固定装备能量长剑「冷光」；两台都在大型培育器孕育，重量级为中型，负重 350 kg。三台机械体都能使用小型与大型机械充电站，被击中后不会被武器的抑止能力减速，热能护甲 200%。研析机只启用研究这一项工作，需要机械师接管并设为工作模式才会自己上研究台；涂装跟随原版「管理机械族」面板顶部的颜色，自带近战与护盾可作自卫。

### 枢璃·熵零

枢璃·熵零是仿生种人形角色。名和昵称都是「枢璃」，姓「熵零」，角色信息里显示为「枢璃 熵零」。她默认开启灭火、就医、医生、修养、基本、烹饪、建造、锻造、缝制、艺术、制作、搬运、清洁、黑暗调查和研究，默认启用自我治疗，未征召时默认反应为「反击」，也能格斗和射击。启用 Biotech 时，她靠机械能量运转：能量低于 25% 自行去充电站，殖民者可背去；平时只消耗能量，能量降到 10% 时冻结能量、改消耗饮食条，饮食条耗尽后才继续消耗剩余的 10% 能量，能量归零才休眠，饿着也不会营养不良；身上固定植入一枚超限机控芯片（+500 机械带宽，指挥范围覆盖全图）。没有 Biotech 时，机械能量、仿生种基因、机控中枢与超限机控芯片都不会出现，枢璃改用普通饮食。无论是否启用 DLC，她都不需要舒适、室外、睡眠、药物，仍在意美观，崩溃临界值极低；能负重 300 kg，被击中后不会被武器的抑止能力减速，热能护甲 200%；机控中枢与超限机控芯片都挂在大脑部位；她会自动眨眼，并随状态切换专注、疼痛、愤怒、微笑表情，眉毛独立一层显示在头发上方；固定特质为过目不忘、速学者、无性恋、善良和俊俏，做的饭不会引起食物中毒。

启用 Biotech 时，她的基因是完美免疫、不衰、无痕身躯、超凡代谢、不老、无需呼吸、不孕、无需睡眠和铁胃；天赋在升空俯冲、静滞脉冲、千羽风暴三项之外，还有机械长跃与机械复活。没有 Biotech 时，这些基因、机械长跃与机械复活不出现，只保留三项自研天赋。启用 Biotech 时，收起羽翼可用机械长跃，展开羽翼后换成升空俯冲；两者贴身也能起跳，俯冲掠向远处落点，落地引发电磁爆炸并把落点附近的敌人全部强制眩晕 30 秒。机械复活点选 9.9 格内任意机械体的尸体或尸体附近的地面，把落点 5 格内所有已死亡的机械体拉起来，改归你方并全部交给枢璃指挥，不限死亡时间、重量级与充能。静滞脉冲以自身为中心引爆 8.9 格范围的电磁爆炸，冷却 8 秒；千羽风暴让枢璃猛地扇动羽翼，朝面前的扇形区域倾泻约 3 秒不断流的翼片弹幕，扇面长 19 格、全角 60°，冷却 8 秒，最多锁定 24 个玩家一方以外的 Pawn，并额外锁定最多 24 个建筑，每片主翼片造成 240 点斩击伤害并穿透 150% 护甲，没死的 Pawn 会被强制眩晕 30 秒。千羽风暴只放过殖民者玩家一方的 Pawn，敌对、中立与野生动物以及墙体建筑都会被切到；升空俯冲和静滞脉冲不伤殖民者、不毁建筑。其中「无需呼吸」来自 Odyssey，机械长跃沿用 Biotech 的跳跃机制，升空俯冲、静滞脉冲、千羽风暴与机械复活由本模组提供。

外形使用专属的躯干、头部和头发贴图。新召唤时会自带极佳品质的超极布料衬衫、超极布料裤子和防弹背心，并佩戴超限护盾腰带；旧存档里的同款衬衫与裤子也会换成超极布料。同时穿内层与中层时显示针织马甲，只穿内层时显示正装衬衫，穿除实验服以外的外层服饰时显示双排扣长大衣，穿超限装甲或动力甲、执政官甲、真空服等全身装甲类服饰时显示白瓷全身甲。戴超限头盔、配套全身装甲的头盔（海军、斥候、圣装斥候、圣装海军、骑士、圣装骑士、机械领主、真空服头盔）、机械指挥官头盔或机控耳机（集成、无线、矩阵耳机、枪械联控器）时，显示不遮脸的翼冠耳机甲；其余头饰——没有对应全身装甲的头盔（简易、防弹、儿童、灵质头盔），以及软帽、兜帽、头巾或面罩类——一律显示深灰贝雷帽。另外可以穿专属的实验服。她穿上的衣物会自动重排成贴合身形的样子；同时戴多件头饰只显示其中一件，穿超限装甲时不显示身体与内层衣物，戴头盔时脸部与头发照常露出。背后有一对陶瓷散热鳍片配冷白偏蓝超限钢骨架的机械羽翼，平时静静收在背后；选中她时可以隐藏或展开这对羽翼，默认展开。展开时翼面会闪冷光细电弧，征召浮空时更密；收起后不再出现。征召时若羽翼展开，她会扇动羽翼浮空，移动速度提高 50%；收起羽翼或取消征召后落地。

背景故事为幼年「零号基准体」、成年「熵零守望者」。她原本是一颗由军官大脑裂解扫描而成的高级次生核心，后来成为多核仿生大脑的零号主核。作为零号主核，她不受腐化方尖碑复制、畸变与绑架方尖碑、负面心灵仪式、精神崩溃、亡灵 / 金立方 / 金属恐怖控制、食尸鬼化、器官摘取、低科技义体安装与次生核扫描影响；心灵宰杀与心灵冲击会反噬施术者，死亡拒绝仪式仍可接受，普通伤害与战斗照常。

每个存档最多一位枢璃。她离开地图满游戏内一小时后会自动回归；如果死亡，尸体会在 3 秒后带着折跃特效消失，她随即回到殖民地。建筑菜单「超限科技」页签默认正常显示两个按钮；只有开启模组设置「枢璃的生成 / 回归命令只允许在神模式下出现」后，才只在开发者神模式下显示：

- 「召唤枢璃·熵零」：首次生成，或在她离图、被收起时召回；已在地图上时会提示无需召唤，已死亡时会提示她将在几秒后折跃回归。
- 「让枢璃·熵零从此存档消失」：把她连同装备、物品栏、健康、技能与关系一起收起保存，不删除角色；收起期间不会自动回归，再点「召唤枢璃·熵零」即可原样取回。已死亡时无法收起。

### 安装

1. 在 Steam 创意工坊订阅本模组。
2. 在 Mod 列表启用 **Harmony** 与 **超限科技：百倍核心**。只有 Harmony 是必需依赖：启用 **Biotech** 时可用三种机械体、超限机控芯片、机械长跃与机械复活、枢璃的仿生种基因与机械能量、有毒垃圾制中性胺；没有 Biotech 时这些内容自动不加载，枢璃以 Core 版登场（普通饮食，只保留升空俯冲、静滞脉冲、千羽风暴），其余内容照常可用。Anomaly、Royalty、Ideology、Odyssey 都是可选 DLC；血肉弥撒不需要 Anomaly。

次元收纳器不依赖 Adaptive Storage，熵提机不依赖 Mines 2.0；本模组的物品不会被非玩家派系生成或携带。

如果用 Combat Extended，只需正常启用 CE 与本模组即可自动套用兼容设置；不启用 CE 的存档完全不受影响。

### 依赖与兼容

- **必需**：[Harmony](https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077)
- **可选**：Biotech（机械体、超限机控芯片、机械长跃与机械复活、枢璃的仿生种基因与机械能量、有毒垃圾制中性胺）
- **可选**：Anomaly（血肉弥撒的生物突变在启用时把目标变成血肉兽；没有时改为重创；其余内容不依赖）
- **可选**：Royalty / Ideology / Odyssey（仅对应属性字段按是否启用自动显示，如无需呼吸基因、真空抗性、心灵熵上限等）
- **可选**：MonolynRace（墨诺灵穿戴超限头盔 / 装甲时使用专属外观）
- **可选**：Combat Extended（CE；订阅并启用后自动加载兼容层，不启用时保持原样）
- **版本**：RimWorld 1.7

#### Combat Extended（CE）兼容说明

兼容层放在模组目录的 `CE/` 下，由 `LoadFolders.xml` 的 `IfModActive="CETeam.CombatExtended"` 条件挂载，`About.xml` 的 `loadAfter` 保证排在 CE 之后。CE 不是必需依赖：不装 CE 或不开 CE 时，`CE/` 里的 Defs、Patches 和程序集都不会加载，游戏行为和未做兼容前一致。

- **统一弹药口径 `12×64mm 超限电荷`**：三种枪（贯雷、引雷者、血肉弥撒）和超限炮塔共用同一个弹药组 `AmmoSet`、同一种弹药物品（`Ammo_OT_12x64Overlimit`）。不拆普通、穿甲、离子子型号；弹体沿用青白电荷光梭外观，每发附 EMP。引雷者雷暴模式是纯能量模式，不耗弹。
- **弹药制造**：在超限工作台（`OT_Workbench`）制造，一次用 15 超限钢 + 1 高级零部件产出 500 发，研究沿用「超限技术」（`OT_OverlimitTech`）。新造出的枪自带满首匣，之后按正常消耗从库存备弹装填。
- **弹匣与装填**：贯雷弹匣 150（3.0 秒换弹）、引雷者 60（3.5 秒）、血肉弥撒 120（3.0 秒）；炮塔弹匣 180 并保持满弹自供电，不会卡在换弹状态。
- **射程与弹道**：射程仍为 500 全图，散布（`ShotSpread` 0.2～0.3）和晃动（`SwayFactor` 0～0.05）很低。弹丸走 CE 弹道与视线判定：飞行途中会被墙、屋顶或掩体挡住，不再穿过掩体直击。
- **机制保留**：
  - 免友伤按模组设置执行，默认不伤害玩家派系的小人、动物与机械体（近战同样保留）。
  - 引雷者标准模式命中未死的敌对目标后仍追加 5 道落雷；雷暴模式仍是每发固定 1 点真实伤害、减速到 0.5 格/秒（3 秒）并不断落雷。
  - 血肉弥撒的心灵冲击、心灵错乱、生物突变（无 Anomaly 时改为 200 点钝击重创，钝穿换算为 CE 单位）原样保留；帝王业火炮保留 7.5 秒蓄能、最小 5.9 格、全图落点、半径 4.9 格的 800 气化爆炸与免友伤，并且不消耗仓库备弹。
  - 超限炮塔保留 4.5 格手动溅射（只伤敌）与多路齐射（每秒最多额外打 2 个目标），齐射改发统一弹丸并走 CE 发射接口。
  - 千羽风暴翼片穿甲换算为 CE 单位（100 mm 穿甲），枢璃的超限脊柱 30% 承伤与雷暴真伤逻辑未改。
- **防具、近战与机械体换算**：
  - 超限装甲：锐利 30 mm RHA、钝器 45 MPa、热能 0.7、电击抗性 50%（`ArmorRating_Electric` 0.5），`Bulk 80 / WornBulk 12`；超限头盔：锐利 25、钝器 40、热能 0.55、电击抗性 30%；实验服按轻防具换算。
  - 超限护盾腰带不会被 EMP 清空或击破护盾：在护盾吸收计算前拦截 EMP 对护盾的扣能，EMP 效果照常作用于佩戴者。
  - 近战武器、拳头和枪托的近战工具换成 `ToolCE`，补上毫米 / MPa 穿甲；冷光三段攻击保留原伤害与 0.5 秒间隔。
  - 超限远程机和近战机的护甲换算为 22 mm / 45 MPa（热能 0.8），承伤系数从 0.01 放宽到 0.1，避免 CE 枪械打在身上完全没反应；研析机与枢璃的承伤系数保持原值。

因为游戏内可见文案规范不在 `About` 描述与武器说明里点名 CE，所以安装后武器面板不会显示“兼容”字样，差异体现在实际弹匣、弹道和数值结算上。

### 更多

- [Steam 创意工坊页面](https://steamcommunity.com/sharedfiles/filedetails/?id=3858141374)
- [逐轮更新日志](CHANGELOG.md)
- [工坊页文案（中英）](docs/创意工坊文案_中英.txt)

---

## English

### What it is

Overlimit Technology: 100× Core adds an Overlimit tech line to RimWorld 1.7. Every Overlimit creation is paid for with the entropy increase of an accelerating universe: its machines burn no fuel, raise entropy to draw spacetime energy, then use that energy to convert, extract and condense matter.

One research project, Overlimit Technology, unlocks the whole branch. The mod removes breakdowns, EMP stuns, self-detonation, short circuits and deterioration, and sets every item and building to a market value on the vanilla scale so wealth and raid points stay reasonable.

### What's inside

| Category | Content |
|---|---|
| Research | Overlimit Technology, one project that unlocks everything |
| Materials | Overlimit Steel (veins / deep drill / smelting), Super Cloth (farming / bulk weaving) |
| Buildings | Overlimit Generator, Battery, Temperature Locker, Turret, Workbench, Tool Cabinet, Dimensional Storage, Entropy Extractor |
| Weapons | Thunderpiercer, Thunderbringer (Standard / Storm), Coldlight, Flesh Mass (five modes; no Anomaly needed) |
| Implants | Overlimit Heart, Overlimit Spine, Mech-Control Chip, Emotional Stabilizer Chip |
| Apparel | Overlimit Helmet, Overlimit Armor, Overlimit Shield Belt (adults and children), Lab Coat (Shuli only) |
| Agriculture | Super Cotton, High-Yield Potato, Meat Potato (one full stack per plant) |
| Mechanoids | Overlimit Ranged Mech, Overlimit Melee Mech, Researchoid (Biotech; gestated only) |
| Character | Shuli, the humanoid Overlimit Research Android (summon and return buttons show in normal play by default; can be limited to God mode in mod settings) |

### Item guides

![Item guide 1: Buildings and materials](docs/guide-1-buildings.png)

![Item guide 2: Weapons and equipment](docs/guide-2-weapons.png)

![Item guide 3: Mechanoids](docs/guide-3-mechs.png)

![Item guide 4: Facilities and crops](docs/guide-4-facilities.png)

![Item guide 5: Implants](docs/guide-5-implants.png)

### How it plays

- **Materials and workbench**: Overlimit Steel can be mined from surface veins, deep-drilled or smelted in batches at the workbench, and works like ordinary metal for vanilla walls, doors, autodoors, weapons and equipment. Doors and autodoors built from it have cold steel-blue blast-door leaves that match the walls: the plain door has a dark vertical rectangular handle, while the autodoor has a dark square handle. Walls, doors and autodoors built from it also give off white light for 1 tile (light capped at 50%) and conduct power like a cable, with walls and plain doors drawing nothing and autodoors keeping their normal power draw. Super Cloth comes from Super Cotton or from bulk weaving with ordinary cloth, leather or wool (human leather excluded). The Overlimit Workbench handles every Overlimit recipe and turns toxic wastepacks into neutroamine (requires Biotech).
- **Buildings**: the Overlimit Generator outputs 10,000,000 W and the Battery stores 10,000,000 Wd by default, both adjustable in mod settings. The Temperature Locker holds a room at any temperature from -273 °C to 200 °C without power or fuel. The Overlimit Turret is self-powered, covers the whole map, ignores EMP and never self-detonates. It repairs itself when damaged, restoring 250 hit points about every 4 seconds. The Tool Cabinet gives a nearby workbench a +500% work speed factor, one per bench.
- **Dimensional Storage and Entropy Extractor**: Dimensional Storage holds 2,000 stacks. Stored items, stack counts and quality labels are hidden, and the inspect pane shows capacity and skin. Perishables inside stay frozen; the Contents tab supports search and partial or full drops; the shell switches between a metal face and a cosmic face. The Entropy Extractor is a 2×2 bench: queue mineral extraction bills and colonists work them with Mining skill, with no ingredients and no deposit required. Bills cover every minable product in the game, and the top switches to a glowing cosmic face while work is under way.
- **Weapons**: Thunderpiercer fires 30 rounds across the whole map, each with EMP. Thunderbringer switches between a five-round Standard mode and a continuous Storm mode; each Storm shot deals one point of true damage that ignores armor and mitigation and keeps calling down lightning, and enemies hit by Storm shots or lightning have their move speed forced down to 0.5 cells/s for 3 seconds, refreshed on every hit. Coldlight is an energy longsword with a 0.5-second swing. Flesh Mass switches among Shoot, Psychic Slaughter, Psychic Coma, Biomutation and Hellsphere Cannon, the last being the Apocriton's siege cannon with its shells recolored deep crimson to match Flesh Mass's dark-red body. Coldlight's hit sound is a slash with an electric arc in the second half, and selecting or equipping it gives a metallic draw. Flesh Mass needs no Anomaly: its recipe uses 20 extra advanced components instead of 10 dark archotech shards (25 advanced components total), Biomutation turns the target into a flesh beast when Anomaly is active and deals 200 blunt damage when it is not, and the Hellsphere Cannon's aiming effects and sounds are bundled copies inside this mod. Overlimit weapons never harm colonists (friendlies); turn off "Overlimit weapons never harm colonists (friendlies)" in the Overlimit Technology mod settings to allow friendly fire. When held by player colonists, Thunderpiercer, Thunderbringer and Coldlight show purely visual cold-light arcs: Thunderbringer crackles most across its body with an occasional thin streak onto its muzzle, Thunderpiercer arcs from barrel to muzzle, and Coldlight stretches its blade arcs when swung; Flesh Mass is wreathed in dark-red to bright-red hooked blood-lightning with short red flares at its muzzle, and Wing Tempest blades trail cold-white arcs. Damage, hit checks and lighting are unchanged.
- **Implants and apparel**: Overlimit Heart boosts almost every body function and speeds healing and immunity. Overlimit Spine raises part efficiency to 125% and reduces every incoming damage factor to 30%. The Mech-Control Chip adds +500 mech bandwidth and map-wide command range. The Emotional Stabilizer Chip prevents mental breaks. Overlimit Helmet and Armor fit adults and children and hide the body and inner layers when worn. The Overlimit Shield Belt absorbs about 300 points of projectile damage, takes no apparel layer, lets you keep firing and shrugs off EMP without losing its shield. The Lab Coat is a Shell-layer coat for Shuli only, with +5% research and +10% entity study.
- **Crops**: Super Cotton, High-Yield Potato and Meat Potato grow from -100 °C to 200 °C, and each plant yields one full stack.
- **Mechanoids**: all are gestated only, never spawned in the wild, and immune to EMP. The Overlimit Ranged Mech keeps the hauler work types and carries Thunderpiercer with map-wide range and EMP on every shot. The Overlimit Melee Mech also keeps hauler work and carries the energy longsword Coldlight. Both are gestated in the Large MechGestator, are Medium weight class and carry 350 kg. All three mechs can use both small and large mech chargers, are not slowed by weapon stopping power when hit, and have 200% heat armor. The Researchoid enables only Research work and heads to a research bench on its own once a mechanitor sets it to Work mode. Its paint follows the vanilla mech color chosen at the top of the Mechanoids panel, and it carries a melee attack and a shield for self-defense.

### Shuli

Shuli is the humanoid Overlimit Research Android. Her given name and nickname are both "枢璃" and her family name is "熵零", shown in the info panel as "枢璃 熵零". By default she has firefighting, patient care, doctoring, bed rest, basic work, cooking, construction, smithing, tailoring, art, crafting, hauling, cleaning, dark study and research enabled, with self-tending on, she retaliates against nearby enemies when undrafted, and she can also fight in melee or with guns. When Biotech is active, she runs on mech energy: below 25% she seeks a charger, and colonists can carry her there. She normally drains only energy; at 10% energy is frozen while her food bar drains; once food runs out, the last 10% energy drains, and she shuts down at 0. She never gets malnutrition from hunger, and she always has a Mech-Control Chip implanted (+500 mech bandwidth, map-wide command range). Without Biotech, mech energy, bionic genes, the mechlink and the Mech-Control Chip do not appear, and she eats ordinary food. Either way she needs no comfort, the outdoors, sleep or drugs, still cares about beauty, and has an extremely low mental break threshold. Both her mechlink and her Mech-Control Chip sit in her brain; she blinks on her own and switches among focused, pain, angry and smiling expressions, with a separate brow layer drawn above her hair. She can carry 300 kg, is not slowed by weapon stopping power when hit, and has 200% heat armor; her fixed traits are Great Memory, Fast Learner, Asexual, Kind and Pretty, and her cooking never causes food poisoning.

When Biotech is active, her genes are Perfect Immunity, Non-senescent, Scarless, Archite Metabolism, Ageless, Breathless, Sterile, Never sleep and Strong Stomach, and her abilities are Mech Longjump, Aerial Dive, Mech Resurrection, Stasis Pulse and Wing Tempest. Without Biotech, those genes, Mech Longjump and Mech Resurrection do not appear, leaving only the three abilities this mod provides. With Biotech, Mech Longjump works only with her wings folded; unfolded wings replace it with Aerial Dive. Both can target cells right next to her. Aerial Dive carries her to a distant landing spot, sets off an EMP blast and stuns every enemy in range for 30 seconds. Mech Resurrection targets any mechanoid corpse within 9.9 cells, or the ground near one, raises every dead mechanoid within 5 cells of the landing point, turns them over to your side and assigns them all to Shuli, regardless of corpse age, weight class or charges. Stasis Pulse blasts the 8.9-cell area around her with EMP on an 8-second cooldown; Wing Tempest has Shuli snap her wings wide and pour out one unbroken stream of wing blades in a cone in front of her for about 3 seconds, 19 cells long and 60 degrees wide, on an 8-second cooldown, locking up to 24 non-player-side pawns plus up to 24 buildings, each main blade dealing 240 cut damage at 150% armor penetration and forcing any pawn left alive into a 30-second stun. Only pawns on the player's side are spared; hostiles, neutrals, wild animals and buildings are all cut. Aerial Dive and Stasis Pulse harm no colonists and damage no buildings. Breathless comes from Odyssey; Mech Longjump uses Biotech's jump mechanics; Aerial Dive, Stasis Pulse, Wing Tempest and Mech Resurrection are provided by this mod.

She uses custom torso, head and hair art. A newly summoned Shuli arrives with excellent-quality shirt, pants and flak vest, plus an Overlimit Shield Belt. With an inner and middle layer on, she shows the knit vest look; with only an inner layer, she shows the formal shirt; any outer garment other than her Lab Coat shows the double-breasted overcoat, and Overlimit Armor or full-body armor such as power armor, cataphract armor or a vacsuit shows a white ceramic suit. Overlimit Helmet, helmets paired with full-body armor (marine, recon, prestige recon, prestige marine, cataphract, prestige cataphract, mechlord and vacsuit helmets), the mechcommander helmet and mech headsets (integrator, airwire, array, gunlink) show an open winged headset helm that leaves her face uncovered; every other head piece—helmets with no matching full-body armor (simple, flak, kid and eltex helmets), soft hats, hoods and masks—shows a dark grey beret. She can also wear her own Lab Coat. Any garment she puts on refits itself to her body. Only one head item shows when several are worn. Overlimit Armor hides her body and inner layers, while helmets leave her face and hair visible. A pair of mechanical wings—ceramic heat-sink fins on a cold white-blue overlimit-steel frame—rests behind her; select her to hide or unfold them, shown by default. When drafted with her wings unfolded, she flaps them, hovers above the ground and moves 50% faster; hiding her wings or leaving draft grounds her. While shown, the wings flicker with thin cold-light arcs, more often when she is drafted and hovering; hidden wings show none.

Her backstories are "零号基准体" in childhood and "熵零守望者" in adulthood. She began as an advanced subcore scanned from an officer's brain and later became the zeroth core of a multi-core bionic brain. As the zeroth core, she is unaffected by corrupted-obelisk duplication, mutator and abductor obelisks, harmful psychic rituals, mental breaks, revenant, golden cube and metalhorror control, ghoulification, organ harvesting, low-tech prosthetics and subcore scanning. Psychic slaughter and psychic shock reflect onto the caster, Death Refusal still works on her, and ordinary damage and combat apply as usual.

One Shuli per save. If she leaves the map, she returns on her own after one in-game hour. If she dies, her corpse vanishes with the skip effect after 3 seconds and she returns to the colony. The Overlimit category in the Architect menu shows the two buttons in normal play by default; only when "枢璃的生成 / 回归命令只允许在神模式下出现" (Shuli's summon / return commands appear only in God mode) is turned on in the mod settings do they show in developer-mode God mode only:

- "召唤枢璃·熵零" (Summon Shuli): spawns her for the first time, or recalls her when she is off-map or stowed away. If she is already on a map, it says no summon is needed; if she is dead, it says she will skip back in a few seconds.
- "让枢璃·熵零从此存档消失" (Stow Shuli away): puts her, her gear, inventory, health, skills and relationships into storage. Nothing is deleted. She does not return on her own while stowed; click Summon Shuli to bring her back unchanged. She cannot be stowed while dead.

### Installation

1. Subscribe on Steam Workshop.
2. Enable **Harmony** and **Overlimit Technology: 100× Core** in the mod list. Harmony is the only required dependency: with **Biotech** you get the three mechanoids, the Mech-Control Chip, Mech Longjump and Mech Resurrection, Shuli's bionic genes and mech energy, and wastepack-to-neutroamine; without it those parts are not loaded, Shuli appears in her Core form (ordinary food, with Aerial Dive, Stasis Pulse and Wing Tempest), and everything else works as usual. Anomaly, Royalty, Ideology and Odyssey are optional; Flesh Mass needs no Anomaly.

Dimensional Storage does not depend on Adaptive Storage, and the Entropy Extractor does not depend on Mines 2.0. Other factions never spawn or carry this mod's items.

With Combat Extended enabled alongside this mod, the support layer activates on its own; saves without CE are untouched.

### Requirements

- **Required**: [Harmony](https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077)
- **Optional**: Biotech (mechanoids, Mech-Control Chip, Mech Longjump and Mech Resurrection, Shuli's bionic genes and mech energy, wastepack-to-neutroamine)
- **Optional**: Anomaly (Biomutation turns the target into a flesh beast when active and deals heavy damage when not; nothing else depends on it)
- **Optional**: Royalty / Ideology / Odyssey (only the matching stat fields appear when active, such as the Breathless gene, vacuum resistance and psychic entropy limit)
- **Optional**: MonolynRace (Monolyn-specific look for the Overlimit Helmet and Armor)
- **Optional**: Combat Extended (CE; its support layer loads automatically when CE is active, and nothing changes without CE)
- **Game version**: RimWorld 1.7

#### Combat Extended (CE) support

The support layer lives in `CE/` and is mounted by `LoadFolders.xml` with `IfModActive="CETeam.CombatExtended"`, while `loadAfter` in `About.xml` keeps it after CE. CE is not a hard dependency: without CE (or with it turned off), none of `CE/Defs`, `CE/Patches` or the bridge assembly in `CE/Assemblies` is loaded, and the mod behaves exactly as before.

- **One unified caliber, 12×64mm Overlimit Charge**: all three guns (Thunderpiercer, Thunderbringer, Flesh Mass) and the Overlimit Turret share one `AmmoSet` and one ammo item (`Ammo_OT_12x64Overlimit`). There are no separate normal, AP or ion subtypes; projectiles keep the pale-cyan charge bolt look and add EMP on hit. Thunderbringer's Storm mode is pure energy and uses no ammo.
- **Crafting ammo**: made at the Overlimit Workbench (`OT_Workbench`) with 15 Overlimit Steel + 1 advanced component per 500 rounds, unlocked by the same Overlimit Technology research (`OT_OverlimitTech`). Newly crafted guns come with a full first magazine and draw later refills from ammo in stockpiles.
- **Magazines and reloads**: Thunderpiercer holds 150 (3.0 s reload), Thunderbringer 60 (3.5 s), Flesh Mass 120 (3.0 s); the turret holds 180 and is kept topped up on its internal power feed, so it never stalls on reload.
- **Range and ballistics**: range stays 500 (whole map) with very low spread (`ShotSpread` 0.2–0.3) and sway (`SwayFactor` 0–0.05). Shots follow CE ballistics and line-of-sight rules, so walls, roofs and cover block them instead of being ignored.
- **Mechanics kept**:
  - Friendly fire follows the mod setting (on by default, sparing player-faction pawns, animals and mechanoids, melee included).
  - Thunderbringer Standard still calls down 5 follow-up bolts on a hostile target left alive. Storm still deals 1 true damage per hit, slows to 0.5 cells/s for 3 s, and keeps lightning falling.
  - Flesh Mass keeps Psychic Slaughter, Psychic Coma and Biomutation (200 blunt damage when Anomaly is off, with CE blunt penetration), and Hellsphere Cannon keeps its 7.5 s charge, 5.9 min range, map-wide ground target, 4.9-cell radius 800 Vaporize blast and friendly-fire protection, without spending stockpiled ammo.
  - The Overlimit Turret keeps its 4.5-cell hostile-only splash and multishot (up to 2 extra targets per second); extra volleys now fire the unified CE projectile through CE's launch API.
  - Wing Tempest blade penetration is converted to CE units (100 mm penetration). The Overlimit Spine's 30% damage factor and Storm's true damage are unchanged.
- **Armor, melee and mech conversion**:
  - Overlimit Armor: Sharp 30 mm RHA, Blunt 45 MPa, Heat 0.7, Electric resistance 50% (`ArmorRating_Electric` 0.5), `Bulk 80 / WornBulk 12`. Overlimit Helmet: Sharp 25, Blunt 40, Heat 0.55, Electric 30%. The Lab Coat uses light-armor values.
  - The Overlimit Shield Belt is not emptied or broken by EMP: a high-priority hook intercepts EMP shield drain before the shield absorbs it, while the EMP effect itself still reaches the wearer.
  - Melee tools on weapons, fists and gun barrels are `ToolCE` entries with mm RHA / MPa penetration; Coldlight keeps its three attacks and 0.5 s cooldown.
  - Overlimit Ranged and Melee mechs have armor converted to 22 mm / 45 MPa (Heat 0.8), and their damage-taken factor is relaxed from 0.01 to 0.1 so CE guns can hurt them. The Researchoid's and Shuli's damage factors stay at their original values.

In-game descriptions deliberately do not mention CE (per this mod's text rules), so weapon cards will not show a compatibility note; the difference shows up in magazines, projectile flight and stat values.

### More

- [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3858141374)
- [Changelog](CHANGELOG.md)
- [Workshop page copy (CN / EN)](docs/创意工坊文案_中英.txt)
