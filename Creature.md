# creature

## Contents

- [guid](#guid)
- [id](#id)
- [map](#map)
- [spawnMask](#spawnMask)
- [modelid](#modelid)
- [equipment_id](#equipment_id)
- [position_x](#position_x)
- [position_y](#position_y)
- [position_z](#position_z)
- [orientation](#orientation)
- [spawntimesecs](#spawntimesecs)
- [spawndist](#spawndist)
- [currentwaypoint](#currentwaypoint)
- [curhealth](#curhealth)
- [curmana](#curmana)
- [DeathState](#DeathState)
- [MovementType](#MovementType)

[← Back to World database](Category_World_database "Category:World database")

Contains individual creature spawn data. Spawn of a creature is an instance of the creature object in the world.

| Field                               | Type                  | Null | Key | Default | Extra          |
|-------------------------------------|-----------------------|------|-----|---------|----------------|
| [guid](#guid)                       | int(10) unsigned      | PRI  | NO  |         | auto_increment |
| [id](#id)                           | mediumint(8) unsigned | MUL  | NO  | 0       |                |
| [map](#map)                         | smallint(5) unsigned  | MUL  | NO  | 0       |                |
| [spawnMask](#spawnMask)             | tinyint(3) unsigned   |      | NO  | 1       |                |
| [modelid](#modelid)                 | mediumint(8) unsigned |      | NO  | 0       |                |
| [equipment_id](#equipment_id)       | mediumint(9)          |      | NO  | 0       |                |
| [position_x](#position_x)           | float                 |      | NO  | 0       |                |
| [position_y](#position_y)           | float                 |      | NO  | 0       |                |
| [position_z](#position_z)           | float                 |      | NO  | 0       |                |
| [orientation](#orientation)         | float                 |      | NO  | 0       |                |
| [spawntimesecs](#spawntimesecs)     | int(10) unsigned      |      | NO  | 120     |                |
| [spawndist](#spawndist)             | float                 |      | NO  | 5       |                |
| [currentwaypoint](#currentwaypoint) | mediumint(8) unsigned |      | NO  | 0       |                |
| [curhealth](#curhealth)             | int(10) unsigned      |      | NO  | 1       |                |
| [curmana](#curmana)                 | int(10) unsigned      |      | NO  | 0       |                |
| [DeathState](#DeathState)           | tinyint(3) unsigned   |      | NO  | 0       |                |
| [MovementType](#MovementType)       | tinyint(3) unsigned   |      | NO  | 0       |                |

\`creature\` table rev. 7933

#### <span id="guid">guid</span>

A unique identifier given to each creature to distinguish one creature from another. Two creatures can NOT have same GUID.

#### <span id="id">id</span>

The id of the template that is used when instantiating this creature. See [creature_template.entry](Creature_template#entry "Creature template")

#### <span id="map">map</span>

The Map ID of the position of the creature. See [Map.dbc](Map "Map.dbc")

#### <span id="spawnMask">spawnMask</span>

Controls under which difficulties the creature will be spawned.

| Value | Comment                                                                                    |
|-------|--------------------------------------------------------------------------------------------|
| 0     | Not spawned                                                                                |
| 1     | Spawned only in normal versions of maps (includes maps without aditional difficulty modes) |
| 2     | Spawned only in difficulty = 1 versions of maps (mostly heroic)                            |
| 4     | Spawned only in difficulty = 2 versions of maps                                            |
| 8     | Spawned only in difficulty = 3 versions of maps                                            |
| 15    | Spawned in all versions of maps                                                            |

#### <span id="modelid">modelid</span>

The model ID associated with this creature. Note that two creatures that use the same template can have different models. See [creature_model_info](Creature_model_info "Creature model info") for more information on model-specific characteristics.

#### <span id="equipment_id">equipment_id</span>

The ID of the equipment that the creature is using. See [creature_equip_template.entry](Creature_equip_template#entry "Creature equip template")

#### <span id="position_x">position_x</span>

The X position of the creature.

#### <span id="position_y">position_y</span>

The Y position of the creature.

#### <span id="position_z">position_z</span>

The Z position of the creature.

#### <span id="orientation">orientation</span>

The orientation of the creature. (North = 0.0; South = pi (3.14159))

#### <span id="spawntimesecs">spawntimesecs</span>

The respawn time of the creature in seconds.

#### <span id="spawndist">spawndist</span>

The maximum distance that the creature should spawn from its spawn point. Also controls how far away the creature can walk from its spawn point if its [MovementType](Creature#MovementType "Creature") = 1.

#### <span id="currentwaypoint">currentwaypoint</span>

The current waypoint number that the creature is on, if any.

#### <span id="curhealth">curhealth</span>

The current health that the creature has.

#### <span id="curmana">curmana</span>

The current mana that the creature has.

#### <span id="DeathState">DeathState</span>

The creature's death state. A boolean, 0 = Alive, 1 = Corpse lying dead around (no gossip possible when dead, if you need corpse-gossip use dynamicflags\|32)

#### <span id="MovementType">MovementType</span>

The movement type associated with this creature. Usually the same as [creature_template.MovementType](Creature_template#MovementType "Creature template") but can be different. See [creature_template.MovementType](Creature_template#MovementType "Creature template") for possible values.
