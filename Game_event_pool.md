# game_event_pool

## Contents

- [pool_entry](#pool_entry)
- [event](#event)

[← Back to World database](Category_World_database "Category:World database")

This table determines if a given [pool](Pool_template "Pool template") is active for a given game event.

| Field                     | Type                  | Null | Key | Default | Extra |
|---------------------------|-----------------------|------|-----|---------|-------|
| [pool_entry](#pool_entry) | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [event](#event)           | smallint(6)           |      | NO  | 0       |       |

\`game_event_pool\` table rev. 7933

#### <span id="pool_entry">pool_entry</span>

This is [ID](Pool_template#entry "Pool template") of the pool that you want either active or removed for the event.

#### <span id="event">event</span>

This is the [ID](Game_event#entry "Game event") of the event.

- +event adds the pool
- -event removed the pool
