# game_event_battleground_holiday

## Contents

- [event](#event)
- [bgflag](#bgflag)

[← Back to World database](Category_World_database "Category:World database")

This table is used to add a holiday to a battleground, for things like extra reputation / honor.

| Field             | Type             | Null | Key | Default | Extra |
|-------------------|------------------|------|-----|---------|-------|
| [event](#event)   | int(10) unsigned | PRI  | NO  |         |       |
| [bgflag](#bgflag) | int(10) unsigned |      | NO  | 0       |       |

\`game_event_battleground_holiday\` table rev. 7933

#### <span id="event">event</span>

This is [ID](Game_event#entry "Game event") of the [game_event](Game_event "Game event") that was setup to add the holiday.

#### <span id="bgflag">bgflag</span>

This is a bitmask field that decides which battle grounds are affected for this given holiday.

| bit | Battleground       |
|-----|--------------------|
| 1   | Alterac Valley     |
| 4   | Warsong Gulch      |
| 8   | Arathi Basin       |
| 16  | Nagrand Arena      |
| 32  | Blade's Edge Arena |
| 64  | All Arena          |
| 128 | Eye of the Storm   |
| 256 | Ruins of Lordaeron |
