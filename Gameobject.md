# gameobject

## Contents

- [guid](#guid)
- [id](#id)
- [map](#map)
- [spawnMask](#spawnMask)
- [position_x](#position_x)
- [position_y](#position_y)
- [position_z](#position_z)
- [orientation](#orientation)
- [rotation0](#rotation0)
- [rotation1](#rotation1)
- [rotation2](#rotation2)
- [rotation3](#rotation3)
- [spawntimesecs](#spawntimesecs)
- [animprogress](#animprogress)
- [state](#state)

[← Back to World database](Category_World_database "Category:World database")

This table holds the individual object data on each spawned game object in the world. This data along with the object's template data is read and used to instantiate the objects in the world.

| Field                           | Type                  | Null | Key | Default | Extra          |
|---------------------------------|-----------------------|------|-----|---------|----------------|
| [guid](#guid)                   | int(10) unsigned      | PRI  | NO  |         | auto_increment |
| [id](#id)                       | mediumint(8) unsigned |      | NO  | 0       |                |
| [map](#map)                     | smallint(5) unsigned  |      | NO  | 0       |                |
| [spawnMask](#spawnMask)         | tinyint(3) unsigned   |      | NO  | 1       |                |
| [position_x](#position_x)       | float                 |      | NO  | 0       |                |
| [position_y](#position_y)       | float                 |      | NO  | 0       |                |
| [position_z](#position_z)       | float                 |      | NO  | 0       |                |
| [orientation](#orientation)     | float                 |      | NO  | 0       |                |
| [rotation0](#rotation0)         | float                 |      | NO  | 0       |                |
| [rotation1](#rotation1)         | float                 |      | NO  | 0       |                |
| [rotation2](#rotation2)         | float                 |      | NO  | 0       |                |
| [rotation3](#rotation3)         | float                 |      | NO  | 0       |                |
| [spawntimesecs](#spawntimesecs) | int(11)               |      | NO  | 0       |                |
| [animprogress](#animprogress)   | tinyint(3) unsigned   |      | NO  | 0       |                |
| [state](#state)                 | tinyint(3) unsigned   |      | NO  | 0       |                |

\`gameobject\` table rev. 7933

#### <span id="guid">guid</span>

The global unique identifier for the game object. This field must be unique among all game objects.

#### <span id="id">id</span>

The template ID of the gameobject. See [gameobject_template.entry](Gameobject_template#entry "Gameobject template")

#### <span id="map">map</span>

The map ID where this object is spawned. See [Map.dbc](Map "Map.dbc")

#### <span id="spawnMask">spawnMask</span>

Controls under which difficulties the object is spawned.

| Value | Comment                                                                       |
|-------|-------------------------------------------------------------------------------|
| 0     | Not spawned                                                                   |
| 1     | Spawned only in normal versions of maps (includes maps without a heroic mode) |
| 2     | Spawned only in heroic versions of maps                                       |
| 3     | Spawned in all versions of maps                                               |

#### <span id="position_x">position_x</span>

The X position.

#### <span id="position_y">position_y</span>

The Y position.

#### <span id="position_z">position_z</span>

The Z position.

#### <span id="orientation">orientation</span>

The orientation. (North = 0, South = 3.14159)

#### <span id="rotation0">rotation0</span>

*This field has no description yet.*

#### <span id="rotation1">rotation1</span>

*This field has no description yet.*

#### <span id="rotation2">rotation2</span>

*This field has no description yet.*

#### <span id="rotation3">rotation3</span>

*This field has no description yet.*

#### <span id="spawntimesecs">spawntimesecs</span>

Time in seconds for this object to respawn.

Using a negative value will result in the object starting out by being "despawned" until a script will spawn it. It will then despawn after the amount of time specified here has passed.

#### <span id="animprogress">animprogress</span>

Not really known what this is used for at this time. However, always set it to 100 for chests.

#### <span id="state">state</span>

Only for chests.

- 1 = closed
- 0 = open
