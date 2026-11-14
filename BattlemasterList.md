# BattlemasterList.dbc

## Contents

- [Structure](#Structure)
- [Content](#Content)

[← Back to DBC file list](Category_DBC_files "Category:DBC files")

This dbc contains a list of Battlemasters for the PvP zones..

#### <span id="Structure"> Structure </span>

Structure as of patch 2.4.3.

| Field No | Name            | Type    | Comment                                  |
|----------|-----------------|---------|------------------------------------------|
| 1        | ID              | Int     | Unique ID                                |
| 2        | Instance Map ID | Int     | Reference to Map.dbc ID for Battleground |
| 3        | Instance Map ID | Int     |                                          |
| 4        | Instance Map ID | Int     |                                          |
| 10       | Type            | Int     | Type of Instance - 3=BG,4=Arena          |
| 11       | MinLevel        | Int     | Minimum player level                     |
| 12       | MaxLevel        | Int     | Maximum player level                     |
| 13       | Players         | Int     | Player limit                             |
| 14       | LevelBand       | Int     | Level band size                          |
| 15       | JoinAsGroup     | Boolean | Possibly allow join as group if = 1      |
| 16       | Name            | String  | PvP Instance Name                        |

  

#### <span id="Content"> Content </span>

| ID  | InstMapID | InstMapID | InstMapID | Type | MinLevel | MaxLevel | Players | LevelBand | Group | Name               |
|-----|-----------|-----------|-----------|------|----------|----------|---------|-----------|-------|--------------------|
| 1   | 30        | 0         | 0         | 3    | 51       | 70       | 40      | 10        | 1     | Alterac Valley     |
| 2   | 489       | 0         | 0         | 3    | 10       | 70       | 10      | 10        | 1     | Warsong Gulch      |
| 3   | 529       | 0         | 0         | 3    | 20       | 70       | 15      | 10        | 1     | Arathi Basin       |
| 4   | 559       | 0         | 0         | 4    | 10       | 70       | 5       | 5         | 1     | Nagrand Arena      |
| 5   | 562       | 0         | 0         | 4    | 10       | 70       | 5       | 5         | 1     | Blade's Edge Arena |
| 6   | 559       | 562       | 572       | 4    | 10       | 70       | 5       | 5         | 1     | All Arenas         |
| 7   | 566       | 0         | 0         | 3    | 61       | 70       | 15      | 9         | 1     | Eye of the Storm   |
| 8   | 572       | 0         | 0         | 4    | 10       | 70       | 5       | 5         | 1     | Ruins of Lordaeron |
