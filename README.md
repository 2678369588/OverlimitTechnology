# 超限科技：百倍核心（Overlimit Technology: 100× Core）

> RimWorld 1.7 ｜ 作者：Albinoctilux ｜ 必需：Harmony ｜ 可选：Biotech

![Preview](docs/Preview.png)

## 中文

### 简介
在原版核心内容之上追加一条“超限”科技线：**超限技术**。一切超限造物都以驱动宇宙加速膨胀的熵增为代价。全部武器、护甲、炮塔、机械体、植入物、材料、作物与建筑均已重新平衡（2026-12-17，第五十至六十一轮）：主体参照天工铸造（CeleTech）顶级装备，整体比它强一档；超限钢与超极布料参照米莉拉帝国（Milira Imperium）的零素与零素织物、定得略低于它们；超限发电机与蓄电池、工具柜、带宽芯片、作物耐温与雷暴模式按作者要求保留或恢复强势数值；第五十三轮把全部可获得内容的市场价值（财富值）改为显式数值并对齐原版同级 / 顶级参考物，避免虚高财富推高袭击点数；第五十五轮新增次元收纳器（容量 2000 组，收纳物品与堆叠文字完全隐藏，带可搜索的「内容」页签）；第五十七轮去掉「全部丢出」确认框、隐藏每堆已存物品的「选择{物品}」命令按钮，并在检查面板显示次元容量（已存 / 2000 组，满时标「已满」）；第六十轮重做为两套四方向贴图（金属面常态 / 宇宙星空面切换态）、建造时可旋转，点「切换宇宙面（发光）」按钮即在金属面与发光的宇宙面之间切换；第六十七轮为次元收纳器加入次元冷藏（会腐烂物品存入即冷冻、不会腐烂）；第六十五轮新增熵提机（仿照 Mines 2.0 矿洞机制的 2×2 生产机台：订单自动覆盖全游戏可开采矿脉产物、不需要任何原料，两套四方向贴图，常态金属顶面，点按钮或有殖民者作业时切换为宇宙面并发光，并可与工具柜连接获得 +500% 工作台速度系数；第六十九轮换用新绘双外观贴图并归档旧图；第七十轮把超限控温器造价降为 20 超限钢并精修全部文案；第七十一轮修复超限装甲与超限头盔的配方继承问题，并为超极布料新增超限工作台批量纺织配方；第七十二轮把批量纺织改为只耗纤维、工作量对齐原版杂皮，并为超限带宽芯片加入全图机械指挥；第七十三轮关闭两台超限机械体自带的憎恶毒蜂音效；第七十四轮确认中性胺转化只需超限技术研究、与医药生产无联动；第七十五轮修掉超限技术研究卡片上由其它模组配方引起的「联动解锁 医药生产：中性胺」一行；第七十六轮为超限头盔 / 超限装甲加入墨诺灵（MonolynRace）专属外观，穿戴时自动变成墨诺灵自己的海军头盔 / 海军装甲贴图）。制作/建造成本、武器射程与全部工作量保留原设定，故障、EMP 瘫痪、自爆、短路与风化等负面机制一律拆除。

### 内容
- **研究**：新研究卡“超限技术”（电力正上方，1000 点）解锁全部内容。
- **材料与制作**：超限钢可采地表矿脉、深钻井钻取，或在**超限工作台**（精密装配台改造，5×2）批量冶炼；所有超限配方只在这张台子上制作，另有“有毒垃圾转化为中性胺”（10 包 → 1 份；只研究超限技术即可解锁，不需要医药生产研究）与“批量纺织超极布料x10 / x100”（只用任意布料、皮革或毛料，人皮与超极布料自身除外；x10 为 20 纤维 → 10 超极布料，x100 为 200 纤维 → 100 超极布料，工时 180 / 1800，按原版杂皮每份 18 工作量折算，Crafting 技能，裁缝特效与音效，允许混用多种纤维）。超限钢材质强度参照米莉拉帝国的零素并定得略低于它（零素：护甲 2.5/2.4/5.0、绝缘 50/50、锋利 ×2.4、钝击 ×2.4、耐久系数 12；超限钢：护甲 2.4/2.3/4.8、绝缘 48/48、锋利 ×2.3、钝击 ×2.3、耐久系数 11、近战冷却 ×0.85），市场价值 12（原版玻璃钢 9、金 10、铀 6）；用超限钢砌成的墙体自第六十一轮起改用石砖墙（大理石墙同款）砖纹，着色仍为冷白偏蓝 (178,196,204)，与光滑的玻璃钢墙一眼可分。
- **建筑**：超限发电机（默认 10,000,000 W，耐久 3000）、超限蓄电池（默认 10,000,000 Wd，耐久 1000）、超限控温器（造价 20 超限钢 + 4 工业零部件；-273～200 ℃，不耗电不耗燃料，耐久 500）、超限炮塔（自供电、9 连发、射程 500 格全图、单发 20 伤害、免 EMP、不自爆，耐久 6000）、超限工作台（耐久 3000，造价 400 玻璃钢 + 10 高级零部件）、超限工具柜（邻接工作台 +500% 工作速度系数，每台最多 1 个，耐久 1000）、次元收纳器（两套四方向贴图，常态金属面、点按钮切换为宇宙星空面并发光，建造时可旋转，容量 2000 组，收纳物品与堆叠文字完全隐藏，检查面板显示次元形态与已存 / 2000 组容量，带可搜索的「内容」页签，箱内次元冷藏（食物等会腐烂物品存入即冷冻、不会腐烂），耐久 1000）、熵提机（仿照 Mines 2.0 矿洞机制的 2×2 提取机台：在「订单」页签下达提取订单，订单自动覆盖全游戏可开采矿脉产物，不需要原料，以采矿技能作业；两套四方向贴图，常态冷白金属顶面，点「切换宇宙面（发光）」按钮或有殖民者作业时切换为星系顶面并发出青蓝色辉光，建造时可旋转，可连接工具柜（超限工具柜 +500% 工作速度系数，每台熵提机最多 1 个），耐久 2000，造价 250 超限钢 + 8 高级零部件，不耗电不耗燃料）；全部可卸载重装。建筑耐久参照天工铸造同级（原版修理按缺失 HP 逐点修复，耐久越高修满越慢）。
- **武器**：超限之枪“贯雷”（30 连发、射程 500 格全图、单发 15 伤害 + 10 EMP，耐久 300）、双模式（标准 / 雷暴）的引雷者（标准 5 连发、单发 100 伤害 + 60 EMP、射程 500 格全图、落雷每道 75；雷暴为取消预热与装填停顿的连射（冷却 2 tick），每发 1 点真实伤害，落雷每 12 tick 最多一道，耐久 300）、超限之剑“冷光”（80 / 150 / 130，耐久 300；无通用锻造材料、固定配方，永远显示贴图原貌）、以及五模式（贯雷射击 / 心灵冲击 / 心灵错乱 / 生物突变 / 帝王业火炮）的“血肉弥撒”（贯雷射击 30 连发 15 伤害 + 10 EMP、射程 500 格全图；心灵冲击/心灵错乱/生物突变施法距离 500 格全图；耐久 300）；引雷者·雷暴模式不间断连续射击，每发固定 1 点真实伤害（无视加成、护甲与承伤系数，直接扣 HP），射击途中持续落雷（攻击建筑时直接劈在被攻击处；每道同样 1 点真实伤害，轻量闪电事件、不爆炸不引燃、限频优化；为照顾光敏人群去掉全部闪光/发光/亮度渐变，只保留闪电本身）；帝王业火炮照搬原版炼狱魔王的攻城炮（最小射程 5.9 格之外全图任意选定地面、红圈蓄能 7.5 秒、800 气化伤害、半径 4.9 爆炸并引燃，不伤己方）；第六十一轮起全部武器四档精度拉满 1.0（100%）；全部不伤己方、不抛壳。
- **植入物**：超限之心（全能力 +0.2、部件效率 2.0、愈合与免疫 ×2.5）、超限脊柱（部件效率 1.25、承伤系数 0.3）、超限带宽芯片（机械体带宽 +500，且机械师指挥范围覆盖全图，需 Biotech）、情绪稳定芯片（彻底阻断情绪崩溃）。
- **装备**：超限头盔 / 超限装甲，成人与儿童通用（同一件）；数值参照天工铸造顶级动力甲与头盔（头盔 1200 耐久、护甲 1.75/1.20/1.20、保温 60/60；装甲 3500 耐久、护甲 1.90/1.40/1.50、保温 120/150，并附带移速 +0.5、崩溃阈值 -0.25、命中 +4 等温和加成）；2026-12-17 换用新绘贴图（冷白合金全覆式头盔 + 重装胸甲与肩甲），穿戴后隐藏角色身体/头部底图（只显示装备本体，避免任何体型与装甲视觉冲突）；第六十一轮修复 UI 隐藏帽子后面部消失（此时仍显示原脸）；穿超限装甲时同时隐藏所有穿在里面的衣物（只隐藏外观，加成照常生效；头部饰品照常显示）；贴图按初版大小与位置放置（超限装甲为无裙甲的新三视图，头盔恢复初版外观）；头盔戴上后头发/胡须/眼睛不再透出。第六十三轮新增**超限护盾腰带**（原版护盾腰带改，冷白+青蓝新贴图）：可在护盾内射击，护盾约挡 300 点弹丸伤害（能量 3 / 回充 2.6/s / 每点吸 100），略低于天工 ZG MKII（400），近战/火/爆炸无效，EMP 后 10 秒重启；成人儿童通用、不占衣物层、可与装甲同戴。衬衫、裤子、儿童装甲、儿童连衫裤已归档暂停用。第七十一轮修复超限装甲与超限头盔的配方：去掉从原版动力装甲底子继承来的 100 玻璃钢、20 铀（装甲）与 40 玻璃钢（头盔），现在分别只需 300 超限钢 + 12 高级零部件与 150 超限钢 + 6 高级零部件。第七十六轮：墨诺灵（MonolynRace）佩戴超限头盔 / 穿戴超限装甲时，外观自动换成墨诺灵自己的海军头盔 / 海军装甲贴图（与穿原版海军装甲时相同），并沿用原版护甲叠层显示（不隐藏墨诺灵的身体、脸与内层衣物）；未启用墨诺灵时不生效。
- **农业**（第五十四轮：每株收获量 = 一组 75）：超极棉 → 超极布料（护甲 2.4/2.3/4.8、保温 48/48、耐久 9000、市场价值 10；参照零素织物 2.5/2.4/5.0、保温 50/50、耐久 10000 并定得略低）、高产土豆、产肉土豆（收获牛肉）；三种作物每株收获量均为 75，恰好等于原版土豆 / 牛肉 / 布的堆叠上限（均为 75），一株即一组；耐 -100～200 ℃、植株耐久 200。第七十一轮起超极布料也可在超限工作台用任意布料、皮革或毛料（人皮与超极布料自身除外）批量纺织；第七十二轮去掉超限钢，只耗纤维，工作量参照原版杂皮（每份 18）：x10 为 20 纤维 → 10 超极布料（工时 180），x100 为 200 纤维 → 100 超极布料（工时 1800）。
- **机械体（需 Biotech）**：超限远程机、超限近战机（第六十一轮：心灵敏感度 0、射击精度 1.0、承伤 1%、生命倍率 ×15、护甲 1.90/1.40/1.50 对齐超限装甲、护盾参照天工铸造 ZG 腰带＝每点 100 伤害 / 回充 3.2/s，远程机 4 点＝400、近战机第六十二轮起 6 点＝600；两台免疫 EMP（EMP 抗性 100%，眩晕归零）；近战机攻击频率约 4 倍（MeleeCooldownFactor 0.25，只影响机械体）；整体弱于备份前极致版、强于削废版；工作速度 200%、固定技能 12）；只可玩家在机械培育器（小/大型均可）孕育，配方为超限钢 500 + 高级零部件 10 + 标准次生核心 2 + 对应武器 1，不会野生生成。第七十三轮：关闭两台机械体自带的憎恶毒蜂（Apocriton）呼叫、受伤与死亡音效，改为完全静音（武器开火等其它音效不变）。
- **选项**：发电机功率（默认 10,000,000 W）、蓄电池容量（默认 10,000,000 Wd）、建筑发光、无暴力者使用血肉弥撒、机械体自动索敌。
- **派系隔离**：本 mod 物品不会被非玩家派系生成或携带。

