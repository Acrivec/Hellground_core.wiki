# game_tele

## Contents

- [id](#id)
- [position_x](#position_x)
- [position_y](#position_y)
- [position_z](#position_z)
- [orientation](#orientation)
- [map](#map)
- [name](#name)

[← Back to World database](Category_World_database "Category:World database")

This table contains a list of teleport locations that can be used with the .tele command in-game. Entries in this table can be added/deleted manually or with the .addtele/.deltele commands.

| Field                       | Type                  | Null | Key | Default | Extra          |
|-----------------------------|-----------------------|------|-----|---------|----------------|
| [id](#id)                   | mediumint(8) unsigned | PRI  | NO  |         | auto_increment |
| [position_x](#position_x)   | float                 |      | NO  | 0       |                |
| [position_y](#position_y)   | float                 |      | NO  | 0       |                |
| [position_z](#position_z)   | float                 |      | NO  | 0       |                |
| [orientation](#orientation) | float                 |      | NO  | 0       |                |
| [map](#map)                 | smallint(5) unsigned  |      | NO  | 0       |                |
| [name](#name)               | varchar(100)          |      | NO  |         |                |

\`game_tele\` table rev. 7933

#### <span id="id">id</span>

The ID of the teleport location. This number is unique to every location added.

#### <span id="position_x">position_x</span>

The X position where the location exists.

#### <span id="position_y">position_y</span>

The Y position where the location exists.

#### <span id="position_z">position_z</span>

The Z position where the location exists.

#### <span id="orientation">orientation</span>

The orientation to face after teleport. (North = 0, South = 3.14159)

#### <span id="map">map</span>

The map ID of the location. See [Map.dbc](Map "Map.dbc")

#### <span id="name">name</span>

The name given to the location. The name must not have a space as this will be read in from the .tele command.
