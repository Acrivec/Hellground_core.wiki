# pool_template

## Contents

- [entry](#entry)
- [max_limit](#max_limit)
- [description](#description)

[← Back to World database](Category_World_database "Category:World database")

Each unique pool is defined in this table.

| Field                       | Type                  | Null | Key | Default | Extra |
|-----------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)             | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [max_limit](#max_limit)     | int(10) unsigned      |      | NO  | 0       |       |
| [description](#description) | varchar(255)          |      | YES |         |       |

\`pool_template\` table rev. 7933

#### <span id="entry">entry</span>

The pool ID. This is an arbitrary number that is only used to link the gameobjects and creatures in this pool.

#### <span id="max_limit">max_limit</span>

This is the maximum number of objects that should be spawned in this pool.

#### <span id="description">description</span>

Field describes the basic information about what the pool refers to. Example: Snarlflare (14272)
