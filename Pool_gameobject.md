# pool_gameobject

## Contents

- [guid](#guid)
- [pool_entry](#pool_entry)
- [chance](#chance)
- [description](#description)

[← Back to World database](Category_World_database "Category:World database")

This table contains gameobjects that are tied to a specific pool. This table can only contain gameobjects that have a [type](Gameobject#type "Gameobject") of GAMEOBJECT_TYPE_CHEST, GAMEOBJECT_TYPE_GOOBER, GAMEOBJECT_TYPE_FISHINGHOLE.

| Field                       | Type                  | Null | Key | Default | Extra |
|-----------------------------|-----------------------|------|-----|---------|-------|
| [guid](#guid)               | int(10) unsigned      | PRI  | NO  | 0       |       |
| [pool_entry](#pool_entry)   | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [chance](#chance)           | float unsigned        |      | NO  | 0       |       |
| [description](#description) | varchar(255)          |      | YES |         |       |

\`pool_gameobject\` table rev. 7933

#### <span id="guid">guid</span>

Gameobject's [guid](Gameobject#guid "Gameobject").

#### <span id="pool_entry">pool_entry</span>

The [pool](Pool_template#entry "Pool template") that this gameobject is in. Refers to [pool_template](Pool_template#pool_template "Pool template") [entry](Pool_template#entry "Pool template").

#### <span id="chance">chance</span>

The explicit percentage chance that this gameobject will be spawned.

If the pool spawns just one gameobject ([max_limit](Pool_template#max_limit "Pool template") = 1 in the respective [pool_template](Pool_template#pool_template "Pool template")), the core selects the gameobject to be spawned in a two-step process: First, only the explicitly-chanced (chance \> 0) gameobjects of the pool are rolled. If this roll does not produce any gameobject, all the gameobjects without explicit chance (chance = 0) are rolled with equal chance. If the pool spawns more than one gameobject, the chance is ignored and all the gameobjects in the pool are rolled in one step with equal chance.

In case the pool spawns just one gameobject and all the gameobjects have a nonzero chance, the sum of the chances for all the gameobjects must equal to 100, otherwise the pool won't be spawned.

#### <span id="description">description</span>

This field usually names the game object corresponding to the [guid](Pool_gameobject#guid "Pool gameobject") and mentions which spawn point it is. Example: Spawn Point 4 - Tin Vein
