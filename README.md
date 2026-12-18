# 超限科技：百倍核心

**Overlimit Technology: 100× Core** — a RimWorld 1.7 mod by Albinoctilux

![RimWorld 1.7](https://img.shields.io/badge/RimWorld-1.7-2f6f9f?style=flat-square)
![Harmony](https://img.shields.io/badge/Harmony-required-e07b39?style=flat-square)
![Biotech](https://img.shields.io/badge/Biotech-optional-3fa34d?style=flat-square)
![README](https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87%20%7C%20English-6b7c93?style=flat-square)

![Preview](docs/Preview.png)

作者：Albinoctilux ｜ 支持版本：RimWorld 1.7 ｜ 必需：[Harmony](https://steamcommunity.com/workshop/filedetails/?id=2009463077) ｜ 可选：Biotech、MonolynRace

[中文](#中文) · [English](#english) · [更新日志](CHANGELOG.md) · [工坊文案](docs/创意工坊文案_中英.txt)

---

## 中文

### 简介

《超限科技：百倍核心》为 RimWorld 1.7 追加一条“超限”科技线：一切超限造物都以驱动宇宙加速膨胀的熵增为代价。新研究「超限技术」解锁超限钢与超极布料、超限工作台、发电机与蓄电池、控温器、炮塔、工具柜、次元收纳器、熵提机、四把武器、四种植入物、三件装备与三种作物，以及两种超限机械体（需 Biotech）。

全部数值按原版同级 / 顶级参考物平衡：主体参照天工铸造（CeleTech）顶级装备并整体强一档；超限钢与超极布料参照米莉拉帝国（Milira Imperium）的零素与零素织物、定得略低于它们；全部可获得内容均有对齐原版尺度的市场价值，避免虚高财富推高袭击点数。制作 / 建造成本、武器射程与全部工作量保留原设定；故障、EMP 瘫痪、自爆、短路与风化等负面机制一律拆除。

### 内容总览

| 类别 | 内容 |
|---|---|
| 研究 | 超限技术（1000 点，电力正上方）解锁全部内容 |
| 材料 | 超限钢（矿脉 / 深钻 / 工作台冶炼）、超极布料（种植 / 批量纺织） |
| 建筑 | 超限发电机、超限蓄电池、超限控温器、超限炮塔、超限工作台、超限工具柜、次元收纳器、熵提机 |
| 武器 | 超限之枪「贯雷」、引雷者（标准 / 雷暴）、超限之剑「冷光」、血肉弥撒（五模式） |
| 植入物 | 超限之心、超限脊柱、超限带宽芯片、情绪稳定芯片 |
| 装备 | 超限头盔、超限装甲、超限护盾腰带（成人与儿童通用） |
| 农业 | 超极棉、高产土豆、产肉土豆（每株收获量 75） |
| 机械体 | 超限远程机、超限近战机（需 Biotech，仅可孕育） |

### 材料与制作

- **超限钢**：可采地表矿脉、深钻井钻取，或在超限工作台批量冶炼。护甲 2.4/2.3/4.8、绝缘 48/48、锋利 ×2.3、钝击 ×2.3、耐久系数 11、近战冷却 ×0.85，市场价值 12（参照米莉拉帝国零素：护甲 2.5/2.4/5.0、绝缘 50/50、锋利 ×2.4、钝击 ×2.4、耐久系数 12，略低于它；原版玻璃钢 9、金 10、铀 6）。超限钢墙体采用石砖墙（大理石墙同款）砖纹，着色冷白偏蓝 (178,196,204)，与光滑的玻璃钢墙一眼可分。
- **超限工作台**（精密装配台改造，5×2）：全部超限配方只在这张台子上制作，包括：
  - **有毒垃圾 → 中性胺**：10 包 → 1 份；研究超限技术即可解锁，不需要医药生产研究。
  - **批量纺织超极布料 x10 / x100**：只用任意布料、皮革或毛料（人皮与超极布料自身除外）；x10 为 20 纤维 → 10 超极布料（工时 180），x100 为 200 纤维 → 100 超极布料（工时 1800），按原版杂皮每份 18 工作量折算；Crafting 技能，裁缝特效与音效，允许混用多种纤维。

### 建筑

| 建筑 | 造价 | 耐久 | 市场价值 | 说明 |
|---|---|---|---|---|
| 超限发电机 | — | 3000 | 1,200 | 默认 10,000,000 W |
| 超限蓄电池 | — | 1000 | 600 | 默认 10,000,000 Wd |
| 超限控温器 | 20 超限钢 + 4 工业零部件 | 500 | 500 | -273～200 ℃，不耗电不耗燃料 |
| 超限炮塔 | — | 6000 | 1,800 | 自供电、9 连发、射程 500 格全图、单发 20 伤害、免 EMP、不自爆 |
| 超限工作台 | 400 玻璃钢 + 10 高级零部件 | 3000 | 1,500 | 精密装配台改造，5×2，全部超限配方 |
| 超限工具柜 | — | 1000 | 800 | 邻接工作台 +500% 工作速度系数，每台最多 1 个 |
| 次元收纳器 | 200 超限钢 + 4 高级零部件 | 1000 | 1000 | 2000 组容量，详见下文 |
| 熵提机 | 250 超限钢 + 8 高级零部件 | 2000 | 2000 | 2×2 提取机台，详见下文 |

全部建筑可卸载重装。建筑耐久参照天工铸造同级（原版修理按缺失 HP 逐点修复，耐久越高修满越慢）。

**次元收纳器**

- **容量与隐藏**：以原版小型物品架为蓝本，容量 **2000 组**（原版小型物品架 3 堆），不依赖 Adaptive Storage 框架。收进去的物品仍是真实物品（搬运、储存筛选、财富统计全部沿用原版），但物品本体、同格叠高效果、堆叠数字与品质文字、禁选红叉都不再绘制，鼠标也无法点选——箱子看上去永远是空的。
- **次元冷藏**：会腐烂的物品（食物、肉类、草药、蛋等）存入后自动进入冷冻状态，不会腐烂。按 0 ℃ 结算（而不是零下），受精蛋等温度敏感物不会被冻坏；腐烂进度保持进箱时的新鲜度，拿出来后按所在环境继续。
- **内容页签**：选中后在原版「储存」页签旁多出「内容」页签：顶部是原版搜索框（按名称或 defName 过滤），下方按物品定义分组列出已收纳物品（图标、名称、总件数），每行可「丢出一部分」（滑条）或「全部丢出」（不弹确认框）。页签标题显示已存种类、容量与总件数，满了会标「已满」。点击行内任意非按钮区域即选中该组代表物品并切换到原版检查栏，直接查看其状态（含冷冻 / 腐烂信息）。
- **双外观与朝向**：两套四方向贴图（金属面常态 / 宇宙星空面切换态，各 4 张 256×256 透明底 PNG）；建造时按 R 旋转；点「切换宇宙面（发光）」按钮即在金属面与发光的宇宙面之间切换（状态随存档保存）。
- **界面**：过滤掉原版为每一堆已存物品生成的「选择{物品}」命令按钮；检查面板显示次元形态、次元容量（已存 / 2000 组，满时标「已满」）与次元冷藏说明。

**熵提机**

> 通过增加宇宙的熵来实现能量利用，通过能质转化的原理，将能量变为物质提取出来。

- **订单自动生成**：仿照 Mines 2.0「矿洞」机制的 2×2 生产机台（完全自研，不依赖 Mines 2.0），启动时扫描全游戏的可开采资源矿岩，每种产物生成一条订单：钢铁、玻璃钢、白银、黄金、铀、翡翠、零部件、超限钢矿脉，以及其他模组加入的矿脉产物都会出现在「订单」页签里；同一产物只保留一条。
- **数值与公式**：每批产量 = 矿岩 `mineableYield`（不可堆叠物固定 1 个并取消 `MiningYield` 倍率），工作量 = `max(1, ceil(矿岩基础耐久 / 80)) × 60 tick`；技能 Mining、速度 `MiningSpeed`、效率 `MiningYield`、工作特效 Mine、音效 PickHit、技能学习系数 0.25；工作类型归入「采矿」。
- **与矿洞的差别**：熵提机是能量 → 物质，订单**不需要任何原料**，也**不要求地图上真有对应矿床**。
- **双外观与发光**：常态顶面为冷白金属面板（青蓝发光边条与中央同心圆核心）；点「切换宇宙面（发光）」按钮或有殖民者正在作业时，自动切换为黑洞漩涡星系顶面并发出青蓝色辉光（半径 7，无电力需求），停手约 6 tick 后自动落回金属面。建造时可旋转，四个朝向各有一张贴图。
- **工具柜加成**：可在旁边连接工具柜——超限工具柜提供 +500% 工作台速度系数（每台熵提机最多 1 个），原版工具柜 +6%；不耗电不耗燃料，耐久 2000，建造工作量 6000。

### 武器

| 武器 | 关键数值 | 市场价值 | 说明 |
|---|---|---|---|
| 超限之枪「贯雷」 | 30 连发 · 射程 500 格全图 · 单发 15 伤害 + 10 EMP · 耐久 300 | 1,500 | 四档精度 1.0，不伤己方、不抛壳 |
| 引雷者 | 标准：5 连发 · 单发 100 伤害 + 60 EMP · 射程 500 格全图 · 落雷每道 75；雷暴：冷却 2 tick 连射 · 每发 1 点真实伤害 · 落雷每 12 tick 最多一道；耐久 300 | 2,000 | 双模式（标准 / 雷暴） |
| 超限之剑「冷光」 | 80 / 150 / 130 · 耐久 300 | 2,000 | 无通用锻造材料、固定配方，永远显示贴图原貌 |
| 血肉弥撒 | 五模式：贯雷射击 / 心灵冲击 / 心灵错乱 / 生物突变 / 帝王业火炮；贯雷射击 30 连发 15 伤害 + 10 EMP、射程 500 格全图；心灵系施法距离 500 格全图；耐久 300 | 2,500 | 见下文 |

- **引雷者·雷暴模式**：不间断连续射击，每发固定 1 点真实伤害（无视加成、护甲与承伤系数，直接扣 HP）；射击途中持续落雷（攻击建筑时直接劈在被攻击处；每道同样 1 点真实伤害，轻量闪电事件、不爆炸不引燃、限频优化；去掉全部闪光 / 发光 / 亮度渐变，只保留闪电本身）。
- **帝王业火炮**：照搬原版炼狱魔王的攻城炮——最小射程 5.9 格之外全图任意选定地面、红圈蓄能 7.5 秒、800 气化伤害、半径 4.9 爆炸并引燃，不伤己方。

### 植入物

| 植入物 | 效果 | 市场价值 |
|---|---|---|
| 超限之心 | 全能力 +0.2、部件效率 2.0、愈合与免疫 ×2.5 | 2,800 |
| 超限脊柱 | 部件效率 1.25、承伤系数 0.3 | 2,800 |
| 超限带宽芯片 | 机械体带宽 +500，且机械师指挥范围覆盖全图（需 Biotech） | 1,500 |
| 情绪稳定芯片 | 彻底阻断情绪崩溃 | 800 |

### 装备

| 装备 | 耐久 | 护甲（锋 / 钝 / 热） | 保温 | 其他 | 造价 | 市场价值 |
|---|---|---|---|---|---|---|
| 超限头盔 | 1200 | 1.75 / 1.20 / 1.20 | 60 / 60 | — | 150 超限钢 + 6 高级零部件 | 800 |
| 超限装甲 | 3500 | 1.90 / 1.40 / 1.50 | 120 / 150 | 移速 +0.5、崩溃阈值 -0.25、命中 +4 | 300 超限钢 + 12 高级零部件 | 3,200 |
| 超限护盾腰带 | — | — | — | 护盾约挡 300 点弹丸伤害（能量 3 / 回充 2.6/s / 每点吸 100），略低于天工 ZG MKII（400）；可在护盾内射击；近战 / 火 / 爆炸无效；EMP 后 10 秒重启 | — | — |

- 头盔、装甲、护盾腰带均为**成人与儿童通用**（同一件）；护盾腰带不占衣物层，可与装甲同戴。
- **外观**：头盔与装甲使用冷白合金新绘贴图（全覆式头盔 + 重装胸甲与肩甲）；贴图尺寸与位置沿用初版设定（装甲为无裙甲的三视图，头盔为初版外观）；穿戴后隐藏角色身体 / 头部底图，只显示装备本体；穿超限装甲时同时隐藏内层衣物的外观（加成照常生效，头部饰品照常显示）；UI 隐藏帽子时仍显示原脸；头盔戴上后头发 / 胡须 / 眼睛不再透出。
- **墨诺灵专属外观**：启用 MonolynRace（`asel.monolynrace`）时，墨诺灵佩戴超限头盔 / 穿戴超限装甲会自动变成其海军头盔 / 海军装甲贴图，并沿用原版护甲叠层显示；未启用时不生效。
- 衬衫、裤子、儿童装甲、儿童连衫裤已归档暂停用。

### 农业

| 作物 | 产出 | 说明 |
|---|---|---|
| 超极棉 | 超极布料 | 超极布料：护甲 2.4/2.3/4.8、保温 48/48、耐久 9000、市场价值 10（参照零素织物 2.5/2.4/5.0、保温 50/50、耐久 10000，略低于它）；也可在超限工作台批量纺织 |
| 高产土豆 | 土豆 | — |
| 产肉土豆 | 牛肉 | — |

三种作物每株收获量均为 **75**，恰好等于原版土豆 / 牛肉 / 布的堆叠上限（一株即一组）；耐 -100～200 ℃，植株耐久 200。

### 机械体（需 Biotech）

| 机械体 | 护盾 | 说明 |
|---|---|---|
| 超限远程机 | 400（能量 4） | 护盾每点 100 伤害 / 回充 3.2/s |
| 超限近战机 | 600（能量 6） | 近战攻击频率约 4 倍（`MeleeCooldownFactor` 0.25，只影响机械体） |

- 共同属性：心灵敏感度 0、射击精度 1.0、承伤 1%、生命倍率 ×15、护甲 1.90/1.40/1.50（对齐超限装甲）、免疫 EMP（EMP 抗性 100%）、工作速度 200%、固定技能 12、市场价值 1,200；两台机械体已静音（关闭自带的憎恶毒蜂呼叫、受伤与死亡音效）。
- **仅可孕育**：只可玩家在机械培育器（小 / 大型均可）孕育，配方为超限钢 500 + 高级零部件 10 + 标准次生核心 2 + 对应武器 1；不会野生生成（`allowInMechClusters=false`）。

### 价值与财富

原版 1.7 中，家园地图的故事叙述者财富 = 物品财富 + 建筑财富 × 0.5 + 殖民者 / 机械体财富；物品按「市场价值 × 堆叠数」全额计入，建筑按无视耐久的市场价值计入。袭击点数的财富部分：财富 14,000 以下不计点；14k → 400k 线性升到 2400 点（约每 1,000 财富 6.2 点）；400k → 700k 升到 3600 点；700k → 1M 升到 4200 点封顶。因此本模组全部可获得内容均写入显式市场价值并对齐原版同级 / 顶级参考物（上表「市场价值」列为普通品质基础值；冷光、头盔、装甲等带品质物件仍按原版规则乘品质系数），成本、耐久、射程与战斗数值不受影响。

### 选项与派系隔离

- **选项**：发电机功率（默认 10,000,000 W）、蓄电池容量（默认 10,000,000 Wd）、建筑发光、无暴力者使用血肉弥撒、机械体自动索敌。
- **派系隔离**：本 mod 物品不会被非玩家派系生成或携带。

### 安装

1. 订阅 Steam 创意工坊版本（待发布），或下载本仓库的 `OverlimitTechnology_Workshop_20261216.zip`，解压到 `RimWorld/Mods/`，得到 `Mods/OverlimitTechnology/`。
2. 启动游戏，在 Mod 列表中启用 **Harmony** 与 **超限科技：百倍核心**（如需机械体与带宽芯片，同时启用 **Biotech**）。

### 依赖与兼容性

- **必需**：[Harmony](https://steamcommunity.com/workshop/filedetails/?id=2009463077)
- **可选**：Biotech（超限带宽芯片与两种超限机械体；未启用时自动隐藏）
- **可选**：MonolynRace（墨诺灵）——启用时超限头盔 / 装甲自动使用其专属外观；未启用时不生效
- **支持版本**：RimWorld 1.7
- 次元收纳器不依赖 Adaptive Storage 框架，熵提机不依赖 Mines 2.0

### 仓库结构

```
OverlimitTechnology/                         mod 本体，可直接放入 RimWorld/Mods/（不含源码）
OverlimitTechnology_Workshop_20261216.zip    与上方目录一致的打包压缩包
docs/Preview.png                             预览图
docs/创意工坊文案_中英.txt                   中英双语创意工坊文案（中文在前，英文在后）
CHANGELOG.md                                 逐轮更新日志（中文在前，英文在后）
README.md                                    本文件
```

### 参考与致谢

- 数值参照：天工铸造（CeleTech）、米莉拉帝国（Milira Imperium）
- 机制参考：Mines 2.0（熵提机矿洞机制）、Adaptive Storage Framework（内容页签交互）、Glitterworld Destroyer 5（全图机械指挥思路）
- 兼容适配：MonolynRace（墨诺灵专属外观）

逐轮改动记录见 [CHANGELOG.md](CHANGELOG.md)，完整中英文案见 [docs/创意工坊文案_中英.txt](docs/创意工坊文案_中英.txt)。

---

## English

### Overview

**Overlimit Technology: 100× Core** adds an "overlimit" tech branch to RimWorld 1.7: every construct runs on the entropy of an accelerating universe. The new research project *Overlimit Technology* unlocks Overlimit Steel and Super Cloth, the Overlimit Workbench, generator and battery, temperature locker, turret, tool cabinet, Dimensional Storage, Entropy Extractor, four weapons, four implants, three pieces of apparel, three crops, and two Overlimit mechanoids (requires Biotech).

Every stat is balanced against vanilla's tier-equivalent or top-tier references: the main body is benchmarked against CeleTech's top gear and sits a notch above it; Overlimit Steel and Super Cloth are benchmarked against Milira Imperium's Neutronium and Neutronium Fabric and set just below them; every obtainable item has an explicit market value on the vanilla scale so inflated wealth does not inflate raids. Build / craft costs, weapon ranges and all work amounts stay at their original values; all drawbacks (breakdowns, EMP stuns, self-detonation, short circuits, rot) are removed.

### At a Glance

| Category | Content |
|---|---|
| Research | Overlimit Technology (1000 pts, above Electricity) unlocks everything |
| Materials | Overlimit Steel (surface veins / deep drill / workbench smelting), Super Cloth (farming / bulk weaving) |
| Buildings | Overlimit Generator, Battery, Temperature Locker, Turret, Workbench, Tool Cabinet, Dimensional Storage, Entropy Extractor |
| Weapons | Overlimit Gun "Thunderpiercer", Thunderbringer (Standard / Storm), Overlimit Sword "Coldlight", Flesh Mass (five modes) |
| Implants | Overlimit Heart, Overlimit Spine, Overlimit Bandwidth Chip, Emotional Stabilizer Chip |
| Apparel | Overlimit Helmet, Overlimit Armor, Overlimit Shield Belt (adults and children) |
| Agriculture | Super Cotton, High-Yield Potato, Meat Potato (75 yield per plant) |
| Mechanoids | Overlimit Ranged Mech, Overlimit Melee Mech (Biotech; gestated only) |

### Materials & Crafting

- **Overlimit Steel**: from surface veins, deep drills, or batch smelting at the Overlimit Workbench. Armor 2.4/2.3/4.8, insulation 48/48, sharp ×2.3, blunt ×2.3, HP factor 11, melee cooldown ×0.85, market value 12 (benchmarked against Milira Imperium's Neutronium — armor 2.5/2.4/5.0, insulation 50/50, sharp ×2.4, blunt ×2.4, HP factor 12 — and set just below it; vanilla plasteel 9, gold 10, uranium 6). Walls built from it use the vanilla stone-brick texture (like marble walls) in a cold bluish-white tone (178,196,204), clearly distinct from smooth plasteel walls.
- **Overlimit Workbench** (5×2 Fabrication Bench refit): all Overlimit recipes are crafted here only, including:
  - **Toxic waste → neutroamine**: 10 wastepacks → 1 neutroamine; unlocked by Overlimit Technology research alone, no Medicine Production research needed.
  - **Bulk weaving Super Cloth x10 / x100**: any cloth, leather or wool only (human leather and Super Cloth itself excluded); x10: 20 textiles → 10 Super Cloth (180 work), x100: 200 textiles → 100 Super Cloth (1800 work), work matched to vanilla patchleather (18 per unit); Crafting skill, Tailor effect and sound, mixing different textiles allowed.

### Buildings

| Building | Cost | HP | Market value | Notes |
|---|---|---|---|---|
| Overlimit Generator | — | 3000 | 1,200 | 10,000,000 W default |
| Overlimit Battery | — | 1000 | 600 | 10,000,000 Wd default |
| Overlimit Temperature Locker | 20 Overlimit Steel + 4 industrial components | 500 | 500 | -273–200 °C, no power or fuel |
| Overlimit Turret | — | 6000 | 1,800 | Self-powered, 9-round burst, map-wide range 500, 20 damage per shot, EMP-immune, no self-detonation |
| Overlimit Workbench | 400 plasteel + 10 spacer components | 3000 | 1,500 | Fabrication Bench refit, 5×2, all Overlimit recipes |
| Overlimit Tool Cabinet | — | 1000 | 800 | +500% work-table speed factor when adjacent, max 1 per workbench |
| Dimensional Storage | 200 Overlimit Steel + 4 spacer components | 1000 | 1000 | 2,000 stacks, see below |
| Entropy Extractor | 250 Overlimit Steel + 8 spacer components | 2000 | 2000 | 2×2 extraction bench, see below |

Every building can be uninstalled and reinstalled. Building HP follows CeleTech's tier (vanilla repair restores missing HP one point at a time, so higher max HP means much longer repairs).

**Dimensional Storage**

- **Capacity & hidden contents**: modelled on the vanilla small shelf, capacity **2,000 stacks** (vanilla small shelf: 3), with no Adaptive Storage Framework dependency. Stored items remain real Things (hauling, storage filters and wealth counting stay vanilla), but item sprites, stack-offset visuals, stack numbers, quality labels and forbidden marks are no longer drawn, and hidden items cannot be clicked — the shelf always looks empty.
- **Dimensional cold storage**: perishable items (food, meat, herbal medicine, eggs, etc.) stored inside are frozen and never rot. Treated as 0 °C rather than sub-zero, so temperature-sensitive items such as fertilized eggs (`minSafeTemperature = 0`) are not harmed; rot progress stays at the value it had when stored and resumes once taken out.
- **Contents tab**: next to the vanilla Storage tab, a Contents tab with the vanilla search box (filters by label or defName) and a list grouped by item def (icon, name, total count), with drop-partial (slider) and drop-all (no confirmation dialog) buttons per row. The header shows stored kinds, capacity and total count, marking "（已满）" when full. Clicking anywhere on a row outside the buttons selects that stored stack and switches to the vanilla inspect pane, which directly shows its state (including frozen / rot info).
- **Two appearances & orientation**: two four-direction texture sets (metal shell as default, cosmic galaxy panel as toggled state; four 256×256 transparent PNGs each). Rotatable with R while placing; the "切换宇宙面（发光）" button toggles between the metal shell and the glowing cosmic panel (persisted in saves).
- **UI**: the per-stack "Select {thing}" gizmos that vanilla creates for each stored stack are filtered out; the inspect pane shows the form, capacity (stored / 2,000 stacks, with a "full" marker) and cold-storage note.

**Entropy Extractor**

> "By increasing the entropy of the universe it draws on energy, and by mass-energy conversion it condenses that energy into matter."

- **Auto-generated bills**: a 2×2 production bench modelled on Mines 2.0's mine shaft (fully self-contained, no Mines 2.0 dependency). At startup it scans every minable resource rock and creates one bill per product: steel, plasteel, silver, gold, uranium, jade, components, the Overlimit Steel vein and other mods' ore products all show up in the Bills tab; one bill per product.
- **Numbers & formula**: yield = the rock's `mineableYield` (non-stackable products stay at 1 with the `MiningYield` multiplier removed); work amount = `max(1, ceil(base HP / 80)) × 60 ticks`; skill Mining, speed `MiningSpeed`, efficiency `MiningYield`, effect Mine, sound PickHit, skill learn factor 0.25; handled by the Mining work type.
- **Difference from a mine shaft**: energy becomes matter directly — bills need **no ingredients** and **no deposit on the map**.
- **Two appearances & glow**: a cold-white metal top (cyan glowing edge strips and a central circular core) by default; the toggle button or an actively working colonist switches the top to a black-hole vortex galaxy panel with a cyan glow (radius 7, no power needed), falling back about 6 ticks after work stops. Rotatable when placed, one texture per direction.
- **Tool cabinet bonus**: links to adjacent tool cabinets — the Overlimit Tool Cabinet adds +500% work-table speed factor (max 1 per extractor) and the vanilla Tool Cabinet +6%; no power or fuel, 2000 HP, WorkToBuild 6000.

### Weapons

| Weapon | Key stats | Market value | Notes |
|---|---|---|---|
| Overlimit Gun "Thunderpiercer" | 30-round burst · map-wide range 500 · 15 damage + 10 EMP per shot · 300 HP | 1,500 | All four accuracy bands 1.0; never hurts friendlies, no shells |
| Thunderbringer | Standard: 5-round burst · 100 damage + 60 EMP per shot · map-wide range 500 · 75-damage follow-up bolts; Storm: 2-tick cooldown continuous fire · 1 true damage per shot · bolts at most every 12 ticks; 300 HP | 2,000 | Two modes (Standard / Storm) |
| Overlimit Sword "Coldlight" | 80 / 150 / 130 · 300 HP | 2,000 | Fixed recipe with no forging material, so it always shows the texture as drawn |
| Flesh Mass | Five modes: Thunderpiercer shot / psychic shock / psychic insanity / biomutation / hellsphere cannon; shot mode 30-round burst, 15 damage + 10 EMP, map-wide range 500; psychic modes map-wide cast range 500; 300 HP | 2,500 | See below |

- **Thunderbringer · Storm mode**: uninterrupted fire with exactly 1 true damage per shot (ignores bonuses, armor and damage multipliers; deducted directly from HP) while lightning keeps striking around the target (or the attacked structure when shooting walls) for 1 true damage each — lightweight visual bolts, no explosion or ignition, rate-limited, with no flashes/glows/brightness fades (only the bolts themselves).
- **Hellsphere cannon**: copies the Apocriton's siege gun — pick ground anywhere on the map beyond a 5.9-cell minimum range, 7.5 s charge under a red ring, 800 vaporize damage, radius 4.9 blast that ignites the area and spares friendlies.

### Implants

| Implant | Effect | Market value |
|---|---|---|
| Overlimit Heart | +0.2 all capacities, 2.0 part efficiency, 2.5× healing/immunity | 2,800 |
| Overlimit Spine | 1.25 part efficiency, 0.3 incoming damage factor | 2,800 |
| Overlimit Bandwidth Chip | +500 mech bandwidth and map-wide command range for the mechanitor (needs Biotech) | 1,500 |
| Emotional Stabilizer Chip | Prevents mental breaks entirely | 800 |

### Apparel

| Apparel | HP | Armor (sharp / blunt / heat) | Insulation | Other | Cost | Market value |
|---|---|---|---|---|---|---|
| Overlimit Helmet | 1200 | 1.75 / 1.20 / 1.20 | 60 / 60 | — | 150 Overlimit Steel + 6 spacer components | 800 |
| Overlimit Armor | 3500 | 1.90 / 1.40 / 1.50 | 120 / 150 | +0.5 move speed, -0.25 mental break threshold, +4 accuracy | 300 Overlimit Steel + 12 spacer components | 3,200 |
| Overlimit Shield Belt | — | — | — | Stops about 300 projectile damage (3 energy / 2.6/s recharge / 100 per point), slightly below CeleTech's ZG MKII (400); can fire from inside the shield; useless vs melee/fire/explosions; 10 s restart after EMP | — | — |

- Helmet, armor and shield belt are **shared by adults and children** (same item); the shield belt uses no apparel layer and stacks with armor.
- **Look**: new cold-white alloy art (full-face helmet + heavy cuirass with pauldrons); sprites keep the original size and position (three-view armor without tassets, helmet in its first-cut look). Worn gear hides the pawn's underlying body/head base graphic so only the gear shows; wearing the armor also hides every other garment underneath (visual only — stat bonuses still apply, headgear still shows); hiding the hat in the UI still shows the face; hair, beard and eyes stay hidden under the helmet.
- **Monolyn look**: with MonolynRace (`asel.monolynrace`) enabled, a Monolyn wearing the Overlimit Helmet / Armor automatically switches to its marine helmet / marine armor textures with vanilla armor layering; inactive when MonolynRace is not enabled.
- Shirt, Pants, Armor (Child) and Romper (Child) are archived and disabled for now.

### Agriculture

| Crop | Yield | Notes |
|---|---|---|
| Super Cotton | Super Cloth | Super Cloth: armor 2.4/2.3/4.8, insulation 48/48, 9000 HP, market value 10 (benchmarked against Neutronium Fabric 2.5/2.4/5.0, insulation 50/50, 10000 HP and set just below it); also bulk-woven at the Overlimit Workbench |
| High-Yield Potato | Potatoes | — |
| Meat Potato | Beef | — |

Every crop yields **75** per plant, exactly one full vanilla stack of potatoes / beef / cloth; tolerate -100–200 °C, 200 HP.

### Mechanoids (Biotech)

| Mechanoid | Shield | Notes |
|---|---|---|
| Overlimit Ranged Mech | 400 (4 energy) | 100 damage per point / 3.2 per second recharge |
| Overlimit Melee Mech | 600 (6 energy) | Melee attack rate roughly ×4 (`MeleeCooldownFactor` 0.25, mechanoid only) |

- Shared stats: psychic sensitivity 0, shooting accuracy 1.0, 1% incoming damage, ×15 health, 1.90/1.40/1.50 armor matching the Overlimit Armor, EMP-immune (100% EMP resistance), 200% work speed, fixed skill 12, market value 1,200; both are silent (the built-in Apocriton call, wounded and death sounds are removed).
- **Gestated only**: player-gestated in either mech gestator (small or large) from 500 Overlimit Steel + 10 spacer components + 2 standard subcores + one matching weapon; never spawns wild (`allowInMechClusters=false`).

### Wealth & Raid Points

In vanilla 1.7, storyteller wealth for a home map = item wealth + 0.5 × building wealth + colonist/mechanoid wealth; items count full "market value × stack count", buildings count market value ignoring hit points. Raid points from wealth: nothing below 14,000; 14k → 400k rises linearly to 2,400 points (~6.2 points per 1,000 wealth); 400k → 700k rises to 3,600; 700k → 1M rises to 4,200 (cap). Every obtainable item and building in this mod therefore has an explicit market value on the vanilla scale (the "Market value" columns above are normal-quality base values; quality items such as Coldlight, helmet and armor still get vanilla quality multipliers); costs, HP, ranges and combat stats are unchanged.

### Options & Faction Isolation

- **Options**: generator power (default 10,000,000 W), battery capacity (default 10,000,000 Wd), building glow, non-violent Flesh Mass users, mech auto-engage.
- **Faction isolation**: other factions never spawn or carry this mod's items.

### Installation

1. Subscribe on Steam Workshop (to be released), or download `OverlimitTechnology_Workshop_20261216.zip` from this repository and extract it into `RimWorld/Mods/` so that `Mods/OverlimitTechnology/` exists.
2. Launch the game and enable **Harmony** and **Overlimit Technology: 100× Core** in the mod list (plus **Biotech** for mechanoids and the bandwidth chip).

### Requirements & Compatibility

- **Required**: [Harmony](https://steamcommunity.com/workshop/filedetails/?id=2009463077)
- **Optional**: Biotech (Overlimit Bandwidth Chip and the two Overlimit mechanoids; hidden if disabled)
- **Optional**: MonolynRace — when enabled, the Overlimit Helmet / Armor use the race's own marine helmet / armor textures; inactive otherwise
- **Game version**: RimWorld 1.7
- Dimensional Storage does not depend on Adaptive Storage Framework; Entropy Extractor does not depend on Mines 2.0

### Repository Layout

```
OverlimitTechnology/                         mod files, ready for RimWorld/Mods/ (no source)
OverlimitTechnology_Workshop_20261216.zip    same folder, zipped
docs/Preview.png                             preview image
docs/创意工坊文案_中英.txt                    bilingual Workshop copy (Chinese first, English second)
CHANGELOG.md                                 round-by-round changelog (Chinese first, English second)
README.md                                    this file
```

### References & Credits

- Stat references: CeleTech (天工铸造), Milira Imperium (米莉拉帝国)
- Mechanic references: Mines 2.0 (Entropy Extractor), Adaptive Storage Framework (Contents tab interaction), Glitterworld Destroyer 5 (map-wide mech command idea)
- Compatibility: MonolynRace (Monolyn look for Overlimit apparel)

Round-by-round notes live in [CHANGELOG.md](CHANGELOG.md); full bilingual copy is in [docs/创意工坊文案_中英.txt](docs/创意工坊文案_中英.txt).
