# spell_disabled

## Contents

- [entry](#entry)
- [disable_mask](#disable_mask)
- [comment](#comment)

[← Back to World database](Category_World_database "Category:World database")

This table is used to disable spells.

| Field                         | Type             | Null | Key | Default | Extra |
|-------------------------------|------------------|------|-----|---------|-------|
| [entry](#entry)               | int(11) unsigned | PRI  | NO  | 0       |       |
| [disable_mask](#disable_mask) | int(8) unsigned  |      | NO  | 0       |       |
| [comment](#comment)           | varchar(64)      |      | NO  |         |       |

\`spell_disabled\` table rev. 7933

#### <span id="entry">entry</span>

The spell ID.

#### <span id="disable_mask">disable_mask</span>

Specifies who the spell is disabled for. Bit mask.

| Value | Type                                              |
|-------|---------------------------------------------------|
| 0     | Spell enabled                                     |
| 1     | Spell disabled for players                        |
| 2     | Spell disabled for creatures/npc/pets             |
| 4     | Spell disabled for players and creatures/npc/pets |

#### <span id="comment">comment</span>

Text comment for the disabled spell.
