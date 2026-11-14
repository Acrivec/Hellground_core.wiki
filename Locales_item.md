# locales_item

## Contents

- [entry](#entry)
- [name_loc](#name_loc)
- [description_loc](#description_loc)

[← Back to World database](Category_World_database "Category:World database")

This table is used to provide to localized clients with localized string for items.

| Field                                | Type                  | Null | Key | Default | Extra |
|--------------------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)                      | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [name_loc1](#name_loc)               | varchar(100)          |      | NO  |         |       |
| [name_loc2](#name_loc)               | varchar(100)          |      | NO  |         |       |
| [name_loc3](#name_loc)               | varchar(100)          |      | NO  |         |       |
| [name_loc4](#name_loc)               | varchar(100)          |      | NO  |         |       |
| [name_loc5](#name_loc)               | varchar(100)          |      | NO  |         |       |
| [name_loc6](#name_loc)               | varchar(100)          |      | NO  |         |       |
| [name_loc7](#name_loc)               | varchar(100)          |      | NO  |         |       |
| [name_loc8](#name_loc)               | varchar(100)          |      | NO  |         |       |
| [description_loc1](#description_loc) | varchar(255)          |      | YES |         |       |
| [description_loc2](#description_loc) | varchar(255)          |      | YES |         |       |
| [description_loc3](#description_loc) | varchar(255)          |      | YES |         |       |
| [description_loc4](#description_loc) | varchar(255)          |      | YES |         |       |
| [description_loc5](#description_loc) | varchar(255)          |      | YES |         |       |
| [description_loc6](#description_loc) | varchar(255)          |      | YES |         |       |
| [description_loc7](#description_loc) | varchar(255)          |      | YES |         |       |
| [description_loc8](#description_loc) | varchar(255)          |      | YES |         |       |

\`locales_item\` table rev. 7933

#### <span id="entry">entry</span>

This entry must be the same as [item_template.entry](Item_template#entry "Item template") and then the row will be used to provide localization support for this creature record.

#### <span id="name_loc">name_loc</span>

Translated content for [item_template.name](Item_template#name "Item template") field for language X. See [localization languages](Localization_lang "Localization lang") list to know which value to use for X.

#### <span id="description_loc">description_loc</span>

Translated content for [item_template.description](Item_template#description "Item template") field for language X. See [localization languages](Localization_lang "Localization lang") list to know which value to use for X.
