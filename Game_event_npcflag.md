# game_event_npcflag

## Contents

- [guid](#guid)
- [event_id](#event_id)
- [npcflag](#npcflag)

[← Back to World database](Category_World_database "Category:World database")

This table contains [npcflags](Creature_template#npcflags "Creature template") that are to be added to an NPC when the specified event is active for the creature with the given guid.

| Field                 | Type                  | Null | Key | Default | Extra |
|-----------------------|-----------------------|------|-----|---------|-------|
| [guid](#guid)         | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [event_id](#event_id) | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [npcflag](#npcflag)   | int(10) unsigned      |      | NO  | 0       |       |

\`game_event_npcflag\` table rev. 7933

#### <span id="guid">guid</span>

The [guid](Creature#guid "Creature") of the [creature](Creature "Creature") that you want to change [npcflags](Creature_template#npcflags "Creature template") for.

#### <span id="event_id">event_id</span>

The [event](Game_event#entry "Game event") that is tied to this [npcflags](Creature_template#npcflags "Creature template") change.

#### <span id="npcflag">npcflag</span>

The [npcflags](Creature_template#npcflags "Creature template") that you want to set. The value specified here is bitwise added to the [npcflags](Creature_template#npcflags "Creature template") already set on the NPC.
