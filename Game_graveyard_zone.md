# game_graveyard_zone

## Contents

- [id](#id)
- [ghost_zone](#ghost_zone)
- [faction](#faction)

[← Back to World database](Category_World_database "Category:World database")

Contains informations about zones connected to world's graveyards.

This table set if character die in zone ghost_zone and graveyard with id accept his team (HORDE or ALIANCE or both) and this is nearest graveyard then character's ghost will be teleported to graveyard id.

For a list of all existing graveyard zones and their respective IDs, check out [WorldSafeLocs.dbc](WorldSafeLocs "WorldSafeLocs.dbc")

| Field                     | Type                  | Null | Key | Default | Extra |
|---------------------------|-----------------------|------|-----|---------|-------|
| [id](#id)                 | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [ghost_zone](#ghost_zone) | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [faction](#faction)       | smallint(5) unsigned  |      | NO  | 0       |       |

\`game_graveyard_zone\` table rev. 7933

#### <span id="id">id</span>

Graveyard's ID. See [WorldSafeLocs.dbc](WorldSafeLocs "WorldSafeLocs.dbc")

#### <span id="ghost_zone">ghost_zone</span>

Zone's Id of ghost position before teleportation to graveyard. See [AreaTable.dbc](AreaTable "AreaTable.dbc")

#### <span id="faction">faction</span>

Graveyard's team.

|     |                             |
|-----|-----------------------------|
| 0   | Any team's accepted         |
| 469 | ALLIANCE team accepted only |
| 67  | HORDE team accepted only    |

Team
