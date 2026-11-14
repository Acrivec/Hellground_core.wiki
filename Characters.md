# characters

## Contents

- [guid](#guid)
- [account](#account)
- [data](#data)
- [name](#name)
- [race](#race)
- [class](#class)
- [gender](#gender)
- [level](#level)
- [xp](#xp)
- [money](#money)
- [playerBytes](#playerBytes)
- [playerBytes2](#playerBytes2)
- [playerFlags](#playerFlags)
- [position_x](#position_x)
- [position_y](#position_y)
- [position_z](#position_z)
- [map](#map)
- [instance_id](#instance_id)
- [dungeon_difficulty](#dungeon_difficulty)
- [orientation](#orientation)
- [taximask](#taximask)
- [online](#online)
- [cinematic](#cinematic)
- [totaltime](#totaltime)
- [leveltime](#leveltime)
- [logout_time](#logout_time)
- [is_logout_resting](#is_logout_resting)
- [rest_bonus](#rest_bonus)
- [resettalents_cost](#resettalents_cost)
- [resettalents_time](#resettalents_time)
- [trans_x](#trans_x)
- [trans_y](#trans_y)
- [trans_z](#trans_z)
- [trans_o](#trans_o)
- [transguid](#transguid)
- [extra_flags](#extra_flags)
- [stable_slots](#stable_slots)
- [at_login](#at_login)
- [zone](#zone)
- [death_expire_time](#death_expire_time)
- [taxi_path](#taxi_path)
- [arena_pending_points](#arena_pending_points)
- [latency](#latency)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds vital static information for each character. This information loaded and used to create the player objects in-game.

| Field                                         | Type                | Null | Key | Default | Extra |
|-----------------------------------------------|---------------------|------|-----|---------|-------|
| [guid](#guid)                                 | int(11) unsigned    | PRI  | NO  | 0       |       |
| [account](#account)                           | int(11) unsigned    | MUL  | NO  | 0       |       |
| [data](#data)                                 | longtext            |      | YES |         |       |
| [name](#name)                                 | varchar(12)         | MUL  | NO  |         |       |
| [race](#race)                                 | tinyint(3) unsigned |      | NO  | 0       |       |
| [class](#class)                               | tinyint(3) unsigned |      | NO  | 0       |       |
| [gender](#gender)                             | tinyint(3) unsigned |      | NO  | 0       |       |
| [xp](#xp)                                     | int(10) unsigned    |      | NO  | 0       |       |
| [money](#money)                               | int(10) unsigned    |      | NO  | 0       |       |
| [playerBytes](#playerBytes)                   | int(10) unsigned    |      | NO  | 0       |       |
| [playerBytes2](#playerBytes2)                 | int(10) unsigned    |      | NO  | 0       |       |
| [playerFlags](#playerFlags)                   | int(10) unsigned    |      | NO  | 0       |       |
| [level](#level)                               | tinyint(3) unsigned |      | YES | 1       |       |
| [title](#title)                               | bigint(30) unsigned |      | YES |         |       |
| [position_x](#position_x)                     | float               |      | NO  | 0       |       |
| [position_y](#position_y)                     | float               |      | NO  | 0       |       |
| [position_z](#position_z)                     | float               |      | NO  | 0       |       |
| [map](#map)                                   | int(11) unsigned    |      | NO  | 0       |       |
| [instance_id](#instance_id)                   | int(11) unsigned    |      | NO  | 0       |       |
| [dungeon_difficulty](#dungeon_difficulty)     | tinyint(1) unsigned |      | NO  | 0       |       |
| [orientation](#orientation)                   | float               |      | NO  | 0       |       |
| [taximask](#taximask)                         | longtext            |      | YES |         |       |
| [online](#online)                             | tinyint(3) unsigned | MUL  | NO  | 0       |       |
| [cinematic](#cinematic)                       | tinyint(3) unsigned |      | NO  | 0       |       |
| [totaltime](#totaltime)                       | int(11) unsigned    |      | NO  | 0       |       |
| [leveltime](#leveltime)                       | int(11) unsigned    |      | NO  | 0       |       |
| [logout_time](#logout_time)                   | bigint(20) unsigned |      | NO  | 0       |       |
| [is_logout_resting](#is_logout_resting)       | tinyint(3) unsigned |      | NO  | 0       |       |
| [rest_bonus](#rest_bonus)                     | float               |      | NO  | 0       |       |
| [resettalents_cost](#resettalents_cost)       | int(11) unsigned    |      | NO  | 0       |       |
| [resettalents_time](#resettalents_time)       | bigint(20) unsigned |      | NO  | 0       |       |
| [trans_x](#trans_x)                           | float               |      | NO  | 0       |       |
| [trans_y](#trans_y)                           | float               |      | NO  | 0       |       |
| [trans_z](#trans_z)                           | float               |      | NO  | 0       |       |
| [trans_o](#trans_o)                           | float               |      | NO  | 0       |       |
| [transguid](#transguid)                       | bigint(20) unsigned |      | NO  | 0       |       |
| [extra_flags](#extra_flags)                   | int(11) unsigned    |      | NO  | 0       |       |
| [stable_slots](#stable_slots)                 | tinyint(1) unsigned |      | NO  | 0       |       |
| [at_login](#at_login)                         | int(11) unsigned    |      | NO  | 0       |       |
| [zone](#zone)                                 | int(11) unsigned    |      | NO  | 0       |       |
| [death_expire_time](#death_expire_time)       | bigint(20) unsigned |      | NO  | 0       |       |
| [taxi_path](#taxi_path)                       | text                |      | YES |         |       |
| [arena_pending_points](#arena_pending_points) | int(10) unsigned    |      | NO  | 0       |       |
| [latency](#latency)                           | int(11) unsigned    |      | NO  | 0       |       |
| [grantableLevels](#grantableLevels)           | tinyint(3) unsigned |      | NO  | 0       |       |
| [changeRaceTo](#changeRaceTo)                 | tinyint(4)          |      | YES | 0       |       |

\`characters\` table rev. 7933

#### <span id="guid">guid</span>

The character global unique identifier. This number must be unique and is the best way to identify separate characters.

#### <span id="account">account</span>

The account ID in which this character resides. See [account.id](Account#id "Account") in the realm database.

#### <span id="data">data</span>

Big text field holding many different numbers all separated by a space that can be separated into an array with an explode function on the space. Table on what values are stored at what index can be found at [Description_of_the_data_field_in_the\_\`characters\`\_table](Description_of_the_data_field_in_the_%60characters%60_table "Description of the data field in the `characters` table")

#### <span id="name">name</span>

The name of the character.

#### <span id="race">race</span>

The race of the character:

| Value | ID  | Name      |
|-------|-----|-----------|
| 1     | 1   | Human     |
| 2     | 2   | Orc       |
| 4     | 3   | Dwarf     |
| 8     | 4   | Night Elf |
| 16    | 5   | Undead    |
| 32    | 6   | Tauren    |
| 64    | 7   | Gnome     |
| 128   | 8   | Troll     |
| 512   | 10  | Blood Elf |
| 1024  | 11  | Draenei   |

  

#### <span id="class">class</span>

The class of the character:

| Value | ID  | Name    |
|-------|-----|---------|
| 1     | 1   | Warrior |
| 2     | 2   | Paladin |
| 4     | 3   | Hunter  |
| 8     | 4   | Rogue   |
| 16    | 5   | Priest  |
| 64    | 7   | Shaman  |
| 128   | 8   | Mage    |
| 256   | 9   | Warlock |
| 1024  | 11  | Druid   |

  

#### <span id="gender">gender</span>

The character's gender - 0 = Male, 1 = Female.

#### <span id="level">level</span>

The character's current level.

#### <span id="xp">xp</span>

The character's current XP.

#### <span id="money">money</span>

The characater's money in copper.

#### <span id="playerBytes">playerBytes</span>

*This field has no description yet.*

#### <span id="playerBytes2">playerBytes2</span>

*This field has no description yet.*

#### <span id="playerFlags">playerFlags</span>

*This field has no description yet.*

#### <span id="position_x">position_x</span>

The x position of the character's location.

#### <span id="position_y">position_y</span>

The y position of the character's location.

#### <span id="position_z">position_z</span>

The z position of the character's location.

#### <span id="map">map</span>

The map ID the character is in.

#### <span id="instance_id">instance_id</span>

*This field has no description yet.*

#### <span id="dungeon_difficulty">dungeon_difficulty</span>

The current difficulty that the player is in.

#### <span id="orientation">orientation</span>

The orientation the character is facing. (North = 0.0, South = 3.14159)

#### <span id="taximask">taximask</span>

*This field has no description yet.*

#### <span id="online">online</span>

Records whether the character is online (1) or offline (0).

#### <span id="cinematic">cinematic</span>

Boolean 1 or 0 controlling whether the start cinematic has been shown or not.

#### <span id="totaltime">totaltime</span>

The total time that the character has been active in the world, measured in seconds.

#### <span id="leveltime">leveltime</span>

The total time the character has spent in the world at the current level, measured in seconds.

#### <span id="logout_time">logout_time</span>

The time when the character last logged out, measured in Unix time.

#### <span id="is_logout_resting">is_logout_resting</span>

Boolean 1 or 0 controlling if the character is currently in a resting zone or not.

#### <span id="rest_bonus">rest_bonus</span>

The cumulated bonus of rested rate for gaining experience.

#### <span id="resettalents_cost">resettalents_cost</span>

The cost for the character to reset its talents, measured in copper.

#### <span id="resettalents_time">resettalents_time</span>

*This field has no description yet.*

#### <span id="trans_x">trans_x</span>

The x position of the transport this character was on when they were last saved.

#### <span id="trans_y">trans_y</span>

The y position of the transport this character was on when they were last saved.

#### <span id="trans_z">trans_z</span>

The z position of the transport this character was on when they were last saved.

#### <span id="trans_o">trans_o</span>

The orientation of the transport this character was on when they were last saved.

#### <span id="transguid">transguid</span>

The global unique identifier of the transport this character was on when they were last saved.

#### <span id="extra_flags">extra_flags</span>

These flags control certain player specific attributes, mostly GM features

| Bit | Name                           | Description                                  |
|-----|--------------------------------|----------------------------------------------|
| 1   | PLAYER_EXTRA_GM_ON             | Defines GM state                             |
| 2   | PLAYER_EXTRA_GM_ACCEPT_TICKETS | Defines if tickets are accepted              |
| 4   | PLAYER_EXTRA_ACCEPT_WHISPERS   | Defines if whispers are accepted             |
| 8   | PLAYER_EXTRA_TAXICHEAT         | Sets taxicheat                               |
| 16  | PLAYER_EXTRA_GM_INVISIBLE      | Control's GM's invisibly                     |
| 32  | PLAYER_EXTRA_GM_CHAT           | Show GM badge in chat messages               |
| 64  | PLAYER_EXTRA_PVP_DEATH         | Store PvP death status until corpse creating |

#### <span id="stable_slots">stable_slots</span>

The Stable Slots available (bought) at the Stable Master.

#### <span id="at_login">at_login</span>

This field is a bitmask controlling different actions taken once a player logs in with the character.

- 1 = Force character to change name
- 2 = Reset spells (professions as well)
- 4 = Reset talents

For multiple actions, add values together.

#### <span id="zone">zone</span>

The zone ID the character is in.

#### <span id="death_expire_time">death_expire_time</span>

Time when a character can be resurrected in case of a server crash or client exit while in ghost form.

#### <span id="taxi_path">taxi_path</span>

Stores the players current taxi path ([TaxiPath.dbc](TaxiPath "TaxiPath.dbc")) if logged off while on one.

#### <span id="arena_pending_points">arena_pending_points</span>

The amount of arena points this character has stored up, and will receive next time arena points are distributed.

#### <span id="latency">latency</span>

This characters latency, or ping, in milliseconds, as of the last update.