### 第七十六轮（2026-12-18）

- 超限头盔 / 超限装甲接入墨诺灵（MonolynRace，`asel.monolynrace`）专属外观：新增 `Patches/OT_MonolynApparel.xml`，在墨诺灵启用时（`PatchOperationFindMod` 匹配显示名 `Monolyn Race`）往其种族 `MNRace` 的 HAR 2.0 `alienRace/graphicPaths/apparel/individualPaths` 追加两条映射：`OT_Apparel_Helmet` → `Things/Races/Monolyn/Apparel/Vanilla/MarineHelmet`、`OT_Apparel_Armor` → `Things/Races/Monolyn/Apparel/Vanilla/MarineArmor`（与墨诺灵为原版海军头盔 `Apparel_PowerArmorHelmet` / 海军装甲 `Apparel_PowerArmor` 配置的两条映射完全相同）。
- 原理：墨诺灵的“穿原版服饰自动换自己贴图”由 HAR 2.0 的 `ApparelGraphicsOverrides.individualPaths`（`Dictionary<ThingDef, ExtendedGraphicTop>`，按服饰 ThingDef 查找）实现；`ApparelGraphicUtility.GetPath → GetOverride` 命中后直接用种族贴图绘制，因此墨诺灵穿上超限头盔 / 装甲会自动显示其海军头盔 / 海军装甲贴图。
- 配套 `Source/HideBodyForOTApparel.cs`：对 `MNRace` 跳过本模组的「隐藏身体 / 头部底图与内层衣物」逻辑，让墨诺灵的海军头盔（露脸）与海军装甲按原版护甲叠层显示；其他种族与原有外观不变。不改墨诺灵原文件，也不改本模组服饰的数值、配方与可用性；未启用墨诺灵时补丁整段不执行。

### 第七十五轮（2026-12-18）

- 超限技术研究卡片的解锁栏不再出现「联动解锁 医药生产：中性胺」：配方 `OT_MakeNeutroamineFromWastepack` 的前置仍只有 `OT_OverlimitTech`。该行来自原版按“产物物品”给解锁项分组——已启用的 MonolynRace（`asel.monolynrace`）在 `1.6/1.7 Defs/Recipes/InformationRecipes.xml` 里定义了 `ASEL.MonolynRecipeDef` `FabricateNeutroamine`（`researchPrerequisites = MedicineProduction`，产物 `Neutroamine ×5`，继承自 `RecipeDef`），所以原版 `ResearchProjectDef.get_UnlockedDefs` 让 `MedicineProduction` 的解锁列表也包含 `Neutroamine`，分组标题就显示成「UnlockedWith 医药生产」（中文「联动解锁 医药生产：」）。
- 修复：新增 `Source/OT_ResearchUnlockDisplay.cs`，用 Harmony postfix 挂在 `ResearchPrerequisitesUtility.UnlockedDefsGroupedByPrerequisites` 上，仅对 `OT_OverlimitTech` 把 `unlockedBy` 非空的联动分组拆掉、其中的 Def 并入普通「解锁：」分组，卡片只显示本项目自己的解锁内容；不改任何配方的 `researchPrerequisite`，也不改 MonolynRace 的定义，配方可用性与已有存档不受影响。

### 第七十四轮（2026-12-18）

