# petition_sign

## Contents

- [ownerguid](#ownerguid)
- [petitionguid](#petitionguid)
- [playerguid](#playerguid)
- [player_account](#player_account)
- [type](#type)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds information on all the signatures of a petition for either a guild or an arena team.

| Field                             | Type             | Null | Key | Default | Extra |
|-----------------------------------|------------------|------|-----|---------|-------|
| [ownerguid](#ownerguid)           | int(10) unsigned |      | NO  |         |       |
| [petitionguid](#petitionguid)     | int(11) unsigned | PRI  | NO  | 0       |       |
| [playerguid](#playerguid)         | int(11) unsigned | PRI  | NO  | 0       |       |
| [player_account](#player_account) | int(11) unsigned |      | NO  | 0       |       |
| [type](#type)                     | int(10) unsigned |      | NO  | 0       |       |

\`petition_sign\` table rev. 7933

#### <span id="ownerguid">ownerguid</span>

The GUID of the owner that is trying to make the guild/arena team. See [characters.guid](Characters#guid "Characters")

#### <span id="petitionguid">petitionguid</span>

The GUID of the charter item. See [item_template.guid](Item_template#guid "Item template")

#### <span id="playerguid">playerguid</span>

The GUID of the player that has signed the charter. See [characters.guid](Characters#guid "Characters")

#### <span id="player_account">player_account</span>

The account ID of the player that has signed the charter. No two players can sign the same charter from the same account.

#### <span id="type">type</span>

The type of the petition.

| ID  | Type               |
|-----|--------------------|
| 2   | 2vs2 Arena charter |
| 3   | 3vs3 Arena charter |
| 5   | 5vs5 Arena charter |
| 9   | Guild charter      |
