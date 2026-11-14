# pool_creature

## Contents

- [guid](#guid)
- [pool_entry](#pool_entry)
- [chance](#chance)
- [description](#description)

[← Back to World database](Category_World_database "Category:World database")

This table contains a list of creatures that are tied to a specific pool.

| Field                       | Type                  | Null | Key | Default | Extra |
|-----------------------------|-----------------------|------|-----|---------|-------|
| [guid](#guid)               | int(10) unsigned      | PRI  | NO  | 0       |       |
| [pool_entry](#pool_entry)   | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [chance](#chance)           | float unsigned        |      | NO  | 0       |       |
| [description](#description) | varchar(255)          |      | YES |         |       |

\`pool_creature\` table rev. 7933

#### <span id="guid">guid</span>

Creature's [guid](Creature#guid "Creature").

#### <span id="pool_entry">pool_entry</span>

The [pool](Pool_template#entry "Pool template") that this creature is in. Refers to [pool_template](Pool_template#pool_template "Pool template") [entry](Pool_template#entry "Pool template").

#### <span id="chance">chance</span>

The explicit percentage chance that this creature will be spawned.

If the pool spawns just one creature ([max_limit](Pool_template#max_limit "Pool template") = 1 in the respective [pool_template](Pool_template#pool_template "Pool template")), the core selects the creature to be spawned in a two-step process: First, only the explicitly-chanced (chance \> 0) creatures of the pool are rolled. If this roll does not produce any creature, all the creatures without explicit chance (chance = 0) are rolled with equal chance. If the pool spawns more than one creature, the chance is ignored and all the creatures in the pool are rolled in one step with equal chance.

In case the pool spawns just one creature and all the creatures have a nonzero chance, the sum of the chances for all the creatures must equal to 100, otherwise the pool won't be spawned.

#### <span id="description">description</span>

This field usually names the creature corresponding to the [guid](Pool_creature#guid "Pool creature") and mentions which spawn point it is. Example: Snarlflare (14272) - Spawn 1