- 中性胺转化只依赖超限技术：配方 `researchPrerequisite` 只有 `OT_OverlimitTech`，全模组 XML 与 C# 都不引用 `MedicineProduction`（医药生产）或 `DrugProduction`（成瘾品生产），也没有任何相关补丁；原版引擎里配方可用性（`RecipeDef.AvailableNow`）只检查配方自身的研究前置（IL 实证），不存在“研究医药生产后联动解锁”的默认逻辑。研究完超限技术、建好超限工作台即可直接下单「有毒垃圾转化为中性胺」。
- 配方描述与 About / README 中英文案写明“研究超限技术即可，不需要医药生产”；顺手修正 About 英文材料段里第七十二轮批量纺织遗留的旧原料描述（去掉超限钢，x10 为 20 纤维 → 10 超极布料、x100 为 200 纤维 → 100 超极布料，工时 180 / 1800，允许混用纤维）。

### 第七十三轮（2026-12-18）

- 关闭两台超限机械体自带的憎恶毒蜂（Apocriton）音效：删除两处 `lifeStageAges` 里的 `soundWounded` / `soundDeath` / `soundCall`（原本指向 `Pawn_Mech_Apocriton_Wounded` / `_Death` / `_Call`）；原版生命阶段音效为 null 时直接不播放（`Pawn_CallTracker.DoCall` → `LifeStageUtility.PlayNearestLifestageSound`），机械体不再发出呼叫、受伤、死亡声；武器开火等其它音效不变。

### 第七十二轮（2026-12-18）

- 批量纺织超极布料 x10 / x100 去掉超限钢原料，只用任意布料、皮革或毛料（人皮与超极布料自身除外）；工作量参考原版杂皮（`Make_Patchleather`：900 工作量产 50 份，即 18 / 份），x10 工时 6000 → 180、x100 工时 60000 → 1800。
- 超限带宽芯片新增全图机械指挥：植入者若已是机械师，指挥范围不再受原版 24.9 格限制，同一张地图上任意位置的机械体都能照常下令，选中已征召机械体时也不再画 24.9 格半径圈。思路参考 Glitterworld Destroyer 5 - Mechanoid Addon 的机械师控制芯片（`GD_ControlRangelink` / `GD_ControlRangelinkImplant`，满级时控制距离不受地图限制），用 Harmony 补丁挂在 `MechanitorUtility.InMechanitorCommandRange` 与 `Pawn_MechanitorTracker.DrawCommandRadius` 上；跨地图仍按原版处理。

### 第七十一轮（2026-12-18）

- 修复超限装甲与超限头盔配方：原版父模板 `ApparelArmorPowerBase` / `ApparelArmorHelmetPowerBase` 自带 `costList`，XML 继承按子节点名合并列表，导致装甲一直残留 100 玻璃钢 + 20 铀、头盔残留 40 玻璃钢；两处 `costList` 加 `Inherit="False"` 整表替换，装甲只需 300 超限钢 + 12 高级零部件、头盔只需 150 超限钢 + 6 高级零部件。
- 超限工作台新增“批量纺织超极布料x10 / x100”：任意布料、皮革或毛料（人皮与超极布料自身除外）加超限钢，x10 为 20 纤维 + 10 超限钢 → 10 超极布料，x100 为 200 纤维 + 100 超限钢 → 100 超极布料；两档工时 6000 / 60000，Crafting 技能，裁缝特效与音效，允许混用多种纤维。

### 第七十轮（2026-12-18）
- 超限控温器造价：超限钢 100 → 20，工业零部件 4 不变。
- 全模组文案精修：去掉破折号与生硬句式，其余数值与机制未改。

### 第六十三轮（2026-12-17）
- 新增**超限护盾腰带**：原版护盾腰带改，冷白+青蓝新贴图（作者供图去底去水印）。
- 可在护盾内射击（关闭 blocksRangedWeapons 禁射旗标，IL 确认只此一处拦截）。
- 护盾有效 300（能量 3 / 回充 2.6/s / 每点吸 100），略低于天工 ZG MKII 的 400；EMP 击溃后 10 秒重启。

### 第六十二轮（2026-12-17）
- 两台机械体免疫 EMP（EMPResistance=1，EMP 眩晕时长归零；EMP 不扣血）。
- 近战机近战攻击频率提高约 4 倍（MeleeCooldownFactor 0.25，只作用于机械体，玩家手里同名的剑不变）。
- 近战机护盾由 400 提高到 600 有效伤害（能量 4→6）；远程机保持 400。

### 第六十一轮（2026-12-17）
- 全部武器近/短/中/远精度拉满 1.0；超限工作台造价改为 400 玻璃钢 + 10 高级零部件；超限装甲配方去掉铀。
- 修复穿戴超限装备并在 UI 隐藏帽子后人物面部消失；超限钢墙体改为砖纹贴图，与玻璃钢墙区分。
- 机械体心灵敏感度 0、射击精度拉满、承伤 1%、护甲对齐超限装甲、护盾对齐天工铸造，生命倍率 ×15。

### 价值与财富值（2026-12-17 第五十三轮）
原版 1.7 中，家园地图的故事叙述者财富 = 物品财富 + 建筑财富 × 0.5 + 殖民者 / 机械体财富；物品按“市场价值 × 堆叠数”全额计入，建筑按无视耐久的市场价值计入。袭击点数的财富部分：财富 14,000 以下不计点；14k → 400k 线性升到 2400 点（约每 1,000 财富 6.2 点）；400k → 700k 升到 3600 点；700k → 1M 升到 4200 点封顶。另有每名自由殖民者 15 → 140 → 200 点、机械体按战斗力量另计，再乘难度、适应、天数与随机系数。因此虚高市价会直接推高袭击点数；本轮为全部可获得内容写入显式市场价值并对齐原版同级 / 顶级参考物：
- 材料：超限钢 60 → 12（原版钢 1.9 / 铀 6 / 玻璃钢 9 / 金 10）；超极布料 15 → 10（原版布 1.5 / 超细纤维 4 / 魔鬼素布 5.5 / 超织物 9）。
- 植入物：超限之心、超限脊柱 ≈10,694 → 2,800（原版仿生器官 ≈1,029 / archotech 2,800）；带宽芯片 6,000 → 1,500（原版机械链接器 500）；情绪稳定芯片 4,000 → 800（原版 joywire / painstopper 220）。
- 武器：贯雷 8,616 → 1,500（原版电荷步枪 1,012 / 电荷长矛 1,356）；冷光 6,665 → 2,000；引雷者 6,524 → 2,000；血肉弥撒 23,816+ → 2,500（原版顶级武器 1,000～2,000）。
- 装备：超限头盔 10,276 → 800（原版城甲头盔 744）；超限装甲 20,856 → 3,200（原版城甲 3,120 / 动力装甲 2,036）。
- 建筑与机械体：发电机 14,409 → 1,200、蓄电池 7,395 → 600、控温器 6,129 → 500、工具柜 12,134 → 800、炮塔 22,654 → 1,800、工作台 19,243 → 1,500、超限机械体 800 → 1,200。
- 以上为普通品质基础值；冷光、头盔、装甲等带品质物件仍按原版规则乘品质系数。成本、耐久、射程与战斗数值不变。超限钢墙体着色由纯白改为冷白偏蓝钢色 (178,196,204)；其余配色与发光未动。

