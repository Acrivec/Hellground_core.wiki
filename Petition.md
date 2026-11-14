# petition

## Contents

- [ownerguid](#ownerguid)
- [petitionguid](#petitionguid)
- [name](#name)
- [type](#type)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds information on all ongoing petitions for a guild or for an arena team.

| Field                         | Type             | Null | Key | Default | Extra |
|-------------------------------|------------------|------|-----|---------|-------|
| [ownerguid](#ownerguid)       | int(10) unsigned | PRI  | NO  |         |       |
| [petitionguid](#petitionguid) | int(10) unsigned |      | YES | 0       |       |
| [name](#name)                 | varchar(255)     |      | NO  |         |       |
| [type](#type)                 | int(10) unsigned | PRI  | NO  | 0       |       |

\`petition\` table rev. 7933

#### <span id="ownerguid">ownerguid</span>

The petition's owner's GUID. See [characters.guid](Characters#guid "Characters")

#### <span id="petitionguid">petitionguid</span>

The GUID of the petition item. See [item_instance.guid](Item_instance#guid "Item instance")

#### <span id="name">name</span>

The name of the guild or arena team that the player is trying to ask for petitions for.

#### <span id="type">type</span>

The type of the petition.

| ID  | Type               |
|-----|--------------------|
| 2   | 2vs2 Arena charter |
| 3   | 3vs3 Arena charter |
| 5   | 5vs5 Arena charter |
| 9   | Guild charter      |
