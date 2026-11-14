# waypoint_data

## Contents

- [id](#id)
- [point](#point)
- [position](#position)
- [delay](#delay)
- [move_type](#move_type)
- [action](#action)
- [action_chance](#action_chance)
- [wpguid](#wpguid)

[← Back to World database](Category_World_database "Category:World database")

| Field                           | Type                  | Null | Key | Default | Extra |
|---------------------------------|-----------------------|------|-----|---------|-------|
| [id](#id)                       | int(10) unsigned      | PRI  | NO  | 0       |       |
| [point](#point)                 | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [position_x](#position)         | float                 |      | NO  | 0       |       |
| [position_y](#position)         | float                 |      | NO  | 0       |       |
| [position_z](#position)         | float                 |      | NO  | 0       |       |
| [delay](#delay)                 | int(10) unsigned      |      | NO  | 0       |       |
| [move_type](#move_type)         | tinyint(1)            |      | NO  | 0       |       |
| [action](#action)               | int(11)               |      | NO  | 0       |       |
| [action_chance](#action_chance) | smallint(3)           |      | NO  | 100     |       |
| [wpguid](#wpguid)               | int(11)               |      | NO  | 0       |       |

\`waypoint_data\` table rev. 7933

### <span id="id">id</span>

ID of the path.

### <span id="point">point</span>

ID of point of path.

### <span id="position">position</span>

X, Y and Z coordinates of destination.

### <span id="delay">delay</span>

Time (in ms) between each point.

### <span id="move_type">move_type</span>

0 - walk 1 - run

### <span id="action">action</span>

ID of action in [waypoint_scripts](Waypoint_scripts "Waypoint scripts") to be performed.

### <span id="action_chance">action_chance</span>

Action chance in percents (0-100%)

### <span id="wpguid">wpguid</span>

GUID of the creature.
