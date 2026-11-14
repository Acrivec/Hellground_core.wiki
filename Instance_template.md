# instance_template

## Contents

- [map](#map)
- [parent](#parent)
- [maxPlayers](#maxPlayers)
- [reset_delay](#reset_delay)
- [startLocX](#startLocX)
- [startLocY](#startLocY)
- [startLocZ](#startLocZ)
- [startLocO](#startLocO)
- [script](#script)

[← Back to World database](Category_World_database "Category:World database")

This table has all the templates for every instance. When a group enters an instance, a new copy of that instance is made from the values in these fields.

| Field                       | Type                 | Null | Key | Default | Extra |
|-----------------------------|----------------------|------|-----|---------|-------|
| [map](#map)                 | smallint(5) unsigned | PRI  | NO  |         |       |
| [parent](#parent)           | int(10) unsigned     |      | NO  |         |       |
| [maxPlayers](#maxPlayers)   | tinyint(3) unsigned  |      | NO  | 0       |       |
| [reset_delay](#reset_delay) | int(10) unsigned     |      | NO  | 0       |       |
| [access_id](#access_id)     | bigint(20) unsigned  |      | NO  | 0       |       |
| [startLocX](#startLocX)     | float                |      | YES |         |       |
| [startLocY](#startLocY)     | float                |      | YES |         |       |
| [startLocZ](#startLocZ)     | float                |      | YES |         |       |
| [startLocO](#startLocO)     | float                |      | YES |         |       |
| [script](#script)           | varchar(128)         |      | NO  |         |       |

\`instance_template\` table rev. 7933

#### <span id="map">map</span>

The map ID of the instance. See [Map.dbc](Map "Map.dbc")

#### <span id="parent">parent</span>

If the instance is a subinstance of another instance, this field has the parent instance's map ID.

#### <span id="maxPlayers">maxPlayers</span>

The maximum number of players that can enter as a group/raid in the instance.

#### <span id="reset_delay">reset_delay</span>

The number of days between each global reset for the map. If zero, the value is taken from DBC files. The resulting value is multiplied by the Rate.InstanceResetTime config.

#### <span id="startLocX">startLocX</span>

Defines the starting X location where players will be ported (if different from default).

#### <span id="startLocY">startLocY</span>

Defines the starting Y location where players will be ported (if different from default).

#### <span id="startLocZ">startLocZ</span>

Defines the starting Z location where players will be ported (if different from default).

#### <span id="startLocO">startLocO</span>

Defines the starting orientation that players will face. (if different from default).

#### <span id="script">script</span>

The name of the instance script that the instance will use and apply (if any).
