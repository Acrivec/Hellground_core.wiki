# guild_member

## Contents

- [guildid](#guildid)
- [guid](#guid)
- [rank](#rank)
- [pnote](#pnote)
- [offnote](#offnote)
- [BankResetTimeMoney](#BankResetTimeMoney)
- [BankRemMoney](#BankRemMoney)
- [BankResetTimeTab0-5](#BankResetTimeTab0-5)
- [BankRemSlotsTab0-5](#BankRemSlotsTab0-5)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds information on the members of all guilds, their ranks in the guild, and any notes made by them or by guild officers.

| Field                                       | Type                | Null | Key | Default | Extra |
|---------------------------------------------|---------------------|------|-----|---------|-------|
| [guildid](#guildid)                         | int(6) unsigned     | MUL  | NO  | 0       |       |
| [guid](#guid)                               | int(11) unsigned    | PRI  | NO  | 0       |       |
| [rank](#rank)                               | tinyint(2) unsigned |      | NO  | 0       |       |
| [pnote](#pnote)                             | varchar(255)        |      | NO  |         |       |
| [offnote](#offnote)                         | varchar(255)        |      | NO  |         |       |
| [BankResetTimeMoney](#BankResetTimeMoney)   | int(11) unsigned    |      | NO  | 0       |       |
| [BankRemMoney](#BankRemMoney)               | int(11) unsigned    |      | NO  | 0       |       |
| [BankResetTimeTab0-5](#BankResetTimeTab0-5) | int(11) unsigned    |      | NO  | 0       |       |
| [BankRemSlotsTab0-5](#BankRemSlotsTab0-5)   | int(11) unsigned    |      | NO  | 0       |       |

\`guild_member\` table rev. 7933

#### <span id="guildid">guildid</span>

The ID of the guild that the member is a part of. See [guild.guildid](Guild#guildid "Guild")

#### <span id="guid">guid</span>

The GUID of the player. See [characters.guid](Characters#guid "Characters")

#### <span id="rank">rank</span>

The rank that the player has in the guild. See [guild_rank.id](Guild_rank#rid "Guild rank")

#### <span id="pnote">pnote</span>

The note set by the player that can be read by everyone.

#### <span id="offnote">offnote</span>

The note set by officers in the guild that can only be read by other officers of the guild.

#### <span id="BankResetTimeMoney">BankResetTimeMoney</span>

*This field has no description yet.*

#### <span id="BankRemMoney">BankRemMoney</span>

*This field has no description yet.*

#### <span id="BankResetTimeTab0-5">BankResetTimeTab0-5</span>

*This field has no description yet.*

#### <span id="BankRemSlotsTab0-5">BankRemSlotsTab0-5</span>

*This field has no description yet.*
