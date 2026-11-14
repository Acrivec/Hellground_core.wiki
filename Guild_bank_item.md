# guild_bank_item

## Contents

- [guildid](#guildid)
- [TabId](#TabId)
- [SlotId](#SlotId)
- [item_guid](#item_guid)
- [item_entry](#item_entry)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds all item information for items that are stored in the guild bank.

| Field                     | Type                | Null | Key | Default | Extra |
|---------------------------|---------------------|------|-----|---------|-------|
| [guildid](#guildid)       | int(11) unsigned    | PRI  | NO  | 0       |       |
| [TabId](#TabId)           | tinyint(1) unsigned | PRI  | NO  | 0       |       |
| [SlotId](#SlotId)         | tinyint(3) unsigned | PRI  | NO  | 0       |       |
| [item_guid](#item_guid)   | int(11) unsigned    | MUL  | NO  | 0       |       |
| [item_entry](#item_entry) | int(11) unsigned    |      | NO  | 0       |       |

\`guild_bank_item\` table rev. 7933

#### <span id="guildid">guildid</span>

The guild ID who owns the bank. See [guild.guildid](Guild#guildid "Guild")

#### <span id="TabId">TabId</span>

The tab ID where the item is currently placed in. See [guild_bank_tab.TabId](Guild_bank_tab#TabId "Guild bank tab")

#### <span id="SlotId">SlotId</span>

The slot that the item is placed in in the tab.

#### <span id="item_guid">item_guid</span>

The item guid. See [item_instance.guid](Item_instance#guid "Item instance")

#### <span id="item_entry">item_entry</span>

The item template ID for the item. See [item_template.entry](Item_template#entry "Item template")
