# guild_bank_right

## Contents

- [guildid](#guildid)
- [TabId](#TabId)
- [rid](#rid)
- [gbright](#gbright)
- [SlotPerDay](#SlotPerDay)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

| Field                     | Type                | Null | Key | Default | Extra |
|---------------------------|---------------------|------|-----|---------|-------|
| [guildid](#guildid)       | int(11) unsigned    | PRI  | NO  | 0       |       |
| [TabId](#TabId)           | tinyint(1) unsigned | PRI  | NO  | 0       |       |
| [rid](#rid)               | int(11) unsigned    | PRI  | NO  | 0       |       |
| [gbright](#gbright)       | tinyint(3) unsigned |      | NO  | 0       |       |
| [SlotPerDay](#SlotPerDay) | int(11) unsigned    |      | NO  | 0       |       |

\`guild_bank_right\` table rev. 7933

#### <span id="guildid">guildid</span>

The ID of the guild.

#### <span id="TabId">TabId</span>

The ID of the tab you are setting permissions for.

#### <span id="rid">rid</span>

The rank you are setting permissions for.

#### <span id="gbright">gbright</span>

The permissions you want to give to a player of that rank on the tab. This is a bitmask. To combine permissions, you must do the OR operation on the flags.

Example:

     UPDATE `guild_bank` SET `gbright` = `gbright`|4 WHERE ...

     FLAGS:
     1 = view items
     2 = deposit items
     4 = update item name shown when navigating the tab
     8 = withdraw items
     255 = all rights

#### <span id="SlotPerDay">SlotPerDay</span>

The number of items that a player can withdraw per day (if permissions give him the right to withdraw items).
