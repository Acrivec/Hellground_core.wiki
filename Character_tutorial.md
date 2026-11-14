# character_tutorial

## Contents

- [guid](#guid)
- [tut0-7](#tut0-7)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table is used to store the tutorial state of all the characters.

| Field               | Type                | Null | Key | Default | Extra          |
|---------------------|---------------------|------|-----|---------|----------------|
| [account](#account) | bigint(20) unsigned | PRI  | NO  |         | auto_increment |
| [realmid](#realmid) | int(11) unsigned    | PRI  | NO  | 0       |                |
| [tut0](#tut0)       | int(11) unsigned    |      | NO  | 0       |                |
| [tut1](#tut1)       | int(11) unsigned    |      | NO  | 0       |                |
| [tut2](#tut2)       | int(11) unsigned    |      | NO  | 0       |                |
| [tut3](#tut3)       | int(11) unsigned    |      | NO  | 0       |                |
| [tut4](#tut4)       | int(11) unsigned    |      | NO  | 0       |                |
| [tut5](#tut5)       | int(11) unsigned    |      | NO  | 0       |                |
| [tut6](#tut6)       | int(11) unsigned    |      | NO  | 0       |                |
| [tut7](#tut7)       | int(11) unsigned    |      | NO  | 0       |                |

\`character_tutorial\` table rev. 7933

#### <span id="guid">guid</span>

Guid of the player. See [characters.guid](Characters#guid "Characters").

#### <span id="tut0-7">tut0-7</span>

These values 32bits flags. So 8 x 32bits values makes 256 bits available to store 256 tutorial messages status.

Each bit means:

      0  -  Not yet shown
      1  -  Shown

This is used to diplay only tutorial messages the character did not see before.

Unselecting the "Show tutorial" option in game, makes all bits to be set, so all tutX columns will contain then 11111111111111111111111111111111 binary = 4294967295 in decimal after this option is changed.
