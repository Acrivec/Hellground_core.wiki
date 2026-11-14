# playercreateinfo

## Contents

- [race](#race)
- [class](#class)
- [map](#map)
- [zone](#zone)
- [position_x](#position_x)
- [position_y](#position_y)
- [position_z](#position_z)

[← Back to World database](Category_World_database "Category:World database")

This table holds the start positions of each class-race combinations for all newly created characters.

| Field                     | Type                  | Null | Key | Default | Extra |
|---------------------------|-----------------------|------|-----|---------|-------|
| [race](#race)             | tinyint(3) unsigned   | PRI  | NO  | 0       |       |
| [class](#class)           | tinyint(3) unsigned   | PRI  | NO  | 0       |       |
| [map](#map)               | smallint(5) unsigned  |      | NO  | 0       |       |
| [zone](#zone)             | mediumint(8) unsigned |      | NO  | 0       |       |
| [position_x](#position_x) | float                 |      | NO  | 0       |       |
| [position_y](#position_y) | float                 |      | NO  | 0       |       |
| [position_z](#position_z) | float                 |      | NO  | 0       |       |

\`playercreateinfo\` table rev. 7933

#### <span id="race">race</span>

The character's race.

| Value | ID  | Name      |
|-------|-----|-----------|
| 1     | 1   | Human     |
| 2     | 2   | Orc       |
| 4     | 3   | Dwarf     |
| 8     | 4   | Night Elf |
| 16    | 5   | Undead    |
| 32    | 6   | Tauren    |
| 64    | 7   | Gnome     |
| 128   | 8   | Troll     |
| 512   | 10  | Blood Elf |
| 1024  | 11  | Draenei   |

#### <span id="class">class</span>

The character's class.

| Value | ID  | Name    |
|-------|-----|---------|
| 1     | 1   | Warrior |
| 2     | 2   | Paladin |
| 4     | 3   | Hunter  |
| 8     | 4   | Rogue   |
| 16    | 5   | Priest  |
| 64    | 7   | Shaman  |
| 128   | 8   | Mage    |
| 256   | 9   | Warlock |
| 1024  | 11  | Druid   |

#### <span id="map">map</span>

The map ID. See [Map.dbc](Map "Map.dbc")

#### <span id="zone">zone</span>

The zone ID. See [AreaTable.dbc](AreaTable "AreaTable.dbc")

#### <span id="position_x">position_x</span>

The X position.

#### <span id="position_y">position_y</span>

The Y position.

#### <span id="position_z">position_z</span>

The Z position.
