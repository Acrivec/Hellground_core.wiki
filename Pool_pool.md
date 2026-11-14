# pool_pool

## Contents

- [pool_id](#pool_id)
- [mother_pool](#mother_pool)
- [chance](#chance)
- [description](#description)

[← Back to World database](Category_World_database "Category:World database")

This is the pool of pools table. You can create a pool with a chance of a range of pools in that pool being activated.

| Field                       | Type                  | Null | Key | Default | Extra |
|-----------------------------|-----------------------|------|-----|---------|-------|
| [pool_id](#pool_id)         | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [mother_pool](#mother_pool) | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [chance](#chance)           | float                 |      | NO  | 0       |       |
| [description](#description) | varchar(255)          |      | YES |         |       |

\`pool_pool\` table rev. 7933

#### <span id="pool_id">pool_id</span>

The [ID](Pool_template#entry "Pool template") of the [pool_template](Pool_template "Pool template") that you want to include in this "pool of pools" as a child pool.

#### <span id="mother_pool">mother_pool</span>

The [ID](Pool_template#entry "Pool template") of the [pool_template](Pool_template "Pool template") that defines this "pool of pools".

#### <span id="chance">chance</span>

The explicit percentage chance that this child pool will be spawned.

If the mother pool spawns just one child pool ([max_limit](Pool_template#max_limit "Pool template") = 1 in the respective mother pool's [pool_template](Pool_template "Pool template")), the core selects the child pool to be spawned in a two-step process: First, only the explicitly-chanced (chance \> 0) child pools of the mother pool are rolled. If this roll does not produce any child pool, all the child pools without explicit chance (chance = 0) are rolled with equal chance. If the mother pool spawns more than one child pool, the chance is ignored and all the child pools in the mother pool are rolled in one step with equal chance.

In case the mother pool spawns just one child pool and all the child pools have a nonzero chance, the sum of the chances for all the child pools must equal to 100, otherwise the mother pool won't function correctly.

#### <span id="description">description</span>

A text field to describe what this pool of pools is for.
