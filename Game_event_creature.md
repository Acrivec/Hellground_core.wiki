# game_event_creature

## Contents

- [guid](#guid)
- [event](#event)

[← Back to World database](Category_World_database "Category:World database")

Contains all creature instances that have to be spawned/unspawned during defined game events.

| Field           | Type             | Null | Key | Default | Extra |
|-----------------|------------------|------|-----|---------|-------|
| [guid](#guid)   | int(10) unsigned | PRI  | NO  |         |       |
| [event](#event) | smallint(6)      | PRI  | NO  | 0       |       |

\`game_event_creature\` table rev. 7933

#### <span id="guid">guid</span>

Guid of the creature participating in the event ([creature.guid](Creature#guid "Creature"))

#### <span id="event">event</span>

Entry of the event ([game_event.entry](Game_event#entry "Game event"))

- Use **+**[entry](Game_event#entry "Game event") to have the creature added during the event
- Use **-**[entry](Game_event#entry "Game event") to have it removed during the event
