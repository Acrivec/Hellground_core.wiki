# creature_formations

## Contents

- [leaderGUID](#leaderGUID)
- [memberGUID](#memberGUID)
- [dist](#dist)
- [angle](#angle)
- [groupAI](#groupAI)

[← Back to World database](Category_World_database "Category:World database")

This table allows to group mobs. Members of group will follow others, and attack their targets.

| Field                     | Type             | Null | Key | Default | Extra |
|---------------------------|------------------|------|-----|---------|-------|
| [leaderGUID](#leaderGUID) | int(11) unsigned |      | NO  | 0       |       |
| [memberGUID](#memberGUID) | int(11) unsigned | PRI  | NO  | 0       |       |
| [dist](#dist)             | float unsigned   |      | NO  |         |       |
| [angle](#angle)           | float unsigned   |      | NO  |         |       |
| [groupAI](#groupAI)       | int(11) unsigned |      | NO  |         |       |

\`creature_formations\` table rev. 7933

### <span id="leaderGUID">leaderGUID</span>

GUID of group leader

### <span id="memberGUID">memberGUID</span>

GUID of group member

### <span id="dist">dist</span>

Maximum distance between group leader and member

### <span id="angle">angle</span>

Angle between leader and member

           180
            |
    270 - leader - 90
            |
            0
           360

### <span id="groupAI">groupAI</span>

Sets group member behaviours, values are:

|     |                                                              |
|-----|--------------------------------------------------------------|
| 0   | If any creature from group is attacked, members won't assist |
| 1   | Group member will assist only their leader if attacked.      |
| 2   | Group members will assist all group members                  |

Value
