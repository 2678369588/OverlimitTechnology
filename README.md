# 超限科技：百倍核心（Overlimit Technology: 100× Core）

> RimWorld 1.7 ｜ 作者：Albinoctilux ｜ 必需：Harmony ｜ 可选：Biotech

![Preview](docs/Preview.png)

## 中文

### 简介
在原版核心内容之上追加一条“百倍”科技线：**超限技术**。一切超限造物都以驱动宇宙加速膨胀的熵增为代价。所有有利数值推到原版同族物件的 100 倍（比率型直接拉满），制作/建造工作量保留原版，故障、EMP 瘫痪、自爆、短路与风化等负面机制一律拆除。

### 内容
- **研究**：新研究卡“超限技术”（电力正上方，1000 点）解锁全部内容。
- **材料与制作**：超限钢可采地表矿脉、深钻井钻取，或在**超限工作台**（精密装配台改造，5×2）批量冶炼；所有超限配方只在这张台子上制作。
- **建筑**：超限发电机（默认 10,000,000 W）、超限蓄电池（默认 10,000,000 Wd）、超限控温器（-273～200 ℃，不耗电不耗燃料）、超限炮塔（自供电、50 连发、全图射程、免 EMP、不自爆）、超限工作台、超限工具柜（邻接工作台 +500% 工作速度系数，每台最多 1 个）。
- **武器**：超限之枪“贯雷”、引雷者、超限之剑“冷光”、以及四模式（贯雷射击 / 心灵冲击 / 心灵错乱 / 生物突变）的“血肉弥撒”；全部不伤己方、不抛壳。
- **植入物**：超限之心、超限脊柱、超限带宽芯片（需 Biotech）、情绪稳定芯片。
- **装备**：超限头盔 / 装甲 / 衬衫 / 裤子，以及儿童版“超限装甲（儿童）”“超限连衫裤（儿童）”。
- **农业**：超极棉 → 超极布料、高产土豆、产肉土豆。
- **机械体（需 Biotech）**：超限远程机、超限近战机；只可玩家孕育，不会野生生成。
- **选项**：发电机功率、蓄电池容量、建筑发光、无暴力者使用血肉弥撒、机械体自动索敌。
- **派系隔离**：本 mod 物品不会被非玩家派系生成或携带。

完整清单与数值见 [`docs/创意工坊文案_中英.txt`](docs/创意工坊文案_中英.txt) 及游戏内说明。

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
A "100×" tech branch layered on vanilla RimWorld: **Overlimit Technology**. Every construct runs on the entropy of an accelerating universe. Beneficial stats are pushed to 100× their vanilla counterparts (ratio stats maxed), while work to make/build stays vanilla and all drawbacks (breakdowns, EMP stuns, self-detonation, short circuits, rot) are removed.

### Contents
- **Research**: “Overlimit Technology” (1000 pts, above Electricity).
- **Material & Crafting**: Overlimit Steel from surface veins, deep drills, or batch smelting at the **Overlimit Workbench** (5×2 Fabrication Bench refit) — all Overlimit recipes are crafted there only.
- **Buildings**: Overlimit Generator (10,000,000 W default), Overlimit Battery (10,000,000 Wd default), Overlimit Temperature Locker (-273–200°C, no power/fuel), Overlimit Turret (self-powered, 50-round burst, map-wide range, EMP-immune, no self-detonation), Overlimit Workbench, Overlimit Tool Cabinet (+500% work-speed factor, max 1 per workbench).
- **Weapons**: Overlimit Gun “Thunderpiercer”, Thunderbringer, Overlimit Sword “Coldlight”, and the four-mode (Thunderpiercer shot / psychic shock / psychic insanity / biomutation) “Flesh Mass”; none hurt friendlies or leave shells.
- **Implants**: Overlimit Heart, Overlimit Spine, Overlimit Bandwidth Chip (needs Biotech), Emotional Stabilizer Chip.
- **Apparel**: Overlimit Helmet / Armor / Shirt / Pants, plus children's Overlimit Armor and Romper.
- **Agriculture**: Super Cotton → Super Cloth, High-Yield Potato, Meat Potato.
- **Mechanoids (Biotech)**: Overlimit Ranged Mech and Melee Mech; player-gestated only, never wild.
- **Options**: generator power, battery capacity, building glow, non-violent Flesh Mass users, mech auto-engage.
- **Faction isolation**: other factions never spawn or carry this mod's items.

Full details are in [`docs/创意工坊文案_中英.txt`](docs/创意工坊文案_中英.txt) and in-game descriptions.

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
