# game_event_prerequisite

## Contents

- [event_id](#event_id)
- [prerequisite_event](#prerequisite_event)

[← Back to World database](Category_World_database "Category:World database")

This table contains events that must have been completed to start the given event. You can have more than one event that must be completed before the next will start.

| Field                                     | Type                  | Null | Key | Default | Extra |
|-------------------------------------------|-----------------------|------|-----|---------|-------|
| [event_id](#event_id)                     | mediumint(8) unsigned | PRI  | NO  |         |       |
| [prerequisite_event](#prerequisite_event) | mediumint(8) unsigned | PRI  | NO  |         |       |

\`game_event_prerequisite\` table rev. 7933

#### <span id="event_id">event_id</span>

This is the [event](Game_event#entry "Game event") that will start when all prerequisite events have been completed.

#### <span id="prerequisite_event">prerequisite_event</span>

The is the [event](Game_event#entry "Game event") that must be completed before the next [event](#event_id) will start.