### 次元收纳器（2026-12-17 第五十五轮新增，第六十轮重做旋转/双外观/发光，第六十七轮次元冷藏，第六十八轮点击查看信息栏）
以原版小型物品架为蓝本的收纳装置（第六十轮起有两套四方向贴图：常态冷白金属箱，点「切换宇宙面（发光）」按钮展开宇宙星空面板并发出青蓝色辉光，建造时可旋转、贴图随朝向切换），不依赖 Adaptive Storage 框架（只用原版 `Building_Storage` 与自研 Harmony 补丁）：容量 **2000 组**（原版小型物品架 3 堆），建造成本 200 超限钢 + 4 高级零部件，耐久 1000、市场价值 1000，随“超限技术”解锁。
- **隐藏**：收进去的物品仍是真实物品（搬运、储存筛选、财富统计全部沿用原版），但物品本体、同格叠高效果、堆叠数字与品质文字、禁选红叉都不再绘制，鼠标也无法点选它们。箱子看上去永远是空的。
- **次元冷藏（第六十七轮）**：会腐烂的物品（食物、肉类、草药、蛋等）存进收纳器后自动进入冷冻状态：`Thing.get_AmbientTemperature` 对箱内 `CompRottable` 且 `Active` 的物品按 0 ℃ 返回（原版 `GenTemperature.RotRateAtTemperature(0) = 0`，腐烂停止；`CompRottable.CompInspectStringExtra` 判定速率 < 0.001，显示“（当前已冷冻）”），并用 Prefix 直接跳过 `CompRottable.TickInterval` 作第二道保险。腐烂进度保持进箱时的新鲜度，拿出来后按所在环境继续；选 0 ℃ 而不是零下，受精蛋等 `minSafeTemperature = 0` 的温度敏感物不会被冻坏。检查面板追加「次元冷藏：食物等会腐烂的物品存入后自动冷冻，不会腐烂」，内容页签中会腐烂物品的悬停提示标出「次元冷藏：已冷冻（不会腐烂）」。
- **点击查看物品信息栏（第六十八轮，仿 Adaptive Storage）**：内容页签每行原来只有行尾的信息卡按钮；现在点击行内任意非按钮区域（丢出一部分 / 全部丢出 / 信息卡按钮以外）即选中该组的代表物品并切换到原版检查栏。做法抄自 Adaptive Storage Framework `ContentsITab` 的 `Widgets.ButtonInvisible → SelectLater → ITab_Pawn_FormingCaravan.SelectNow` 三步（清空选择、选中该物品、必要时移镜头）。原版检查文本直接显示它的状态：会腐烂物品因次元冷藏（环境温度按 0 ℃）显示「新鲜 (冷冻（不会腐烂）)」，一眼就能确认是否已冷藏；行尾原版信息卡按钮仍可打开完整信息卡，悬停提示也注明「点击可选中该物品，在原版信息栏查看详情（含冷冻 / 腐烂状态）」。
- **内容页签**：选中后在原版「储存」页签旁多出「内容」页签：顶部是原版 `QuickSearchWidget` 搜索框（按名称或 defName 过滤），下方按物品定义分组列出已收纳物品（图标、名称、总件数），每行可「丢出一部分」（滑条）或「全部丢出」（第五十七轮起不再弹确认框，点击直接丢出）。页签标题显示「已存物品：N 种 · 已存 / 2000 组 · 共 M 件」，满了会标「已满」。
- **实现**：`Defs/Buildings/OT_DimensionalStorage.xml`（继承 `StorageShelfBase`，`maxItemsInCell=2000`，`thingClass=OT.Building_OTDimensionalStorage`，`Graphic_Multi` + `rotatable=true` + `CompGlower`）+ `Source/DimensionalStorage.cs`（Harmony 补丁：隐藏地图层绘制 / GUI 文字 / 禁选红叉 / 点选，过滤每堆已存物品的「选择{物品}」命令按钮并在检查面板显示次元容量与次元冷藏；第六十七轮加次元冷藏两个补丁）+ `Source/ITab_OTDimensionalStorage.cs`（继承 `ITab_ContentsBase` 的搜索清单页签；第六十八轮仿 ASF 加点击行选中物品）+ `Source/Building_OTDimensionalStorage.cs`（自定义 ThingClass：切换金属/宇宙贴图、按钮、存档、`IThingGlower` 发光判定）。
- **贴图与朝向（第六十轮）**：两套四方向贴图各 4 张（共 8 张 256×256 透明底 PNG），金属态 `Textures/Things/OT/Buildings/OT_DimensionalStorage_{north,east,south,west}.png`，宇宙态 `OT_DimensionalStorageCosmos_{north,east,south,west}.png`（去掉了原图右下角水印）。`Graphic_Multi` + `rotatable=true`，建造时按 R 旋转，贴图随朝向切换。
- **第五十七轮界面修正**：原版 1.7 的 `Building_Storage.GetGizmos` 会在单选时为每一堆已存物品生成一个「选择{物品}」命令按钮（`Command_SelectStorage`），普通物品架最多 3 堆无妨，但 2000 组会把整屏铺满，现已在次元收纳器上过滤掉这些按钮；检查面板说明文字末尾追加「次元形态：金属面 / 宇宙面（发光）」、「次元容量：已存 / 2000 组」（存满时显示「（已满）」）与「次元冷藏：…」（第六十七轮），避免收纳器看起来是空的、搬运却提示「未配置空余的、可到达的储存点」而不知原因。

完整清单与数值见 [`docs/创意工坊文案_中英.txt`](docs/创意工坊文案_中英.txt) 及游戏内说明。

### 熵提机（2026-12-17 第六十五轮新增，第六十九轮更换新贴图）
> 通过增加宇宙的熵来实现能量利用，通过能质转化的原理，将能量变为物质提取出来。

仿照 Mines 2.0「矿洞」机制的 2×2 生产机台（完全自研，不依赖 Mines 2.0 模组），随“超限技术”解锁，不耗电不耗燃料：占地 2×2，耐久 2000，建造工作量 6000，市场价值 2000，造价 250 超限钢 + 8 高级零部件。

- **订单自动生成**：启动时扫描全游戏的可开采资源矿岩（`mineable` 且 `building.isResourceRock` 且 `mineableThing` 非空），每种产物生成一条订单 `OT_EntropyRecipe_<矿岩defName>`：钢铁、玻璃钢、白银、黄金、铀、翡翠、零部件、超限钢矿脉，以及其他模组加入的矿脉产物都会出现在「订单」页签里；同一产物只保留一条（资源矿 → 地表会散落 → 常见度高 → 更软 → defName 字典序）。
- **数值与公式（与 Mines 2.0 一致）**：每批产量 = 矿岩 `mineableYield`（不可堆叠物固定 1 个并取消 `MiningYield` 倍率），工作量 = `max(1, ceil(矿岩基础耐久 / 80)) × 60 tick`；技能 `Mining`、速度 `MiningSpeed`、效率 `MiningYield`、工作特效 `Mine`、音效 `PickHit`、技能学习系数 0.25。工作类型归入「采矿」（`OT_DoBillsEntropyExtractor`，`WorkGiver_DoBill`）。
- **与矿洞的差别**：熵提机是能量→物质，订单**不需要任何原料**，也**不要求地图上真有对应矿床**。
- **双外观与发光（仿照次元收纳器）**：常态顶面为冷白金属面板（青蓝发光边条与中央同心圆核心）；点「切换宇宙面（发光）」按钮（状态存档保持，`OT_cosmicMode`）或有殖民者正在作业时（原版 `Toils_Recipe` 每 tick 调用 `Building_WorkTable.UsedThisTick`），自动切换为黑洞漩涡星系顶面并发出青蓝色辉光（半径 7，`IThingGlower` + `CompGlower`，无电力需求），停手约 6 tick 后自动落回金属面。建造时可旋转，四个朝向各有一张贴图（金属面 / 宇宙面各 4 张 256×256 透明底 PNG，已去水印；第六十九轮按作者新图重制，旧贴图归档至 `Archive/Textures/OT_EntropyExtractor_R65/`）。
- **工具柜加成**：与其它工作台一样可在旁边连接工具柜：超限工具柜提供 +500% 工作台速度系数（`WorkTableWorkSpeedFactor` 偏移 5，机台系数 1+5=6.0，每台熵提机最多连接 1 个），原版工具柜 +6%；实际作业速度 = 殖民者 `MiningSpeed` × 机台系数（订单的 `workTableSpeedStat` 默认即 `StatDefOf.WorkTableWorkSpeedFactor`）。
- **实现**：`Defs/Buildings/OT_EntropyExtractor.xml`（继承 `BenchBase`，`thingClass=OT.Building_OTEntropyExtractor`，2×2，`Graphic_Multi` + `rotatable=true` + `CompGlower`，`inspectorTabs=ITab_Bills`）+ `Defs/WorkGivers/OT_WorkGivers.xml`（`OT_DoBillsEntropyExtractor`）+ `Source/Building_OTEntropyExtractor.cs`（`Building_WorkTable` 子类 + `IThingGlower`：双外观贴图切换、按钮、存档、作业自动展开 / 停手回落、检查面板「熵提形态」）+ `Source/OT_EntropyRecipes.cs`（`[StaticConstructorOnStartup]` 动态生成全部提取订单，注册后清空 `ThingDef.allRecipesCached` 刷新订单菜单）。
- **贴图**：两套四方向 256×256 透明底 PNG（各 4 张，共 8 张，已去掉原图右下角「元宝 AI生成」水印）：金属面 `Textures/Things/OT/Buildings/OT_EntropyExtractor_{north,east,south,west}.png`，宇宙面 `OT_EntropyExtractorCosmos_{north,east,south,west}.png`。

