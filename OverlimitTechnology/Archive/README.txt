超限科技 mod · 已归档服装（2026-12-17）
========================================

本目录位于 Mods/OverlimitTechnology/Archive/，RimWorld 只加载 Defs/ 与 Patches/，
所以这里的内容不会进入游戏、不占 defName、也不出现在工作台订单里。

已归档的四件（原在 Defs/Apparel/OT_Apparel.xml，完整定义见同目录 OT_Apparel_Archived.xml）：

  1. OT_Apparel_Shirt         超限衬衫
  2. OT_Apparel_Pants         超限裤子
  3. OT_Apparel_Armor_Child   超限装甲（儿童）  已由成人与儿童通用的 OT_Apparel_Armor 取代
  4. OT_Apparel_Romper_Child  超限连衫裤（儿童）

恢复方法（任选其一）：
  · 把 OT_Apparel_Archived.xml 移到 Defs/Apparel/ 下（改回 .xml 即可加载全部四件）；或
  · 只把需要的 <ThingDef> 块剪回 Defs/Apparel/OT_Apparel.xml 的 </Defs> 之前并重命名文件避免重复。

注意：
  · 四件都原本挂在 OT_OverlimitTech 研究与 OT_Workbench 配方下，恢复后会重新出现在工作台。
  · Armor_Child 的 ParentName 带 MayRequire Odyssey、Romper_Child 带 MayRequire Biotech，条件原样保留。
  · 贴图：四件都用原版贴图路径（ShirtBasic / Pants / KidVacsuit / KidRomper），未在本 mod 内另存贴图，
    恢复时无需补贴图文件。
  · 恢复 Shirt / Pants 若要改回原版贴图以外的外观，需另行在 Textures/ 与 XML 的 texPath/wornGraphicPath 中配置。

-----------------------------------------------------------------
熵提机旧贴图（2026-12-18 第六十九轮归档）
-----------------------------------------------------------------

Textures/OT_EntropyExtractor_R65/ 内为第六十五/六十六轮的熵提机 8 张旧贴图
（金属顶面 OT_EntropyExtractor_{north,east,south,west}.png 与
宇宙顶面 OT_EntropyExtractorCosmos_{north,east,south,west}.png，各 256×256），
第六十九轮按作者要求换用新绘贴图后归档于此，不随 Mods/OverlimitTechnology/Textures/
加载；MD5SUMS.txt 为归档时的校验清单。

恢复：把本目录 8 张 PNG 移回 Mods/OverlimitTechnology/Textures/Things/OT/Buildings/
覆盖同名文件即可（建筑 XML 与 C# 引用的贴图路径未变）。
