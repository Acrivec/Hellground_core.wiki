# item_template

## Contents

- [entry](#entry)
- [class](#class)
- [subclass](#subclass)
- [unk0](#unk0)
- [name](#name)
- [displayid](#displayid)
- [Quality](#Quality)
- [Flags](#Flags)
- [BuyCount](#BuyCount)
- [BuyPrice](#BuyPrice)
- [SellPrice](#SellPrice)
- [InventoryType](#InventoryType)
- [AllowableClass](#AllowableClass)
- [AllowableRace](#AllowableRace)
- [ItemLevel](#ItemLevel)
- [RequiredLevel](#RequiredLevel)
- [RequiredSkill](#RequiredSkill)
- [RequiredSkillRank](#RequiredSkillRank)
- [requiredspell](#requiredspell)
- [requiredhonorrank](#requiredhonorrank)
- [RequiredCityRank](#RequiredCityRank)
- [RequiredReputationFaction](#RequiredReputationFaction)
- [RequiredReputationRank](#RequiredReputationRank)
- [maxcount](#maxcount)
- [stackable](#stackable)
- [ContainerSlots](#ContainerSlots)
- [stat_type](#stat_type)
- [stat_value](#stat_value)
- [dmg_min](#dmg_min)
- [dmg_max](#dmg_max)
- [dmg_type](#dmg_type)
- [armor](#armor)
- [holy_res](#holy_res)
- [fire_res](#fire_res)
- [nature_res](#nature_res)
- [frost_res](#frost_res)
- [shadow_res](#shadow_res)
- [arcane_res](#arcane_res)
- [delay](#delay)
- [ammo_type](#ammo_type)
- [RangedModRange](#RangedModRange)
- [spellid](#spellid)
- [spelltrigger](#spelltrigger)
- [spellcharges](#spellcharges)
- [spellppmRate](#spellppmRate)
- [spellcooldown](#spellcooldown)
- [spellcategory](#spellcategory)
- [spellcategorycooldown](#spellcategorycooldown)
- [bonding](#bonding)
- [description](#description)
- [PageText](#PageText)
- [LanguageID](#LanguageID)
- [PageMaterial](#PageMaterial)
- [startquest](#startquest)
- [lockid](#lockid)
- [Material](#Material)
- [sheath](#sheath)
- [RandomProperty](#RandomProperty)
- [RandomSuffix](#RandomSuffix)
- [block](#block)
- [itemset](#itemset)
- [MaxDurability](#MaxDurability)
- [area](#area)
- [Map](#Map)
- [BagFamily](#BagFamily)
- [TotemCategory](#TotemCategory)
- [socketColor](#socketColor)
- [socketContent](#socketContent)
- [socketBonus](#socketBonus)
- [GemProperties](#GemProperties)
- [RequiredDisenchantSkill](#RequiredDisenchantSkill)
- [ArmorDamageModifier](#ArmorDamageModifier)
- [ScriptName](#ScriptName)
- [DisenchantID](#DisenchantID)
- [FoodType](#FoodType)
- [minMoneyLoot](#minMoneyLoot)
- [maxMoneyLoot](#maxMoneyLoot)
- [Duration](#Duration)

[← Back to World database](Category_World_database "Category:World database")

Holds information on every item that exists in the game. All items are created from their template stored in this table.

| Field                                                   | Type                  | Null | Key | Default | Extra |
|---------------------------------------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)                                         | int(11)               | PRI  | NO  | 0       |       |
| [class](#class)                                         | tinyint(3) unsigned   | MUL  | NO  | 0       |       |
| [subclass](#subclass)                                   | tinyint(3) unsigned   |      | NO  | 0       |       |
| [unk0](#unk0)                                           | int(11)               |      | NO  | -1      |       |
| [name](#name)                                           | varchar(255)          | MUL  | NO  |         |       |
| [displayid](#displayid)                                 | mediumint(8) unsigned |      | NO  | 0       |       |
| [Quality](#Quality)                                     | tinyint(3) unsigned   |      | NO  | 0       |       |
| [Flags](#Flags)                                         | int(10) unsigned      |      | NO  | 0       |       |
| [BuyCount](#BuyCount)                                   | tinyint(3) unsigned   |      | NO  | 1       |       |
| [BuyPrice](#BuyPrice)                                   | int(10) unsigned      |      | NO  | 0       |       |
| [SellPrice](#SellPrice)                                 | int(10) unsigned      |      | NO  | 0       |       |
| [InventoryType](#InventoryType)                         | tinyint(3) unsigned   |      | NO  | 0       |       |
| [AllowableClass](#AllowableClass)                       | mediumint(9)          |      | NO  | -1      |       |
| [AllowableRace](#AllowableRace)                         | mediumint(9)          |      | NO  | -1      |       |
| [ItemLevel](#ItemLevel)                                 | tinyint(3) unsigned   |      | NO  | 0       |       |
| [RequiredLevel](#RequiredLevel)                         | tinyint(3) unsigned   |      | NO  | 0       |       |
| [RequiredSkill](#RequiredSkill)                         | smallint(5) unsigned  |      | NO  | 0       |       |
| [RequiredSkillRank](#RequiredSkillRank)                 | smallint(5) unsigned  |      | NO  | 0       |       |
| [requiredspell](#requiredspell)                         | mediumint(8) unsigned |      | NO  | 0       |       |
| [requiredhonorrank](#requiredhonorrank)                 | mediumint(8) unsigned |      | NO  | 0       |       |
| [RequiredCityRank](#RequiredCityRank)                   | mediumint(8) unsigned |      | NO  | 0       |       |
| [RequiredReputationFaction](#RequiredReputationFaction) | smallint(5) unsigned  |      | NO  | 0       |       |
| [RequiredReputationRank](#RequiredReputationRank)       | smallint(5) unsigned  |      | NO  | 0       |       |
| [maxcount](#maxcount)                                   | smallint(5) unsigned  |      | NO  | 0       |       |
| [stackable](#stackable)                                 | smallint(5) unsigned  |      | NO  | 1       |       |
| [ContainerSlots](#ContainerSlots)                       | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_type1](#stat_type1)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_value1](#stat_value1)                             | smallint(6)           |      | NO  | 0       |       |
| [stat_type2](#stat_type2)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_value2](#stat_value2)                             | smallint(6)           |      | NO  | 0       |       |
| [stat_type3](#stat_type3)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_value3](#stat_value3)                             | smallint(6)           |      | NO  | 0       |       |
| [stat_type4](#stat_type4)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_value4](#stat_value4)                             | smallint(6)           |      | NO  | 0       |       |
| [stat_type5](#stat_type5)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_value5](#stat_value5)                             | smallint(6)           |      | NO  | 0       |       |
| [stat_type6](#stat_type6)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_value6](#stat_value6)                             | smallint(6)           |      | NO  | 0       |       |
| [stat_type7](#stat_type7)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_value7](#stat_value7)                             | smallint(6)           |      | NO  | 0       |       |
| [stat_type8](#stat_type8)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_value8](#stat_value8)                             | smallint(6)           |      | NO  | 0       |       |
| [stat_type9](#stat_type9)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_value9](#stat_value9)                             | smallint(6)           |      | NO  | 0       |       |
| [stat_type10](#stat_type10)                             | tinyint(3) unsigned   |      | NO  | 0       |       |
| [stat_value10](#stat_value10)                           | smallint(6)           |      | NO  | 0       |       |
| [dmg_min1](#dmg_min1)                                   | float                 |      | NO  | 0       |       |
| [dmg_max1](#dmg_max1)                                   | float                 |      | NO  | 0       |       |
| [dmg_type1](#dmg_type1)                                 | tinyint(3) unsigned   |      | NO  | 0       |       |
| [dmg_min2](#dmg_min2)                                   | float                 |      | NO  | 0       |       |
| [dmg_max2](#dmg_max2)                                   | float                 |      | NO  | 0       |       |
| [dmg_type2](#dmg_type2)                                 | tinyint(3) unsigned   |      | NO  | 0       |       |
| [dmg_min3](#dmg_min3)                                   | float                 |      | NO  | 0       |       |
| [dmg_max3](#dmg_max3)                                   | float                 |      | NO  | 0       |       |
| [dmg_type3](#dmg_type3)                                 | tinyint(3) unsigned   |      | NO  | 0       |       |
| [dmg_min4](#dmg_min4)                                   | float                 |      | NO  | 0       |       |
| [dmg_max4](#dmg_max4)                                   | float                 |      | NO  | 0       |       |
| [dmg_type4](#dmg_type4)                                 | tinyint(3) unsigned   |      | NO  | 0       |       |
| [dmg_min5](#dmg_min5)                                   | float                 |      | NO  | 0       |       |
| [dmg_max5](#dmg_max5)                                   | float                 |      | NO  | 0       |       |
| [dmg_type5](#dmg_type5)                                 | tinyint(3) unsigned   |      | NO  | 0       |       |
| [armor](#armor)                                         | smallint(5) unsigned  |      | NO  | 0       |       |
| [holy_res](#holy_res)                                   | tinyint(3) unsigned   |      | NO  | 0       |       |
| [fire_res](#fire_res)                                   | tinyint(3) unsigned   |      | NO  | 0       |       |
| [nature_res](#nature_res)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [frost_res](#frost_res)                                 | tinyint(3) unsigned   |      | NO  | 0       |       |
| [shadow_res](#shadow_res)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [arcane_res](#arcane_res)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [delay](#delay)                                         | smallint(5) unsigned  |      | NO  | 1000    |       |
| [ammo_type](#ammo_type)                                 | tinyint(3) unsigned   |      | NO  | 0       |       |
| [RangedModRange](#RangedModRange)                       | float                 |      | NO  | 0       |       |
| [spellid_1](#spellid_1)                                 | mediumint(8) unsigned |      | NO  | 0       |       |
| [spelltrigger_1](#spelltrigger_1)                       | tinyint(3) unsigned   |      | NO  | 0       |       |
| [spellcharges_1](#spellcharges_1)                       | tinyint(4)            |      | NO  | 0       |       |
| [spellppmRate_1](#spellppmRate_1)                       | float                 |      | NO  | 0       |       |
| [spellcooldown_1](#spellcooldown_1)                     | int(11)               |      | NO  | -1      |       |
| [spellcategory_1](#spellcategory_1)                     | smallint(5) unsigned  |      | NO  | 0       |       |
| [spellcategorycooldown_1](#spellcategorycooldown_1)     | int(11)               |      | NO  | -1      |       |
| [spellid_2](#spellid_2)                                 | mediumint(8) unsigned |      | NO  | 0       |       |
| [spelltrigger_2](#spelltrigger_2)                       | tinyint(3) unsigned   |      | NO  | 0       |       |
| [spellcharges_2](#spellcharges_2)                       | tinyint(4)            |      | NO  | 0       |       |
| [spellppmRate_2](#spellppmRate_2)                       | float                 |      | NO  | 0       |       |
| [spellcooldown_2](#spellcooldown_2)                     | int(11)               |      | NO  | -1      |       |
| [spellcategory_2](#spellcategory_2)                     | smallint(5) unsigned  |      | NO  | 0       |       |
| [spellcategorycooldown_2](#spellcategorycooldown_2)     | int(11)               |      | NO  | -1      |       |
| [spellid_3](#spellid_3)                                 | mediumint(8) unsigned |      | NO  | 0       |       |
| [spelltrigger_3](#spelltrigger_3)                       | tinyint(3) unsigned   |      | NO  | 0       |       |
| [spellcharges_3](#spellcharges_3)                       | tinyint(4)            |      | NO  | 0       |       |
| [spellppmRate_3](#spellppmRate_3)                       | float                 |      | NO  | 0       |       |
| [spellcooldown_3](#spellcooldown_3)                     | int(11)               |      | NO  | -1      |       |
| [spellcategory_3](#spellcategory_3)                     | smallint(5) unsigned  |      | NO  | 0       |       |
| [spellcategorycooldown_3](#spellcategorycooldown_3)     | int(11)               |      | NO  | -1      |       |
| [spellid_4](#spellid_4)                                 | mediumint(8) unsigned |      | NO  | 0       |       |
| [spelltrigger_4](#spelltrigger_4)                       | tinyint(3) unsigned   |      | NO  | 0       |       |
| [spellcharges_4](#spellcharges_4)                       | tinyint(4)            |      | NO  | 0       |       |
| [spellppmRate_4](#spellppmRate_4)                       | float                 |      | NO  | 0       |       |
| [spellcooldown_4](#spellcooldown_4)                     | int(11)               |      | NO  | -1      |       |
| [spellcategory_4](#spellcategory_4)                     | smallint(5) unsigned  |      | NO  | 0       |       |
| [spellcategorycooldown_4](#spellcategorycooldown_4)     | int(11)               |      | NO  | -1      |       |
| [spellid_5](#spellid_5)                                 | mediumint(8) unsigned |      | NO  | 0       |       |
| [spelltrigger_5](#spelltrigger_5)                       | tinyint(3) unsigned   |      | NO  | 0       |       |
| [spellcharges_5](#spellcharges_5)                       | tinyint(4)            |      | NO  | 0       |       |
| [spellppmRate_5](#spellppmRate_5)                       | float                 |      | NO  | 0       |       |
| [spellcooldown_5](#spellcooldown_5)                     | int(11)               |      | NO  | -1      |       |
| [spellcategory_5](#spellcategory_5)                     | smallint(5) unsigned  |      | NO  | 0       |       |
| [spellcategorycooldown_5](#spellcategorycooldown_5)     | int(11)               |      | NO  | -1      |       |
| [bonding](#bonding)                                     | tinyint(3) unsigned   |      | NO  | 0       |       |
| [description](#description)                             | varchar(255)          |      | NO  |         |       |
| [PageText](#PageText)                                   | mediumint(8) unsigned |      | NO  | 0       |       |
| [LanguageID](#LanguageID)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [PageMaterial](#PageMaterial)                           | tinyint(3) unsigned   |      | NO  | 0       |       |
| [startquest](#startquest)                               | mediumint(8) unsigned |      | NO  | 0       |       |
| [lockid](#lockid)                                       | mediumint(8) unsigned |      | NO  | 0       |       |
| [Material](#Material)                                   | tinyint(4)            |      | NO  | 0       |       |
| [sheath](#sheath)                                       | tinyint(3) unsigned   |      | NO  | 0       |       |
| [RandomProperty](#RandomProperty)                       | mediumint(8) unsigned |      | NO  | 0       |       |
| [RandomSuffix](#RandomSuffix)                           | mediumint(8) unsigned |      | NO  | 0       |       |
| [block](#block)                                         | mediumint(8) unsigned |      | NO  | 0       |       |
| [itemset](#itemset)                                     | mediumint(8) unsigned |      | NO  | 0       |       |
| [MaxDurability](#MaxDurability)                         | smallint(5) unsigned  |      | NO  | 0       |       |
| [area](#area)                                           | mediumint(8) unsigned |      | NO  | 0       |       |
| [Map](#Map)                                             | smallint(6)           |      | NO  | 0       |       |
| [BagFamily](#BagFamily)                                 | mediumint(9)          |      | NO  | 0       |       |
| [TotemCategory](#TotemCategory)                         | tinyint(4)            |      | NO  | 0       |       |
| [socketColor_1](#socketColor_1)                         | tinyint(4)            |      | NO  | 0       |       |
| [socketContent_1](#socketContent_1)                     | mediumint(9)          |      | NO  | 0       |       |
| [socketColor_2](#socketColor_2)                         | tinyint(4)            |      | NO  | 0       |       |
| [socketContent_2](#socketContent_2)                     | mediumint(9)          |      | NO  | 0       |       |
| [socketColor_3](#socketColor_3)                         | tinyint(4)            |      | NO  | 0       |       |
| [socketContent_3](#socketContent_3)                     | mediumint(9)          |      | NO  | 0       |       |
| [socketBonus](#socketBonus)                             | mediumint(9)          |      | NO  | 0       |       |
| [GemProperties](#GemProperties)                         | mediumint(9)          |      | NO  | 0       |       |
| [RequiredDisenchantSkill](#RequiredDisenchantSkill)     | smallint(6)           |      | NO  | -1      |       |
| [ArmorDamageModifier](#ArmorDamageModifier)             | float                 |      | NO  | 0       |       |
| [ScriptName](#ScriptName)                               | varchar(64)           |      | NO  |         |       |
| [DisenchantID](#DisenchantID)                           | mediumint(8) unsigned |      | NO  | 0       |       |
| [FoodType](#FoodType)                                   | tinyint(3) unsigned   |      | NO  | 0       |       |
| [minMoneyLoot](#minMoneyLoot)                           | int(10) unsigned      |      | NO  | 0       |       |
| [maxMoneyLoot](#maxMoneyLoot)                           | int(10) unsigned      |      | NO  | 0       |       |
| [Duration](#Duration)                                   | int(11)               |      | NO  | 0       |       |

\`item_template\` table rev. 7933

#### <span id="entry">entry</span>

The ID of the item. This ID is unique between all templates.

#### <span id="class">class</span>

The class of the item:

| ID  | Name                |
|-----|---------------------|
| 0   | Consumable          |
| 1   | Container           |
| 2   | Weapon              |
| 3   | Gem                 |
| 4   | Armor               |
| 5   | Reagent             |
| 6   | Projectile          |
| 7   | Trade Goods         |
| 8   | Generic(OBSOLETE)   |
| 9   | Recipe              |
| 10  | Money(OBSOLETE)     |
| 11  | Quiver              |
| 12  | Quest               |
| 13  | Key                 |
| 14  | Permanent(OBSOLETE) |
| 15  | Miscellaneous       |

  

#### <span id="subclass">subclass</span>

The subclass of the item. The following table lists all available subclass and class combinations and the subclass name.

| Class ID | Subclass ID | Subclass Name      | Comments                                              |
|----------|-------------|--------------------|-------------------------------------------------------|
| 0        | 0           | Consumable         | Usability in combat is decided by the spell assigned. |
| 0        | 1           | Potion             |                                                       |
| 0        | 2           | Elixir             |                                                       |
| 0        | 3           | Flask              |                                                       |
| 0        | 4           | Scroll             |                                                       |
| 0        | 5           | Food & Drink       |                                                       |
| 0        | 6           | Item Enhancement   |                                                       |
| 0        | 7           | Bandage            |                                                       |
| 0        | 8           | Other              |                                                       |
| 1        | 0           | Bag                |                                                       |
| 1        | 1           | Soul Bag           |                                                       |
| 1        | 2           | Herb Bag           |                                                       |
| 1        | 3           | Enchanting Bag     |                                                       |
| 1        | 4           | Engineering Bag    |                                                       |
| 1        | 5           | Gem Bag            |                                                       |
| 1        | 6           | Mining Bag         |                                                       |
| 1        | 7           | Leatherworking Bag |                                                       |
| 2        | 0           | Axe                | One handed                                            |
| 2        | 1           | Axe                | Two handed                                            |
| 2        | 2           | Bow                |                                                       |
| 2        | 3           | Gun                |                                                       |
| 2        | 4           | Mace               | One handed                                            |
| 2        | 5           | Mace               | Two handed                                            |
| 2        | 6           | Polearm            |                                                       |
| 2        | 7           | Sword              | One handed                                            |
| 2        | 8           | Sword              | Two handed                                            |
| 2        | 9           | Obsolete           |                                                       |
| 2        | 10          | Staff              |                                                       |
| 2        | 11          | Exotic             |                                                       |
| 2        | 12          | Exotic             |                                                       |
| 2        | 13          | Fist Weapon        |                                                       |
| 2        | 14          | Miscellaneous      | (Blacksmith Hammer, Mining Pick, etc.)                |
| 2        | 15          | Dagger             |                                                       |
| 2        | 16          | Thrown             |                                                       |
| 2        | 17          | Spear              |                                                       |
| 2        | 18          | Crossbow           |                                                       |
| 2        | 19          | Wand               |                                                       |
| 2        | 20          | Fishing Pole       |                                                       |
| 3        | 0           | Red                |                                                       |
| 3        | 1           | Blue               |                                                       |
| 3        | 2           | Yellow             |                                                       |
| 3        | 3           | Purple             |                                                       |
| 3        | 4           | Green              |                                                       |
| 3        | 5           | Orange             |                                                       |
| 3        | 6           | Meta               |                                                       |
| 3        | 7           | Simple             |                                                       |
| 3        | 8           | Prismatic          |                                                       |
| 4        | 0           | Miscellaneous      |                                                       |
| 4        | 1           | Cloth              |                                                       |
| 4        | 2           | Leather            |                                                       |
| 4        | 3           | Mail               |                                                       |
| 4        | 4           | Plate              |                                                       |
| 4        | 5           | Buckler(OBSOLETE)  |                                                       |
| 4        | 6           | Shield             |                                                       |
| 4        | 7           | Libram             |                                                       |
| 4        | 8           | Idol               |                                                       |
| 4        | 9           | Totem              |                                                       |
| 5        | 0           | Reagent            |                                                       |
| 6        | 0           | Wand(OBSOLETE)     |                                                       |
| 6        | 1           | Bolt(OBSOLETE)     |                                                       |
| 6        | 2           | Arrow              |                                                       |
| 6        | 3           | Bullet             |                                                       |
| 6        | 4           | Thrown(OBSOLETE)   |                                                       |
| 7        | 0           | Trade Goods        |                                                       |
| 7        | 1           | Parts              |                                                       |
| 7        | 2           | Explosives         |                                                       |
| 7        | 3           | Devices            |                                                       |
| 7        | 4           | Jewelcrafting      |                                                       |
| 7        | 5           | Cloth              |                                                       |
| 7        | 6           | Leather            |                                                       |
| 7        | 7           | Metal & Stone      |                                                       |
| 7        | 8           | Meat               |                                                       |
| 7        | 9           | Herb               |                                                       |
| 7        | 10          | Elemental          |                                                       |
| 7        | 11          | Other              |                                                       |
| 7        | 12          | Enchanting         |                                                       |
| 8        | 0           | Generic(OBSOLETE)  |                                                       |
| 9        | 0           | Book               |                                                       |
| 9        | 1           | Leatherworking     |                                                       |
| 9        | 2           | Tailoring          |                                                       |
| 9        | 3           | Engineering        |                                                       |
| 9        | 4           | Blacksmithing      |                                                       |
| 9        | 5           | Cooking            |                                                       |
| 9        | 6           | Alchemy            |                                                       |
| 9        | 7           | First Aid          |                                                       |
| 9        | 8           | Enchanting         |                                                       |
| 9        | 9           | Fishing            |                                                       |
| 9        | 10          | Jewelcrafting      |                                                       |
| 10       | 0           | Money(OBSOLETE)    |                                                       |
| 11       | 0           | Quiver(OBSOLETE)   |                                                       |
| 11       | 1           | Quiver(OBSOLETE)   |                                                       |
| 11       | 2           | Quiver             | Can hold arrows                                       |
| 11       | 3           | Ammo Pouch         | Can hold bullets                                      |
| 12       | 0           | Quest              |                                                       |
| 13       | 0           | Key                |                                                       |
| 13       | 1           | Lockpick           |                                                       |
| 14       | 0           | Permanent          |                                                       |
| 15       | 0           | Junk               |                                                       |
| 15       | 1           | Reagent            |                                                       |
| 15       | 2           | Pet                |                                                       |
| 15       | 3           | Holiday            |                                                       |
| 15       | 4           | Other              |                                                       |

  

#### <span id="unk0">unk0</span>

*This field has no description yet.*

#### <span id="name">name</span>

The item's name that will be displayed.

#### <span id="displayid">displayid</span>

The model ID of the item. Each model has its own icon assigned so this field controls both the model appearance and the icon.

#### <span id="Quality">Quality</span>

The quality of the item:

| ID  | Color  | Quality   |
|-----|--------|-----------|
| 0   | Grey   | Poor      |
| 1   | White  | Common    |
| 2   | Green  | Uncommon  |
| 3   | Blue   | Rare      |
| 4   | Purple | Epic      |
| 5   | Orange | Legendary |
| 6   | Red    | Artifact  |

  

#### <span id="Flags">Flags</span>

Bitmask field that contains flags that the item has on it. As all other such fields, just add the flags together to combine them. Possible flags are listed below.

| Flag    | Comments                                                             |
|---------|----------------------------------------------------------------------|
| 1       | Soulbound                                                            |
| 2       | Conjured                                                             |
| 4       | Lootable (can be opened by right-click)                              |
| 8       | Wrapped                                                              |
| 9       | Heroic Item                                                          |
| 32      | Totem                                                                |
| 64      | Activatable with right-click                                         |
| 256     | Wrapper                                                              |
| 1024    | Gifts                                                                |
| 2048    | Item is party loot and can be looted by all                          |
| 8192    | Charter (Arena or Guild)                                             |
| 32768   | PvP reward item                                                      |
| 524288  | Unique equipped (player can only have one equipped at the same time) |
| 4194304 | Throwable (for tooltip ingame)                                       |
| 8388608 | Special Use                                                          |

  

#### <span id="BuyCount">BuyCount</span>

The size of the item stack when sold by vendors. Also if a vendor has limited copies of this item available, everytime the vendor list is refreshed (See [npc_vendor.incrtime](Npc_vendor#incrtime "Npc vendor")), the number of copies increases by this number.

#### <span id="BuyPrice">BuyPrice</span>

The price required to pay to buy this item from a vendor, in copper.

#### <span id="SellPrice">SellPrice</span>

The price that the vendor will pay you for the item when you sell it and if it is possible to be sold, in copper. Put in 0 if the item cannot be sold to a vendor.

#### <span id="InventoryType">InventoryType</span>

In what slot the item can be equipped.

| ID  | Slot Name     | ID  | Slot Name       |
|-----|---------------|-----|-----------------|
| 0   | Non equipable | 15  | Ranged          |
| 1   | Head          | 16  | Back            |
| 2   | Neck          | 17  | Two-Hand        |
| 3   | Shoulder      | 18  | Bag             |
| 4   | Shirt         | 19  | Tabard          |
| 5   | Chest         | 20  | Robe            |
| 6   | Waist         | 21  | Main hand       |
| 7   | Legs          | 22  | Off hand        |
| 8   | Feet          | 23  | Holdable (Tome) |
| 9   | Wrists        | 24  | Ammo            |
| 10  | Hands         | 25  | Thrown          |
| 11  | Finger        | 26  | Ranged right    |
| 12  | Trinket       | 27  | Quiver          |
| 13  | Weapon        | 28  | Relic           |
| 14  | Shield        |     |                 |

  

#### <span id="AllowableClass">AllowableClass</span>

Bitmask controlling which classes can use this item. Add ids together to combine class possibilities. Use -1 if all classes can use it.

| Value | ID  | Name    |
|-------|-----|---------|
| 1     | 1   | Warrior |
| 2     | 2   | Paladin |
| 4     | 3   | Hunter  |
| 8     | 4   | Rogue   |
| 16    | 5   | Priest  |
| 64    | 7   | Shaman  |
| 128   | 8   | Mage    |
| 256   | 9   | Warlock |
| 1024  | 11  | Druid   |

#### <span id="AllowableRace">AllowableRace</span>

Bitmask controlling which races can use this item. Add ids together to combine race possibilities. Use -1 for all races.

| Value | ID  | Name      |
|-------|-----|-----------|
| 1     | 1   | Human     |
| 2     | 2   | Orc       |
| 4     | 3   | Dwarf     |
| 8     | 4   | Night Elf |
| 16    | 5   | Undead    |
| 32    | 6   | Tauren    |
| 64    | 7   | Gnome     |
| 128   | 8   | Troll     |
| 512   | 10  | Blood Elf |
| 1024  | 11  | Draenei   |

#### <span id="ItemLevel">ItemLevel</span>

Base item level.

#### <span id="RequiredLevel">RequiredLevel</span>

Required level the player has to be to use this item.

#### <span id="RequiredSkill">RequiredSkill</span>

The skill required to use this item. See SkillLine.dbc

#### <span id="RequiredSkillRank">RequiredSkillRank</span>

The required skill rank the player needs to have to use this item.

#### <span id="requiredspell">requiredspell</span>

The required spell that the player needs to have to use this item.

#### <span id="requiredhonorrank">requiredhonorrank</span>

The honor rank the player needs to have to use this item.

#### <span id="RequiredCityRank">RequiredCityRank</span>

*This field has no description yet.*

#### <span id="RequiredReputationFaction">RequiredReputationFaction</span>

The faction template ID (from [Faction.dbc](Faction "Faction.dbc")) of the faction that the player has to have a certain ranking with.

#### <span id="RequiredReputationRank">RequiredReputationRank</span>

The rank the player has to have with the faction from [RequiredReputationFaction](#RequiredReputationFaction).

| ID  | Rank       |
|-----|------------|
| 0   | Hated      |
| 1   | Hostile    |
| 2   | Unfriendly |
| 3   | Neutral    |
| 4   | Friendly   |
| 5   | Honored    |
| 6   | Revered    |
| 7   | Exalted    |

  

#### <span id="maxcount">maxcount</span>

Maximum number of copies of this item a player can have. Use 0 for infinite.

#### <span id="stackable">stackable</span>

The number of copies of this item that can be stacked in the same slot.

#### <span id="ContainerSlots">ContainerSlots</span>

If the item is a bag, this field controls the number of slots the bag has.

#### <span id="stat_type">stat_type</span>

The type of stat to modify.

| ID  | Stat Type                         |
|-----|-----------------------------------|
| 0   | ITEM_MOD_MANA                     |
| 1   | ITEM_MOD_HEALTH                   |
| 3   | ITEM_MOD_AGILITY                  |
| 4   | ITEM_MOD_STRENGTH                 |
| 5   | ITEM_MOD_INTELLECT                |
| 6   | ITEM_MOD_SPIRIT                   |
| 7   | ITEM_MOD_STAMINA                  |
| 12  | ITEM_MOD_DEFENSE_SKILL_RATING     |
| 13  | ITEM_MOD_DODGE_RATING             |
| 14  | ITEM_MOD_PARRY_RATING             |
| 15  | ITEM_MOD_BLOCK_RATING             |
| 16  | ITEM_MOD_HIT_MELEE_RATING         |
| 17  | ITEM_MOD_HIT_RANGED_RATING        |
| 18  | ITEM_MOD_HIT_SPELL_RATING         |
| 19  | ITEM_MOD_CRIT_MELEE_RATING        |
| 20  | ITEM_MOD_CRIT_RANGED_RATING       |
| 21  | ITEM_MOD_CRIT_SPELL_RATING        |
| 22  | ITEM_MOD_HIT_TAKEN_MELEE_RATING   |
| 23  | ITEM_MOD_HIT_TAKEN_RANGED_RATING  |
| 24  | ITEM_MOD_HIT_TAKEN_SPELL_RATING   |
| 25  | ITEM_MOD_CRIT_TAKEN_MELEE_RATING  |
| 26  | ITEM_MOD_CRIT_TAKEN_RANGED_RATING |
| 27  | ITEM_MOD_CRIT_TAKEN_SPELL_RATING  |
| 28  | ITEM_MOD_HASTE_MELEE_RATING       |
| 29  | ITEM_MOD_HASTE_RANGED_RATING      |
| 30  | ITEM_MOD_HASTE_SPELL_RATING       |
| 31  | ITEM_MOD_HIT_RATING               |
| 32  | ITEM_MOD_CRIT_RATING              |
| 33  | ITEM_MOD_HIT_TAKEN_RATING         |
| 34  | ITEM_MOD_CRIT_TAKEN_RATING        |
| 35  | ITEM_MOD_RESILIENCE_RATING        |
| 36  | ITEM_MOD_HASTE_RATING             |
| 37  | ITEM_MOD_EXPERTISE_RATING         |

  

#### <span id="stat_value">stat_value</span>

The value to change the stat type to.

#### <span id="dmg_min">dmg_min</span>

The minimum damage of the item.

#### <span id="dmg_max">dmg_max</span>

The maximum damage of the item.

#### <span id="dmg_type">dmg_type</span>

The damage type that the item uses.

| ID  | Damage Type |
|-----|-------------|
| 0   | Physical    |
| 1   | Holy        |
| 2   | Fire        |
| 3   | Nature      |
| 4   | Frost       |
| 5   | Shadow      |
| 6   | Arcane      |

  

#### <span id="armor">armor</span>

The armor value of the item.

#### <span id="holy_res">holy_res</span>

Holy resistance.

#### <span id="fire_res">fire_res</span>

Fire resistance.

#### <span id="nature_res">nature_res</span>

Nature resistance.

#### <span id="frost_res">frost_res</span>

Frost resistance.

#### <span id="shadow_res">shadow_res</span>

Shadow resistance.

#### <span id="arcane_res">arcane_res</span>

Arcane resistance.

#### <span id="delay">delay</span>

The time in milliseconds between successive hits.

#### <span id="ammo_type">ammo_type</span>

The type of ammunition the item uses. Arrows = 2; Bullets = 3

#### <span id="RangedModRange">RangedModRange</span>

*This field has no description yet.*

#### <span id="spellid">spellid</span>

The spell ID of the spell that the item can cast or trigger.

#### <span id="spelltrigger">spelltrigger</span>

The type of trigger for the spell.

| ID  | Trigger Type      |
|-----|-------------------|
| 0   | Use               |
| 1   | On Equip          |
| 2   | Chance on Hit     |
| 4   | Soulstone         |
| 5   | Use with no delay |

  

#### <span id="spellcharges">spellcharges</span>

The number of times that the item can cast the spell. If 0, then infinite charges are possible. If negative, then after the number of charges is depleted, the item is deleted as well. If positive, then the item is not deleted after all the charges are spent.

#### <span id="spellppmRate">spellppmRate</span>

The proc per minute rate controlling how often the spell is triggered (if [\#spelltrigger](#spelltrigger) == 2).

#### <span id="spellcooldown">spellcooldown</span>

The cooldown in milliseconds for the specific spell controlling how often the spell can be used. Use -1 to use the default spell cooldown.

#### <span id="spellcategory">spellcategory</span>

The category that the spell is in.

#### <span id="spellcategorycooldown">spellcategorycooldown</span>

The cooldown time in milliseconds that is applied to all other spells in the category that the triggered spell is also in. Use -1 to use the default spell cooldown.

#### <span id="bonding">bonding</span>

The bonding for the item.

| ID  | Bonding Type         |
|-----|----------------------|
| 1   | Binds when picked up |
| 2   | Binds when equipped  |
| 3   | Binds when used      |
| 4   | Quest item           |

  

#### <span id="description">description</span>

The description that appears in orange letters at the bottom of the item tooltip.

#### <span id="PageText">PageText</span>

The ID referring to the text that the item will show (if it is a book or a letter, etc). The item will have a magnifying glass cursor in the game and will show the text when right-clicked. See [page_text.entry](Page_text#entry "Page text")

#### <span id="LanguageID">LanguageID</span>

The language that the item text is written in.

| ID  | Name           |
|-----|----------------|
| 1   | Orcish         |
| 2   | Darnassian     |
| 3   | Taurahe        |
| 6   | Dwarvish       |
| 7   | Common         |
| 8   | Demonic        |
| 9   | Titan          |
| 10  | Thalassian     |
| 11  | Draconic       |
| 12  | Kalimag        |
| 13  | Gnomish        |
| 14  | Troll          |
| 33  | Gutterspeak    |
| 35  | Draenei        |
| 36  | Zombie         |
| 37  | Gnomish Binary |
| 38  | Goblin Binary  |

#### <span id="PageMaterial">PageMaterial</span>

The background texture that appears in the page text window.

| ID  | Name      |
|-----|-----------|
| 1   | Parchment |
| 2   | Stone     |
| 3   | Marble    |
| 4   | Silver    |
| 5   | Bronze    |
| 6   | Valentine |
| 7   | Illidan   |

#### <span id="startquest">startquest</span>

The ID of the quest that this item will start if right-clicked. See [quest_template.entry](Quest_template#entry "Quest template")

#### <span id="lockid">lockid</span>

The lock entry ID that this item (which serves as a key) is tied to. This field is used in key-door mechanics. See Lock.dbc

#### <span id="Material">Material</span>

The material that the item is made of. The value here affects the sound that the item makes when moved. Use -1 for consumable items like food, reagents, etc.

| ID  | Material |
|-----|----------|
| 1   | Metal    |
| 2   | Wood     |
| 3   | Liquid   |
| 4   | Jewelry  |
| 5   | Chain    |
| 6   | Plate    |
| 7   | Cloth    |
| 8   | Leather  |

#### <span id="sheath">sheath</span>

Controls how the item is put away on the character (pressing the 'Z' hotkey).

| ID  | Type              | Position                                  |
|-----|-------------------|-------------------------------------------|
| 1   | Two Handed Weapon | Diagonally accross the back pointing down |
| 2   | Staff             | Diagonally accross the back poiting up    |
| 3   | One Handed        | To the side                               |
| 4   | Shield            | On the back in the middle                 |
| 5   | Enchanter's Rod   |                                           |
| 6   | Off hand          | On the other side of One Handed           |

  

#### <span id="RandomProperty">RandomProperty</span>

The number in this field points to [item_enchantment_template.entry](Item_enchantment_template#entry "Item enchantment template") and ties in an item's chance at having a random property attached to it when it shows up for the first time. This field and the [RandomSuffix](#RandomSuffix) field CANNOT both have non-zero values. Either one is filled, or the other. Also, the primary source for the number in this field are WDBs.

#### <span id="RandomSuffix">RandomSuffix</span>

The number in this field points to [item_enchantment_template.entry](Item_enchantment_template#entry "Item enchantment template") and ties in an item's chance at having a random suffix attached to it when it shows up for the first time. This field and the [RandomProperty](#RandomProperty) field CANNOT both have non-zero values. Either one is filled, or the other. Also, the primary source for the number in this field are WDBs.

#### <span id="block">block</span>

If the item is a shield, the block chance of the shield.

#### <span id="itemset">itemset</span>

The ID of the item set that this item belongs to. To save you some time, you CAN NOT make up new item sets. Item sets are defined in ItemSet.dbc

#### <span id="MaxDurability">MaxDurability</span>

The maximum durability of this item.

#### <span id="area">area</span>

The zone ID that this item can be used in.

#### <span id="Map">Map</span>

The map ID that this item can be used in.

#### <span id="BagFamily">BagFamily</span>

If the item is a bag, this field is a bitmask controlling what types of items can be put in this bag. You can combine different types by adding up the bit numbers.

| ID   | Bag Family Mask         |
|------|-------------------------|
| 0    | None                    |
| 1    | Arrows                  |
| 2    | Bullets                 |
| 4    | Soul Shards             |
| 8    | Leatherworking Supplies |
| 32   | Herbs                   |
| 64   | Enchanting Supplies     |
| 128  | Engineering Supplies    |
| 256  | Keys                    |
| 512  | Gems                    |
| 1024 | Mining Supplies         |

#### <span id="TotemCategory">TotemCategory</span>

Corresponds to the ID in TotemCategory.dbc.

| ID  | Category Name         |
|-----|-----------------------|
| 1   | TC_SKINNING_SKIFE     |
| 2   | TC_EARTH_TOTEM        |
| 3   | TC_AIR_TOTEM          |
| 4   | TC_FIRE_TOTEM         |
| 5   | TC_WATER_TOTEM        |
| 6   | TC_COPPER_ROD         |
| 7   | TC_SILVER_ROD         |
| 8   | TC_GOLDEN_ROD         |
| 9   | TC_TRUESILVER_ROD     |
| 10  | TC_ARCANITE_ROD       |
| 11  | TC_MINING_PICK        |
| 12  | TC_PHILOSOPHERS_STONE |
| 13  | TC_BLACKSMITH_HAMMER  |
| 14  | TC_ARCLIGHT_SPANNER   |
| 15  | TC\_ GYROMATIC_MA     |
| 21  | TC_MASTER_TOTEM       |
| 41  | TC_FEL_IRON_ROD       |
| 62  | TC_ADAMANTITE_ROD     |
| 63  | TC_ETERNIUM_ROD       |

  

#### <span id="socketColor">socketColor</span>

The color of the socket that can be placed in this item.

| ID  | Color  |
|-----|--------|
| 1   | Meta   |
| 2   | Red    |
| 4   | Yellow |
| 8   | Blue   |

  

#### <span id="socketContent">socketContent</span>

*This field has no description yet.*

#### <span id="socketBonus">socketBonus</span>

*This field has no description yet.*

#### <span id="GemProperties">GemProperties</span>

The value here corresponds to the ID in GemProperties.dbc.

#### <span id="RequiredDisenchantSkill">RequiredDisenchantSkill</span>

The required proficiency in disenchanting that the player needs to have to be able to disenchant this item.

#### <span id="ArmorDamageModifier">ArmorDamageModifier</span>

*This field has no description yet.*

#### <span id="ScriptName">ScriptName</span>

The name of the script that the item should use. There is no 'internalitemhandler' or 'internalitemhanler' script so trinity will ignore any such values in this field.

#### <span id="DisenchantID">DisenchantID</span>

The disenchant loot template ID. See [disenchant_loot_template.entry](Loot_Template_tables#entry "Loot Template tables")

#### <span id="FoodType">FoodType</span>

If this item is a food type item, this field defines what type of food it is for hunters who want to feed their pets. It controls in what diet this food item falls in. NOTE: Raw meat and fish is not the same as regular meat and fish. It seems that the last two types of diets include grey "poor" types of food that players have no use for but some pets seem to be able to eat. Also, those food types appeared in TBC so most likely only TBC pets will have those types of diets.

| ID  | Type     |
|-----|----------|
| 1   | Meat     |
| 2   | Fish     |
| 3   | Cheese   |
| 4   | Bread    |
| 5   | Fungus   |
| 6   | Fruit    |
| 7   | Raw Meat |
| 8   | Raw Fish |

  

#### <span id="minMoneyLoot">minMoneyLoot</span>

If the item is a container that can contain money, then this field defines the minimum coinage held in this container, in copper.

#### <span id="maxMoneyLoot">maxMoneyLoot</span>

If the item is a container that can contain money, then this field defines the maximum coinage held in this container, in copper.

#### <span id="Duration">Duration</span>

The duration of the item in seconds. If positive, it is the duration measured in ingame time. If negative, it is the duration measured in real time.
