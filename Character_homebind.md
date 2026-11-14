# character_homebind

## Contents

- [guid](#guid)
- [map](#map)
- [zone](#zone)
- [position_x](#position_x)
- [position_y](#position_y)
- [position_z](#position_z)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Contains information on the location where characters get teleported when they use for example the soul stone or the .start command.

| Field                     | Type             | Null | Key | Default | Extra |
|---------------------------|------------------|------|-----|---------|-------|
| [guid](#guid)             | int(11) unsigned | PRI  | NO  | 0       |       |
| [map](#map)               | int(11) unsigned |      | NO  | 0       |       |
| [zone](#zone)             | int(11) unsigned |      | NO  | 0       |       |
| [position_x](#position_x) | float            |      | NO  | 0       |       |
| [position_y](#position_y) | float            |      | NO  | 0       |       |
| [position_z](#position_z) | float            |      | NO  | 0       |       |

\`character_homebind\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the character. See [characters.guid](Characters#guid "Characters")

#### <span id="map">map</span>

The map ID where the character gets teleported to. See [Map.dbc](Map "Map.dbc") column 1

#### <span id="zone">zone</span>

The zone ID where the character gets teleported to. See [WorldMapArea.dbc](WorldMapArea "WorldMapArea.dbc") column 1

#### <span id="position_x">position_x</span>

The x position where the character gets teleported to.

#### <span id="position_y">position_y</span>

The y position where the character gets teleported to.

#### <span id="position_z">position_z</span>

The z position where the character gets teleported to.
