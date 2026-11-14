# creature_linked_respawn

## Contents

- [guid](#guid)
- [linkedGuid](#linkedGuid)

[← Back to World database](Category_World_database "Category:World database")

This table links trash mobs to bosses so that if you kill the boss, the trash do not respawn before the instance is reset.

| Field                     | Type             | Null | Key | Default | Extra |
|---------------------------|------------------|------|-----|---------|-------|
| [guid](#guid)             | int(10) unsigned | PRI  | NO  |         |       |
| [linkedGuid](#linkedGuid) | int(10) unsigned |      | NO  |         |       |

\`creature_linked_respawn\` table rev. 7933

#### <span id="guid">guid</span>

This is the guid of the creature you want to link.

#### <span id="linkedGuid">linkedGuid</span>

This is the guid of the boss that you want to link to.
