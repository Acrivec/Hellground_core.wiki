# game_event_gameobject_quest

## Contents

- [id](#id)
- [quest](#quest)
- [event](#event)

[← Back to World database](Category_World_database "Category:World database")

This table holds information on quests that should only be available when an event is currently taking place.

| Field           | Type                  | Null | Key | Default | Extra |
|-----------------|-----------------------|------|-----|---------|-------|
| [id](#id)       | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [quest](#quest) | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [event](#event) | smallint(5) unsigned  | PRI  | NO  | 0       |       |

\`game_event_gameobject_quest\` table rev. 7933

#### <span id="id">id</span>

The Gameobject ID. See [gameobject_template.entry](Gameobject_template#entry "Gameobject template")

#### <span id="quest">quest</span>

The quest ID. See [quest_template.entry](Quest_template#entry "Quest template")

#### <span id="event">event</span>

The event ID. See [game_event.entry](Game_event#entry "Game event")
