# guild_bank_tab

## Contents

- [guildid](#guildid)
- [TabId](#TabId)
- [TabName](#TabName)
- [TabIcon](#TabIcon)
- [TabText](#TabText)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds information on all the tabs in use for all guilds that make use of the guild bank.

| Field               | Type                | Null | Key | Default | Extra |
|---------------------|---------------------|------|-----|---------|-------|
| [guildid](#guildid) | int(11) unsigned    | PRI  | NO  | 0       |       |
| [TabId](#TabId)     | tinyint(1) unsigned | PRI  | NO  | 0       |       |
| [TabName](#TabName) | varchar(100)        |      | NO  |         |       |
| [TabIcon](#TabIcon) | varchar(100)        |      | NO  |         |       |
| [TabText](#TabText) | text                |      | YES |         |       |

\`guild_bank_tab\` table rev. 7933

#### <span id="guildid">guildid</span>

The guild ID that the guild bank belongs to.

#### <span id="TabId">TabId</span>

The tab ID.

#### <span id="TabName">TabName</span>

The name assigned to the tab.

#### <span id="TabIcon">TabIcon</span>

The icon assigned to the tab.

#### <span id="TabText">TabText</span>

The text assigned to the tab.