### 安装
1. 订阅 Steam 创意工坊版本（待发布），或
2. 下载本仓库 `OverlimitTechnology_Workshop_20261216.zip`，解压到 `RimWorld/Mods/`，得到 `Mods/OverlimitTechnology/`。
3. 启动游戏，在 Mod 列表中启用 **Harmony** 与 **超限科技：百倍核心**（如需机械体与带宽芯片，同时启用 **Biotech**）。

### 依赖
- **必需**：[Harmony](https://steamcommunity.com/workshop/filedetails/?id=2009463077)
- **可选**：Biotech（超限带宽芯片与两种超限机械体；未启用时自动隐藏）
- 支持版本：RimWorld 1.7

---

## English

### Overview
A tech branch called **Overlimit Technology** layered on vanilla RimWorld. Every construct runs on the entropy of an accelerating universe. Every weapon, suit of armor, turret, mechanoid, implant, material, crop and building has been rebalanced over 2026-12-17 (rounds 50–61): mostly against CeleTech's top-tier gear (a notch above it), while Overlimit Steel and Super Cloth are benchmarked against Milira Imperium's Neutronium and Neutronium Fabric and set just below them; the generator, battery, tool cabinet, bandwidth chip, crop temperature tolerance and storm mode keep their strong values at the author's request; round 53 puts every obtainable item and building on an explicit vanilla-scale market value so wealth does not inflate raids; round 55 adds the Dimensional Storage (2,000 stacks, stored items and stack labels fully hidden, searchable Contents tab), round 57 removes the drop-all confirmation dialog, hides the per-stack "Select {thing}" gizmos and shows the storage capacity in the inspect pane; round 60 rebuilds it with two four-direction texture sets (metal shell as the default, cosmic galaxy panel toggled by a button that also emits a cyan glow) and makes it rotatable when placing; round 65 adds the Entropy Extractor (a 2×2 mine-shaft style bench whose extraction bills are auto-generated for every minable ore product, no ingredients or deposits needed, with two four-direction texture sets: metal top by default, glowing cosmic top on toggle or while working, and links to tool cabinets like any workbench for a +500% work-table speed factor with the Overlimit Tool Cabinet; round 67 adds dimensional cold storage to the Dimensional Storage (perishables stored inside are frozen and never rot)). Build/craft costs, weapon ranges and all work amounts stay at their original values; all drawbacks (breakdowns, EMP stuns, self-detonation, short circuits, rot) are removed.

### Contents
- **Research**: “Overlimit Technology” (1000 pts, above Electricity).
- **Material & Crafting**: Overlimit Steel from surface veins, deep drills, or batch smelting at the **Overlimit Workbench** (5×2 Fabrication Bench refit): all Overlimit recipes are crafted there only, including “toxic waste to neutroamine” (10 wastepacks → 1 neutroamine; unlocked by Overlimit Tech research alone, no Medicine Production research needed) and two bulk weaving recipes for Super Cloth from any cloth, leather or wool only (human leather and Super Cloth itself excluded; no Overlimit Steel since round 72): x10 (20 textiles → 10 Super Cloth) and x100 (200 textiles → 100 Super Cloth), 180 / 1800 work matched to vanilla patchleather (18 per unit), Crafting skill, Tailor effect and sound, mixing allowed. Overlimit Steel's material strength is benchmarked against Milira Imperium's Neutronium and set just below it (Neutronium: armor 2.5/2.4/5.0, insulation 50/50, sharp ×2.4, blunt ×2.4, HP factor 12; Overlimit Steel: armor 2.4/2.3/4.8, insulation 48/48, sharp ×2.3, blunt ×2.3, HP factor 11, melee cooldown ×0.85); market value 12 (vanilla plasteel 9 / gold 10 / uranium 6); walls built from it now use the vanilla stone-brick texture (like marble walls) in a cold bluish-white tone (178,196,204), clearly distinct from smooth plasteel walls.
- **Buildings**: Overlimit Generator (10,000,000 W default, 3000 HP), Overlimit Battery (10,000,000 Wd default, 1000 HP), Overlimit Temperature Locker (20 Overlimit Steel + 4 industrial components; -273–200°C, no power/fuel, 500 HP), Overlimit Turret (self-powered, 9-round burst, map-wide range 500, 20 damage per shot, EMP-immune, no self-detonation, 6000 HP), Overlimit Workbench (3000 HP, costs 400 plasteel + 10 spacer components), Overlimit Tool Cabinet (+500% work-speed factor, max 1 per workbench, 1000 HP), Dimensional Storage (two four-direction texture sets, metal shell by default with a button that toggles a glowing cosmic galaxy panel, rotatable, 2,000 stacks, stored items and stack labels fully hidden, form and capacity readout in the inspect pane, searchable Contents tab with drop buttons, dimensional cold storage (perishables frozen on storage and never rot); 1000 HP), Entropy Extractor (2×2 mine-shaft style extraction bench: bills auto-generated for every minable ore product, no ingredients needed, Mining skill; metal top by default, glowing cosmic top on toggle or while working, rotatable; 2000 HP, costs 250 Overlimit Steel + 8 spacer components, no power or fuel, links to tool cabinets such as the Overlimit Tool Cabinet for +500% work-table speed factor). Every building can be uninstalled and reinstalled. Building HP follows CeleTech's tier (vanilla repair restores missing HP one point at a time, so higher max HP means much longer repairs).
- **Weapons**: Overlimit Gun “Thunderpiercer” (30-round burst, map-wide range 500, 15 damage + 10 EMP per shot, 300 HP), the two-mode (Standard / Storm) Thunderbringer (standard: 5-round burst, 100 damage + 60 EMP per shot, map-wide range 500, 75-damage follow-up bolts; storm: uninterrupted fire with a 2-tick cooldown, 1 true damage each, bolts at most every 12 ticks; 300 HP), Overlimit Sword “Coldlight” (80 / 150 / 130, 300 HP; fixed recipe with no forging material, so it always shows the texture as drawn), and the five-mode (Thunderpiercer shot / psychic shock / psychic insanity / biomutation / hellsphere cannon) “Flesh Mass” (shot mode 30-round burst, 15 damage + 10 EMP, map-wide range 500; psychic modes map-wide cast range 500; 300 HP); Thunderbringer's Storm mode fires uninterrupted with exactly 1 true damage per shot (ignores bonuses, armor and damage multipliers; deducted directly from HP) while lightning keeps striking around the target (or the attacked structure when shooting walls) for 1 true damage each (lightweight visual bolts, no explosion or ignition, rate-limited, no flashes/glows/brightness fades for photosensitivity safety, only the bolts themselves); the hellsphere cannon copies the Apocriton's siege gun (pick ground anywhere on the map beyond a 5.9-cell minimum range, 7.5 s charge under a red ring, 800 vaporize damage, radius 4.9 blast that ignites the area and spares friendlies); all four accuracy bands are maxed at 1.0 from round 61; none hurt friendlies or leave shells.
- **Implants**: Overlimit Heart (+0.2 all capacities, 2.0 part efficiency, 2.5× healing/immunity), Overlimit Spine (1.25 part efficiency, 0.3 incoming damage factor), Overlimit Bandwidth Chip (+500 mech bandwidth and map-wide command range for the mechanitor, needs Biotech), Emotional Stabilizer Chip (prevents mental breaks).
- **Apparel**: Overlimit Helmet / Overlimit Armor, shared by adults and children. Stats reference CeleTech's top power armor and helmet (helmet 1200 HP, 1.75/1.20/1.20 armor, 60/60 insulation; armor 3500 HP, 1.90/1.40/1.50 armor, 120/150 insulation, with modest +0.5 move speed, -0.25 mental break threshold, +4 accuracy bonuses). New 2026-12-17 art (cold-white full-face helmet + heavy cuirass with pauldrons); worn gear hides the pawn's underlying body/head base graphic so only the gear shows (no body-type clashes, and hair/beard/eyes stay hidden under the helmet); round 61 fixes the missing face when headgear is hidden in the UI. Wearing the armor also hides every other garment worn underneath (visual only; stat bonuses still apply, headgear still shows). Sprites stay at the original size and position (the armor uses a newer three-view sheet without tassets; the helmet is back to its first-cut art). Round 63 adds the **Overlimit Shield Belt** (vanilla shield belt refit, new cold-white/cyan art): the wearer can fire from inside the shield, and the shield stops about 300 projectile damage (3 energy / 2.6/s recharge / 100 per point), slightly below CeleTech's ZG MKII (400); useless vs melee/fire/explosions, 10 s restart after EMP; adults and children, no apparel layer, stackable with armor. Shirt, Pants, Armor (Child) and Romper (Child) are archived and disabled for now. Round 71 fixes the Overlimit Armor and Helmet recipes: the costList entries inherited from the vanilla power-armor templates (100 plasteel + 20 uranium for the armor, 40 plasteel for the helmet) are removed with Inherit="False", leaving 300 Overlimit Steel + 12 spacer components for the armor and 150 Overlimit Steel + 6 spacer components for the helmet. Round 76: when a Monolyn (MonolynRace, asel.monolynrace) wears the Overlimit Helmet or Overlimit Armor, the appearance automatically switches to the Monolyn marine helmet / marine armor textures (the same textures as wearing vanilla marine armor), using the race's normal armor layering (the Monolyn body, face and inner apparel are not hidden); inactive when MonolynRace is not enabled.
- **Agriculture** (Round 54: one plant = one full stack of 75): Super Cotton → Super Cloth (armor 2.4/2.3/4.8, insulation 48/48, 9000 HP, market value 10; benchmarked against Milira Imperium's Neutronium Fabric (2.5/2.4/5.0, insulation 50/50, 10000 HP) and set just below it), High-Yield Potato, Meat Potato (harvests beef); every crop yields 75 per plant, exactly one full vanilla stack of potatoes / beef / cloth (stack limit 75 each); tolerate -100–200°C, 200 HP. Round 71 adds bulk weaving at the Overlimit Workbench from any cloth, leather or wool (except human leather and Super Cloth itself); round 72 removes the Overlimit Steel cost, leaving only textiles, with work matched to vanilla patchleather (18 per unit): x10 = 20 textiles → 10 Super Cloth (180 work), x100 = 200 textiles → 100 Super Cloth (1800 work).
- **Mechanoids (Biotech)**: Overlimit Ranged Mech and Melee Mech (round 61: psychic sensitivity 0, shooting accuracy 1.0, 1% incoming damage, ×15 health, 1.90/1.40/1.50 armor matching the Overlimit Armor, shield benchmarked against CeleTech ZG belt = 100 damage per point / 3.2 per second, 4 energy = 400 for the ranged mech and 6 energy = 600 for the melee mech from round 62; both immune to EMP (100% EMP resistance, zero stun); melee mech attack rate roughly ×4 (MeleeCooldownFactor 0.25, mechanoid only); weaker than the pre-backup extreme build but stronger than the nerfed build; 200% work speed, fixed skill 12); player-gestated in either mech gestator from 500 Overlimit Steel + 10 spacer components + 2 standard subcores + one matching weapon, never wild. Round 73: the built-in Apocriton call, wounded and death sounds are removed, so both mechanoids are now silent (weapon firing and other sounds are unchanged).
- **Options**: generator power (default 10,000,000 W), battery capacity (default 10,000,000 Wd), building glow, non-violent Flesh Mass users, mech auto-engage.
- **Faction isolation**: other factions never spawn or carry this mod's items.

### Round 76 (2026-12-18)

- Monolyn (MonolynRace, `asel.monolynrace`) now gets its own look in the Overlimit Helmet and Overlimit Armor: new `Patches/OT_MonolynApparel.xml`, guarded by `PatchOperationFindMod` matching the mod display name `Monolyn Race`, appends two entries to the race's HAR 2.0 `alienRace/graphicPaths/apparel/individualPaths` on `MNRace`: `OT_Apparel_Helmet` → `Things/Races/Monolyn/Apparel/Vanilla/MarineHelmet` and `OT_Apparel_Armor` → `Things/Races/Monolyn/Apparel/Vanilla/MarineArmor` (the exact same targets MonolynRace uses for vanilla marine helmet `Apparel_PowerArmorHelmet` / marine armor `Apparel_PowerArmor`).
- How it works: MonolynRace's "vanilla apparel turns into race textures when worn" is HAR 2.0's `ApparelGraphicsOverrides.individualPaths` (`Dictionary<ThingDef, ExtendedGraphicTop>`, looked up by apparel ThingDef); `ApparelGraphicUtility.GetPath → GetOverride` returns the race texture path, so the Overlimit Helmet / Armor automatically render as Monolyn's marine helmet / marine armor textures.
- Companion change in `Source/HideBodyForOTApparel.cs`: for `MNRace`, the mod's "hide body / head base and inner apparel" logic is skipped so Monolyn's open-face marine helmet and marine armor layer exactly like vanilla armor; other races keep the existing look. MonolynRace's own files, and this mod's apparel stats, recipes and availability are untouched; the patch does nothing when MonolynRace is not enabled.

### Round 75 (2026-12-18)

- The "Unlocked with Medicine Production: Neutroamine" line is gone from the Overlimit Tech research card: the recipe `OT_MakeNeutroamineFromWastepack` still requires `OT_OverlimitTech` only. The line came from vanilla grouping unlocked entries by product ThingDef: the enabled MonolynRace mod (`asel.monolynrace`) defines `ASEL.MonolynRecipeDef` `FabricateNeutroamine` (`researchPrerequisites = MedicineProduction`, product `Neutroamine ×5`, derives from `RecipeDef`) in `1.6/1.7 Defs/Recipes/InformationRecipes.xml`, so `ResearchProjectDef.get_UnlockedDefs` puts `Neutroamine` into the unlock lists of both `OT_OverlimitTech` and `MedicineProduction`, and the group header renders as "Unlocked with Medicine Production" (Chinese: 联动解锁 医药生产：).
- Fix: new `Source/OT_ResearchUnlockDisplay.cs`, a Harmony postfix on `ResearchPrerequisitesUtility.UnlockedDefsGroupedByPrerequisites` that, for `OT_OverlimitTech` only, removes groups whose `unlockedBy` list is non-empty and merges their defs into the plain "Unlocks:" group, so the card lists only this project's own unlocks. No recipe prerequisite is changed and MonolynRace's defs are untouched; recipe availability and existing saves are unaffected.

### Round 74 (2026-12-18)

- Neutroamine conversion depends on Overlimit Tech alone: the recipe's `researchPrerequisite` is `OT_OverlimitTech` only, and no XML or C# in this mod references `MedicineProduction` or `DrugProduction` or patches them; in vanilla, recipe availability (`RecipeDef.AvailableNow`) checks only the recipe's own research prerequisite (verified in game IL), so there is no default "unlocked after Medicine Production" linkage. Once Overlimit Tech is finished and the Overlimit Workbench is built, "Toxic waste to neutroamine" can be ordered directly.
- The recipe description and the CN/EN About and README text now state that no Medicine Production research is needed. Also corrected the stale EN material text left from round 72 (bulk weaving still listed Overlimit Steel and 6000 / 60000 work; now fiber-only with 180 / 1800 work, mixing allowed).

### Round 73 (2026-12-18)

- Removed the built-in Apocriton call, wounded and death sounds from both Overlimit mechanoids: `soundWounded`, `soundDeath` and `soundCall` are deleted from both `lifeStageAges` entries (they previously pointed to `Pawn_Mech_Apocriton_Wounded`, `_Death` and `_Call`). Vanilla skips lifestage sounds that are null (`Pawn_CallTracker.DoCall` → `LifeStageUtility.PlayNearestLifestageSound`), so the mechs are now silent; weapon firing and other sounds are unchanged.

### Round 72 (2026-12-18)

- The Super Cloth x10 / x100 bulk weaving recipes no longer need Overlimit Steel, only any cloth, leather or wool (except human leather and Super Cloth itself); work now matches vanilla patchleather (`Make_Patchleather`: 900 work for 50, i.e. 18 per unit): x10 work 6000 → 180, x100 work 60000 → 1800.
- The Overlimit Bandwidth Chip gains map-wide mech command: a mechanitor with the implant can command mechs anywhere on the same map, ignoring the vanilla 24.9-tile command range, and the 24.9-tile radius ring is no longer drawn. Inspired by the mechanitor control chip from Glitterworld Destroyer 5 - Mechanoid Addon (`GD_ControlRangelink` / `GD_ControlRangelinkImplant`, whose max level lifts the control-distance map limit); implemented with Harmony patches on `MechanitorUtility.InMechanitorCommandRange` and `Pawn_MechanitorTracker.DrawCommandRadius`; cross-map control is unchanged.

### Round 71 (2026-12-18)

- Overlimit Armor and Helmet recipes fixed: the vanilla `ApparelArmorPowerBase` / `ApparelArmorHelmetPowerBase` templates carry their own `costList`, and RimWorld XML inheritance merges list nodes by name, so the armor kept 100 plasteel + 20 uranium and the helmet kept 40 plasteel; both now use `Inherit="False"`, leaving 300 Overlimit Steel + 12 spacer components for the armor and 150 Overlimit Steel + 6 spacer components for the helmet.
- Two bulk weaving recipes added at the Overlimit Workbench: Super Cloth x10 (20 any cloth / leather / wool except human leather and Super Cloth itself + 10 Overlimit Steel) and x100 (200 + 100), 6000 / 60000 work, Crafting skill, Tailor effect and sound, mixing different textiles allowed.

### Round 70 (2026-12-18)
- Overlimit Temperature Locker cost: Overlimit Steel 100 → 20, 4 industrial components unchanged.
- All mod copy edited: dashes removed and stiff phrasing smoothed; all other stats and mechanics unchanged.

### Round 61 (2026-12-17)
- Round 63: new Overlimit Shield Belt: vanilla refit that fires from inside the shield, 300 effective shield (below CeleTech ZG MKII's 400), new cold-white/cyan artwork.
Round 62: both mechanoids immune to EMP (EMPResistance 1, zero EMP stun ticks); melee mech attack rate roughly ×4 (MeleeCooldownFactor 0.25, mechanoid only); melee mech shield raised 400 → 600 effective damage (ranged mech stays at 400).
All weapon accuracy bands maxed to 1.0; Overlimit Workbench costs 400 plasteel + 10 spacer components; Overlimit Armor recipe no longer uses uranium.
- Fixed missing faces when headgear is hidden in the UI while wearing Overlimit gear; Overlimit Steel walls now use brick artwork to distinguish them from plasteel walls.
- Mechanoids get psychic sensitivity 0, maxed shooting accuracy, 1% incoming damage, armor matching the Overlimit Armor, CeleTech-style shields and ×15 health.

### Value & Wealth (Round 53, 2026-12-17)
In vanilla 1.7, storyteller wealth for a home map = item wealth + 0.5 × building wealth + colonist/mechanoid wealth; items count full “market value × stack count”, buildings count market value ignoring hit points. Raid points from wealth: nothing below 14,000; 14k → 400k rises linearly to 2,400 points (~6.2 points per 1,000 wealth); 400k → 700k rises to 3,600; 700k → 1M rises to 4,200 (cap). Each free colonist adds 15 → 140 → 200 by wealth band and mechanoids add combat power separately, then everything is multiplied by difficulty, adaptation, days passed and a random factor. Inflated values therefore inflate raids directly, so every obtainable item and building now has an explicit market value on the vanilla scale:
- Materials: Overlimit Steel 60 → 12 (vanilla steel 1.9 / uranium 6 / plasteel 9 / gold 10); Super Cloth 15 → 10 (cloth 1.5 / synthread 4 / devilstrand 5.5 / hyperweave 9).
- Implants: Overlimit Heart & Spine ~10,694 → 2,800 (vanilla bionic ~1,029 / archotech 2,800); Bandwidth Chip 6,000 → 1,500 (vanilla mechlink 500); Emotion Chip 4,000 → 800 (vanilla joywire / painstopper 220).
- Weapons: Thunderpiercer 8,616 → 1,500 (vanilla charge rifle 1,012 / charge lance 1,356); Coldlight 6,665 → 2,000; Thunderbringer 6,524 → 2,000; Flesh Mass 23,816+ → 2,500 (vanilla top weapons 1,000–2,000).
- Apparel: Helmet 10,276 → 800 (vanilla cataphract helmet 744); Armor 20,856 → 3,200 (vanilla cataphract 3,120 / power armor 2,036).
- Buildings & mechs: Generator 14,409 → 1,200, Battery 7,395 → 600, Temperature Locker 6,129 → 500, Tool Cabinet 12,134 → 800, Turret 22,654 → 1,800, Workbench 19,243 → 1,500, Overlimit Mechanoids 800 → 1,200.
- Base values at normal quality; quality items (Coldlight, helmet, armor) still get vanilla quality multipliers. Costs, HP, ranges and combat stats are unchanged. Overlimit Steel's wall color changed from pure white to a cold bluish-white steel tone (178,196,204); other colors and glows are unchanged.

### Dimensional Storage (Round 55, 2026-12-17; rebuilt in Round 60; cold storage added in Round 67; click-to-inspect added in Round 68)
A storage device built on the vanilla small shelf, with no Adaptive Storage Framework dependency (vanilla `Building_Storage` plus this mod's own Harmony patches). Round 60 gives it two four-direction texture sets: a metal shell by default and a cosmic galaxy panel toggled by a button that also emits a cyan glow; it is rotatable when placed. Capacity: **2,000 stacks** (vanilla small shelf: 3), costs 200 Overlimit Steel + 4 spacer components, 1000 HP, market value 1000, unlocked by Overlimit Technology.
- **Hidden contents**: stored items remain real Things (hauling, storage filters and wealth counting stay vanilla), but item sprites, stack-offset visuals, stack numbers, quality labels and forbidden marks are no longer drawn, and hidden items cannot be clicked; the shelf always looks empty.
- **Dimensional cold storage (Round 67)**: perishable items (food, meat, herbal medicine, eggs, etc.) stored inside are treated as frozen: a `Thing.get_AmbientTemperature` postfix reports 0 °C for stored items with an active `CompRottable` (vanilla `GenTemperature.RotRateAtTemperature(0) = 0`, so rot stops, and `CompRottable.CompInspectStringExtra` shows "(CurrentlyFrozen)" since the rate is below 0.001), with a prefix that skips `CompRottable.TickInterval` as a second safeguard. Rot progress stays at the value it had when stored and resumes from there once taken out; 0 °C instead of sub-zero keeps temperature-sensitive items such as fertilized eggs (`minSafeTemperature = 0`) safe from cold damage. The inspect pane adds "次元冷藏：食物等会腐烂的物品存入后自动冷冻，不会腐烂" and Contents-tab tooltips mark perishable groups with "次元冷藏：已冷冻（不会腐烂）".
- **Click to inspect (Round 68, Adaptive Storage style)**: clicking anywhere on a row outside the buttons (drop-partial / drop-all / info card) selects that stored stack and switches to the vanilla inspect pane (`Widgets.ButtonInvisible → SelectLater → ITab_Pawn_FormingCaravan.SelectNow`, copied from Adaptive Storage Framework's `ContentsITab`), whose inspect text directly shows whether the item is frozen; perishables display "冷冻（不会腐烂）" thanks to the Round 67 cold storage; the vanilla info-card button at the row end still opens the full info card, and row tooltips mention the click action.
- **Contents tab**: next to the vanilla Storage tab, a Contents tab with the vanilla `QuickSearchWidget` search box on top (filters by label or defName) and a list grouped by item def (icon, name, total count), with drop-partial (slider) and drop-all (no confirmation dialog since Round 57) buttons per row. The tab header shows "已存物品：N 种 · 已存 / 2000 组 · 共 M 件" and appends "（已满）" when full.
- **Implementation**: `Defs/Buildings/OT_DimensionalStorage.xml` (inherits `StorageShelfBase`, `maxItemsInCell=2000`, `thingClass=OT.Building_OTDimensionalStorage`, `Graphic_Multi` + `rotatable=true` + `CompGlower`) + `Source/DimensionalStorage.cs` (Harmony prefixes hiding map-layer print / GUI labels / forbidden overlays / mouse selection, filtering the per-stack `Command_SelectStorage` gizmos and appending the capacity and cold-storage lines to the inspect string; Round 67 adds the two cold-storage patches) + `Source/ITab_OTDimensionalStorage.cs` (`ITab_ContentsBase` subclass with the searchable list; Round 68 adds click-a-row selection like Adaptive Storage) + `Source/Building_OTDimensionalStorage.cs` (custom ThingClass: toggles metal/cosmos graphics, button, save data, `IThingGlower` glow).
- **Textures & orientation (Round 60)**: eight 256×256 transparent PNGs in two four-direction sets: `Textures/Things/OT/Buildings/OT_DimensionalStorage_{north,east,south,west}.png` for the metal shell and `OT_DimensionalStorageCosmos_{north,east,south,west}.png` for the cosmic shell (watermark removed). `Graphic_Multi` + `rotatable=true`; press R while placing to rotate the artwork with the building.
- **Round 57 UI fixes**: vanilla 1.7's `Building_Storage.GetGizmos` creates one "Select {thing}" command button (`Command_SelectStorage`) per stored stack when a single storage is selected; a normal shelf holds 3 stacks, but 2,000 stacks flooded the whole screen; those gizmos are now filtered out for the Dimensional Storage. The inspect pane string now ends with "次元形态：金属面 / 宇宙面（发光）", "次元容量：已存 / 2000 组" (plus "（已满）" when full) and (since Round 67) "次元冷藏：…", so a full storage no longer looks empty while hauling fails with the vanilla "no empty reachable storage spot" message.

Full details are in [`docs/创意工坊文案_中英.txt`](docs/创意工坊文案_中英.txt) and in-game descriptions.

### Entropy Extractor (Round 65, 2026-12-17; new artwork in Round 69)
> "By increasing the entropy of the universe it draws on energy, and by mass-energy conversion it condenses that energy into matter."

A 2×2 production bench modelled on Mines 2.0's mine shaft (fully self-contained, no Mines 2.0 dependency), unlocked by Overlimit Technology, using no power or fuel. 2000 HP, WorkToBuild 6000, market value 2000, costs 250 Overlimit Steel + 8 spacer components.

- **Auto-generated bills**: at startup the mod scans every minable resource rock (`mineable`, `building.isResourceRock`, non-null `mineableThing`) and creates one recipe `OT_EntropyRecipe_<rockDefName>` per product: steel, plasteel, silver, gold, uranium, jade, components, the Overlimit Steel vein and other mods' ore products all show up in the Bills tab; one bill per product (resource rock → scattered on maps → higher commonality → softer → defName order).
- **Numbers & formula (same as Mines 2.0)**: yield = the rock's `mineableYield` (non-stackable products stay at 1 with the `MiningYield` multiplier removed); work amount = `max(1, ceil(base HP / 80)) × 60 ticks`; skill `Mining`, speed `MiningSpeed`, efficiency `MiningYield`, effect `Mine`, sound `PickHit`, skill learn factor 0.25. Handled by the Mining work type (`OT_DoBillsEntropyExtractor`, `WorkGiver_DoBill`).
- **Difference from a mine shaft**: energy becomes matter directly: bills need **no ingredients** and **no deposit on the map**.
- **Two appearances & glow (like the Dimensional Storage)**: a cold-white metal top (cyan glowing edge strips and a central circular core) by default; the toggle button ("切换宇宙面（发光）", persisted as `OT_cosmicMode`) or an actively working colonist (vanilla `Toils_Recipe` calls `Building_WorkTable.UsedThisTick` every tick) switches the top to a black-hole vortex galaxy panel with a cyan glow (radius 7, `IThingGlower` + `CompGlower`, no power needed); about 6 ticks after work stops it falls back to the metal top. Rotatable when placed, with one texture per direction (four 256×256 transparent PNGs per state, watermark removed; both sets replaced with new artwork in Round 69, the Round 65/66 textures archived under `Archive/Textures/OT_EntropyExtractor_R65/`).
- **Tool cabinet bonus**: like any workbench it links to adjacent tool cabinets: the Overlimit Tool Cabinet adds +500% work-table speed factor (`WorkTableWorkSpeedFactor` offset 5, table factor 1+5 = 6.0, max 1 per extractor) and the vanilla Tool Cabinet +6%; actual bill speed = colonist `MiningSpeed` × table factor (each recipe's `workTableSpeedStat` defaults to `StatDefOf.WorkTableWorkSpeedFactor`).
- **Implementation**: `Defs/Buildings/OT_EntropyExtractor.xml` (`BenchBase` child, `thingClass=OT.Building_OTEntropyExtractor`, 2×2, `Graphic_Multi` + `rotatable=true` + `CompGlower`, `inspectorTabs=ITab_Bills`) + `Defs/WorkGivers/OT_WorkGivers.xml` (`OT_DoBillsEntropyExtractor`) + `Source/Building_OTEntropyExtractor.cs` (`Building_WorkTable` subclass + `IThingGlower`: graphic toggle, gizmo, save data, auto cosmic face while working, inspect readout) + `Source/OT_EntropyRecipes.cs` (`[StaticConstructorOnStartup]` recipe generator; clears `ThingDef.allRecipesCached` after registering).
- **Textures**: two four-direction sets of 256×256 transparent PNGs (4 each, 8 total, bottom-right watermark removed): metal `Textures/Things/OT/Buildings/OT_EntropyExtractor_{north,east,south,west}.png`, cosmic `OT_EntropyExtractorCosmos_{north,east,south,west}.png`.

### Installation
1. Subscribe on Steam Workshop (to be released), or
2. Download `OverlimitTechnology_Workshop_20261216.zip`, extract it into `RimWorld/Mods/` so that `Mods/OverlimitTechnology/` exists.
3. Enable **Harmony** and **Overlimit Technology: 100× Core** (plus **Biotech** for mechanoids and the bandwidth chip).

### Requirements
- **Required**: [Harmony](https://steamcommunity.com/workshop/filedetails/?id=2009463077)
- **Optional**: Biotech (bandwidth chip and Overlimit mechanoids; hidden if disabled)
- Game version: RimWorld 1.7

---

## 仓库结构 / Repository layout
```
OverlimitTechnology/                  # 可直接放入 RimWorld/Mods/ 的 mod 本体（不含源码）
docs/Preview.png                      # 预览图
docs/创意工坊文案_中英.txt            # 中英双语创意工坊文案（中文在前，英文在后）
OverlimitTechnology_Workshop_20261216.zip  # 与上方目录一致的打包压缩包
```
