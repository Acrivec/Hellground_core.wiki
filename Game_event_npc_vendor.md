# game_event_npc_vendor

## Contents

- [event](#event)
- [guid](#guid)
- [item](#item)
- [maxcount](#maxcount)
- [incrtime](#incrtime)
- [ExtendedCost](#ExtendedCost)

[← Back to World database](Category_World_database "Category:World database")

This table allows you to change the items a vendor sells, or to create a vendor list for an NPC who does not sell items unless an event is active.

| Field                         | Type                  | Null | Key | Default | Extra |
|-------------------------------|-----------------------|------|-----|---------|-------|
| [event](#event)               | mediumint(8) unsigned |      | NO  | 0       |       |
| [guid](#guid)                 | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [item](#item)                 | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [maxcount](#maxcount)         | mediumint(8) unsigned |      | NO  | 0       |       |
| [incrtime](#incrtime)         | mediumint(8) unsigned |      | NO  | 0       |       |
| [ExtendedCost](#ExtendedCost) | mediumint(8) unsigned |      | NO  | 0       |       |

\`game_event_npc_vendor\` table rev. 7933

#### <span id="event">event</span>

This is the event [ID](Game_event#entry "Game event") from the [game_event](Game_event "Game event") table that you wish to setup a vendor list for while the event is running.

#### <span id="guid">guid</span>

This is the [guid](Creature#guid "Creature") of the NPC that you wish to create a vendor list for.

#### <span id="item">item</span>

This is an [item](Item_template#entry "Item template") from the [item_template](Item_template "Item template") table.

#### <span id="maxcount">maxcount</span>

The maximum number of copies of the item the vendor has available to be sold before [incrtime](#incrtime) is up. If 0, then it is an unlimited number of copies.

#### <span id="incrtime">incrtime</span>

Combined with [maxcount](#maxcount), this field tells how often (in seconds) the vendor list is refreshed and the limited item copies are restocked. For limited item copies, every refresh, the quantity is increased by [item_template.BuyCount](Item_template#BuyCount "Item template")

#### <span id="ExtendedCost">ExtendedCost</span>

The value here corresponds to the ID in ItemExtendedCost.dbc and that ID controls the item's non monetary price, be it honor points, arena points, different types of badges or any combination of the above.
