# skill_fishing_base_level

## Contents

- [entry](#entry)
- [skill](#skill)

[← Back to World database](Category_World_database "Category:World database")

This table controls the minimum skill level required in fishing to fish in a certain area.

| Field           | Type                  | Null | Key | Default | Extra |
|-----------------|-----------------------|------|-----|---------|-------|
| [entry](#entry) | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [skill](#skill) | smallint(6)           |      | NO  | 0       |       |

\`skill_fishing_base_level\` table rev. 7933

#### <span id="entry">entry</span>

The area ID (see [AreaTable.dbc](AreaTable "AreaTable.dbc")).

#### <span id="skill">skill</span>

The minimum skill points in fishing required to fish in the area.
