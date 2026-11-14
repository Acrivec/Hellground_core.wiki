# Creature respawn

**The \`creature_respawn\` table**

This table holds the respawn time when creatures should be respawned in the world. In case of a server crash, this table holds the respawn data so that the creatures don't respawn immediately on server restart. How often the respawn time is saved for creatures can be controlled in mangosd.conf at SaveRespawnTimeImmediately.

*Schema Last Modified: TC1-1828 - Schema Verified: Rev 665*

  
**Structure**

|                             |                       |          |         |             |           |
|-----------------------------|-----------------------|----------|---------|-------------|-----------|
| **Field**                   | **Type**              | **Null** | **Key** | **Default** | **Extra** |
| [guid](#guid)               | int(10) unsigned      | NO       | PRI     | 0           |           |
| [respawntime](#respawntime) | bigint(20)            | NO       |         | 0           |           |
| [instance](#instance)       | mediumint(8) unsigned | NO       | PRI     | 0           |           |

  
**Description of the fields**

#### <span id="guid">guid</span>

The GUID of the creature. See [creature.guid](Creature#guid "Creature")

#### <span id="respawntime">respawntime</span>

The time when the creature should be respawned in Unix time.

#### <span id="instance">instance</span>

If the creature was killed in an instance, this field holds the instance ID where this creature should be respawned. Each instance is different depending on the group so this field is vital in keeping track of which creatures should be respawned for which players at what time.
