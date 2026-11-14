# npc_vendor

## Contents

- [entry](#entry)
- [item](#item)
- [maxcount](#maxcount)
- [incrtime](#incrtime)
- [ExtendedCost](#ExtendedCost)

[← Back to World database](Category_World_database "Category:World database")

This table holds the vendor data for all NPCs that sell items. The price for each item is in its item template as [BuyPrice](Item_template#BuyPrice "Item template") or as [ExtendedCost](Item_template#ExtendedCost "Item template")

| Field                         | Type                  | Null | Key | Default | Extra |
|-------------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)               | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [item](#item)                 | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [maxcount](#maxcount)         | tinyint(3) unsigned   |      | NO  | 0       |       |
| [incrtime](#incrtime)         | int(10) unsigned      |      | NO  | 0       |       |
| [ExtendedCost](#ExtendedCost) | mediumint(8) unsigned |      | NO  | 0       |       |

\`npc_vendor\` table rev. 7933

#### <span id="entry">entry</span>

The ID of the creature. See [creature_template.entry](Creature_template#entry "Creature template")

#### <span id="item">item</span>

The item ID. See [item_template.entry](Item_template#entry "Item template")

#### <span id="maxcount">maxcount</span>

The maximum number of copies of the item the vendor has available to be sold. If 0, then it is an unlimited number of copies.

#### <span id="incrtime">incrtime</span>

Combined with [maxcount](#maxcount), this field tells how often (in seconds) the vendor list is refreshed and the limited item copies are restocked. For limited item copies, every refresh, the quantity is increased by [item_template.BuyCount](Item_template#BuyCount "Item template")

#### <span id="ExtendedCost">ExtendedCost</span>

The value here corresponds to the ID in ItemExtendedCost.dbc and that ID controls the item's non monetary price, be it honor points, arena points, different types of badges or any combination of the above.
