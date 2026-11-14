# Game event

## Contents

- [entry](#entry)
- [start_time](#start_time)
- [end_time](#end_time)
- [occurence](#occurence)
- [length](#length)
- [description](#description)
- [world_event](#world_event)

[← Back to World database](Category_World_database "Category:World database")

This table is contains definitions for all game events that are activated or deactivated automatically by the Game Event System in the core.

| Field                       | Type                  | Null | Key | Default             | Extra |
|-----------------------------|-----------------------|------|-----|---------------------|-------|
| [entry](#entry)             | mediumint(8) unsigned | PRI  | NO  |                     |       |
| [start_time](#start_time)   | timestamp             |      | NO  | 0000-00-00 00:00:00 |       |
| [end_time](#end_time)       | timestamp             |      | NO  | 0000-00-00 00:00:00 |       |
| [occurence](#occurence)     | bigint(20) unsigned   |      | NO  | 5184000             |       |
| [length](#length)           | bigint(20) unsigned   |      | NO  | 2592000             |       |
| [description](#description) | varchar(255)          |      | YES |                     |       |
| [world_event](#world_event) | tinyint(3) unsigned   |      | NO  | 0                   |       |

\`game_event\` table rev. 7933

#### <span id="entry">entry</span>

Entry of the event. Keep it as low as possible and prevent making holes in the list. Higher the max id is, the more memory will be used to store the event data.

#### <span id="start_time">start_time</span>

Absolute start date of the event. The event will start occurring only if the local time at the server is after the one set here.

#### <span id="end_time">end_time</span>

Absolute end date of the event. The event will stop occurring if the local time at the server is after the one set here.

#### <span id="occurence">occurence</span>

Number of minutes between 2 occurrences of the event. (2880 = 2 days, 1440 = 1 day, etc)

#### <span id="length">length</span>

Number of minutes the event will last after the start of the occurrence. (2880 = 2 days, 1440 = 1 day, etc)

This value must be lower than occurrence one or the event will never stop.

#### <span id="description">description</span>

String containing the name of the event displayed in console each time it starts or stops.

#### <span id="world_event">world_event</span>

*This field has no description yet.*
