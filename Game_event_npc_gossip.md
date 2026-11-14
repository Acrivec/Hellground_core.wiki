# game_event_npc_gossip

## Contents

- [guid](#guid)
- [event_id](#event_id)
- [textid](#textid)

[← Back to World database](Category_World_database "Category:World database")

This table allows you to change the gossip ID of a given NPC when a game event is active.

| Field                 | Type                  | Null | Key | Default | Extra |
|-----------------------|-----------------------|------|-----|---------|-------|
| [guid](#guid)         | int(10) unsigned      | PRI  | NO  |         |       |
| [event_id](#event_id) | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [textid](#textid)     | mediumint(8) unsigned |      | NO  | 0       |       |

\`game_event_npc_gossip\` table rev. 7933

#### <span id="guid">guid</span>

This is the [guid](Creature#guid "Creature") of the [creature](Creature "Creature") that you wish to have different gossip for this event.

#### <span id="event_id">event_id</span>

This is the [entry](Game_event#entry "Game event") from the [game_event](Game_event "Game event") table.

#### <span id="textid">textid</span>

This is the [ID](Npc_text#ID "Npc text") from the [npc_text](Npc_text "Npc text") table for the text that you wish the NPC to say while this event is active.
