# guild

## Contents

- [guildid](#guildid)
- [name](#name)
- [leaderguid](#leaderguid)
- [EmblemStyle](#EmblemStyle)
- [EmblemColor](#EmblemColor)
- [BorderStyle](#BorderStyle)
- [BorderColor](#BorderColor)
- [BackgroundColor](#BackgroundColor)
- [info](#info)
- [motd](#motd)
- [createdate](#createdate)
- [BankMoney](#BankMoney)
- [flags](#flags)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds the main guild information. All created guilds or all guilds in the process of being created have a record in this table.

| Field                               | Type             | Null | Key | Default | Extra |
|-------------------------------------|------------------|------|-----|---------|-------|
| [guildid](#guildid)                 | int(6) unsigned  | PRI  | NO  | 0       |       |
| [name](#name)                       | varchar(255)     |      | NO  |         |       |
| [leaderguid](#leaderguid)           | int(6) unsigned  |      | NO  | 0       |       |
| [EmblemStyle](#EmblemStyle)         | int(5)           |      | NO  | 0       |       |
| [EmblemColor](#EmblemColor)         | int(5)           |      | NO  | 0       |       |
| [BorderStyle](#BorderStyle)         | int(5)           |      | NO  | 0       |       |
| [BorderColor](#BorderColor)         | int(5)           |      | NO  | 0       |       |
| [BackgroundColor](#BackgroundColor) | int(5)           |      | NO  | 0       |       |
| [info](#info)                       | text             |      | NO  |         |       |
| [motd](#motd)                       | varchar(255)     |      | NO  |         |       |
| [createdate](#createdate)           | datetime         |      | YES |         |       |
| [BankMoney](#BankMoney)             | bigint(20)       |      | NO  | 0       |       |
| [flags](#flags)                     | int(10) unsigned |      | NO  | 0       |       |

\`guild\` table rev. 7933

#### <span id="guildid">guildid</span>

The ID of the guild. This number is unique to each guild and is the main method to identify a guild.

#### <span id="name">name</span>

The guild name.

#### <span id="leaderguid">leaderguid</span>

The GUID of the character who created the guild. See [characters.guid](Characters#guid "Characters")

#### <span id="EmblemStyle">EmblemStyle</span>

The emblem style of the guild tabard.

#### <span id="EmblemColor">EmblemColor</span>

The emblem color of the guild tabard.

#### <span id="BorderStyle">BorderStyle</span>

The border style of the guild tabard.

#### <span id="BorderColor">BorderColor</span>

The border color of the guild tabard.

#### <span id="BackgroundColor">BackgroundColor</span>

The background color of the guild tabard.

#### <span id="info">info</span>

The text message that appears in the Guild Information box.

#### <span id="motd">motd</span>

The text that appears in the Message Of The Day box.

#### <span id="createdate">createdate</span>

The date when the guild was created.

#### <span id="BankMoney">BankMoney</span>

The total money, in copper, that is currently in the guild's guild bank.

#### <span id="flags">flags</span>

Guild flags as defined in [*Guild.h*](https://bitbucket.org/_hellground/hellground-core/src/default/src/game/Guild.h).
