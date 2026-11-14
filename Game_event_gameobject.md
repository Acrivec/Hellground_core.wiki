# game_event_gameobject

## Contents

- [guid](#guid)
- [event](#event)

[← Back to World database](Category_World_database "Category:World database")

Contains all gameobject instances that participate to any game event.

| Field           | Type             | Null | Key | Default | Extra |
|-----------------|------------------|------|-----|---------|-------|
| [guid](#guid)   | int(10) unsigned | PRI  | NO  |         |       |
| [event](#event) | smallint(6)      | PRI  | NO  | 0       |       |

\`game_event_gameobject\` table rev. 7933

#### <span id="guid">guid</span>

Guid of the gameobject participating in the event ([gameobject.guid](Gameobject#guid "Gameobject"))

#### <span id="event">event</span>

Entry of the event ([game_event.entry](Game_event#entry "Game event"))

- Use **+**[entry](Game_event#entry "Game event") to have the gameobject added during the event
- Use **-**[entry](Game_event#entry "Game event") to have it removed during the event
