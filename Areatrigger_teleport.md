# areatrigger_teleport

## Contents

- [id](#id)
- [name](#name)
- [access_id](#access_id)
- [target_map](#target_map)
- [target_position_x](#target_position_x)
- [target_position_y](#target_position_y)
- [target_position_z](#target_position_z)
- [target_orientation](#target_orientation)

[← Back to World database](Category_World_database "Category:World database")

Contains all the teleport triggers definition. This table is used to complete .dbc file information.

| Field                                     | Type                  | Null | Key | Default | Extra |
|-------------------------------------------|-----------------------|------|-----|---------|-------|
| [id](#id)                                 | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [name](#name)                             | text                  |      | YES |         |       |
| [access_id](#access_id)                   | bigint(20) unsigned   |      | NO  | 0       |       |
| [target_map](#target_map)                 | smallint(5) unsigned  |      | NO  | 0       |       |
| [target_position_x](#target_position_x)   | float                 |      | NO  | 0       |       |
| [target_position_y](#target_position_y)   | float                 |      | NO  | 0       |       |
| [target_position_z](#target_position_z)   | float                 |      | NO  | 0       |       |
| [target_orientation](#target_orientation) | float                 |      | NO  | 0       |       |

\`areatrigger_teleport\` table rev. 7933

#### <span id="id">id</span>

This is the trigger identifier, it must match with the one from [AreaTrigger.dbc](AreaTrigger "AreaTrigger.dbc")

#### <span id="name">name</span>

Name of the trigger. This can be an arbitrary name, and is for descriptive purposes only.

#### <span id="access_id">access_id</span>

#### <span id="target_map">target_map</span>

Target map of the trigger (See [Map.dbc](Map "Map.dbc"))

#### <span id="target_position_x">target_position_x</span>

X coordinate for the target destination of the trigger

#### <span id="target_position_y">target_position_y</span>

Y coordinate for the target destination of the trigger

#### <span id="target_position_z">target_position_z</span>

Z coordinate for the target destination of the trigger

#### <span id="target_orientation">target_orientation</span>

Orientation the player will get when appearing at this location
