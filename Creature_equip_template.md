# creature_equip_template

## Contents

- [entry](#entry)
- [equipmodel1](#equipmodel1)
- [equipmodel2](#equipmodel2)
- [equipmodel3](#equipmodel3)
- [equipinfo](#equipinfo)
- [equipslot](#equipslot)

[← Back to World database](Category_World_database "Category:World database")

This table contains all equipment mobs can wear.

Creature equipped items are usually items not in item_template table so not usable by players.

| Field                       | Type                  | Null | Key | Default | Extra |
|-----------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)             | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [equipmodel1](#equipmodel1) | mediumint(8) unsigned |      | NO  | 0       |       |
| [equipmodel2](#equipmodel2) | mediumint(8) unsigned |      | NO  | 0       |       |
| [equipmodel3](#equipmodel3) | mediumint(8) unsigned |      | NO  | 0       |       |
| [equipinfo1](#equipinfo)    | int(10) unsigned      |      | NO  | 0       |       |
| [equipinfo2](#equipinfo)    | int(10) unsigned      |      | NO  | 0       |       |
| [equipinfo3](#equipinfo)    | int(10) unsigned      |      | NO  | 0       |       |
| [equipslot1](#equipslot)    | int(11)               |      | NO  | 0       |       |
| [equipslot2](#equipslot)    | int(11)               |      | NO  | 0       |       |
| [equipslot3](#equipslot)    | int(11)               |      | NO  | 0       |       |

\`creature_equip_template\` table rev. 7933

#### <span id="entry">entry</span>

Unique Id of the equipment, no link with any official data. This id is free.

#### <span id="equipmodel1">equipmodel1</span>

This is the item of the equipment used in right hand from Item.dbc.

#### <span id="equipmodel2">equipmodel2</span>

This is the item of the equipment used in left hand from Item.dbc.

#### <span id="equipmodel3">equipmodel3</span>

This is the item of the equipment used in distance slot. It comes from Item.dbc.

#### <span id="equipinfo">equipinfo</span>

*This field has no description yet.*

#### <span id="equipslot">equipslot</span>

*This field has no description yet.*
