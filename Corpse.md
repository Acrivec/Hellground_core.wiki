# corpse

## Contents

- [guid](#guid)
- [player](#player)
- [position_x](#position_x)
- [position_y](#position_y)
- [position_z](#position_z)
- [orientation](#orientation)
- [zone](#zone)
- [map](#map)
- [data](#data)
- [time](#time)
- [corpse_type](#corpse_type)
- [instance](#instance)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

| Field                       | Type                | Null | Key | Default | Extra |
|-----------------------------|---------------------|------|-----|---------|-------|
| [guid](#guid)               | int(11) unsigned    | PRI  | NO  | 0       |       |
| [player](#player)           | int(11) unsigned    |      | NO  | 0       |       |
| [position_x](#position_x)   | float               |      | NO  | 0       |       |
| [position_y](#position_y)   | float               |      | NO  | 0       |       |
| [position_z](#position_z)   | float               |      | NO  | 0       |       |
| [orientation](#orientation) | float               |      | NO  | 0       |       |
| [zone](#zone)               | int(11) unsigned    |      | NO  | 38      |       |
| [map](#map)                 | int(11) unsigned    |      | NO  | 0       |       |
| [data](#data)               | longtext            |      | YES |         |       |
| [time](#time)               | bigint(20) unsigned |      | NO  | 0       |       |
| [corpse_type](#corpse_type) | tinyint(3) unsigned | MUL  | NO  | 0       |       |
| [instance](#instance)       | int(11) unsigned    | MUL  | NO  | 0       |       |

\`corpse\` table rev. 7933

#### <span id="guid">guid</span>

Corpse GUID.

#### <span id="player">player</span>

Player GUID.

#### <span id="position_x">position_x</span>

X coordinate.

#### <span id="position_y">position_y</span>

Y coordinate.

#### <span id="position_z">position_z</span>

Z coordinate.

#### <span id="orientation">orientation</span>

Corpse orientation.

#### <span id="zone">zone</span>

Zone ID. See [AreaTable.dbc](AreaTable "AreaTable.dbc").

#### <span id="map">map</span>

Corpse map ID. See [Map.dbc](Map "Map.dbc").

#### <span id="data">data</span>

Object data string.

#### <span id="time">time</span>

Expiration time.

#### <span id="corpse_type">corpse_type</span>

Corpse type as defined in [*Corpse.h*](https://bitbucket.org/_hellground/hellground-core/src/default/src/game/Corpse.h).

#### <span id="instance">instance</span>

Instance ID.
