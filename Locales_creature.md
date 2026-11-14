# locales_creature

## Contents

- [entry](#entry)
- [name_loc](#name_loc)
- [subname_loc](#subname_loc)

[← Back to World database](Category_World_database "Category:World database")

This table is used to provide to localized clients with localized string for creatures.

| Field                        | Type                  | Null | Key | Default | Extra |
|------------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)              | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [name_loc1](#name_loc)       | varchar(100)          |      | NO  |         |       |
| [name_loc2](#name_loc)       | varchar(100)          |      | NO  |         |       |
| [name_loc3](#name_loc)       | varchar(100)          |      | NO  |         |       |
| [name_loc4](#name_loc)       | varchar(100)          |      | NO  |         |       |
| [name_loc5](#name_loc)       | varchar(100)          |      | NO  |         |       |
| [name_loc6](#name_loc)       | varchar(100)          |      | NO  |         |       |
| [name_loc7](#name_loc)       | varchar(100)          |      | NO  |         |       |
| [name_loc8](#name_loc)       | varchar(100)          |      | NO  |         |       |
| [subname_loc1](#subname_loc) | varchar(100)          |      | YES |         |       |
| [subname_loc2](#subname_loc) | varchar(100)          |      | YES |         |       |
| [subname_loc3](#subname_loc) | varchar(100)          |      | YES |         |       |
| [subname_loc4](#subname_loc) | varchar(100)          |      | YES |         |       |
| [subname_loc5](#subname_loc) | varchar(100)          |      | YES |         |       |
| [subname_loc6](#subname_loc) | varchar(100)          |      | YES |         |       |
| [subname_loc7](#subname_loc) | varchar(100)          |      | YES |         |       |
| [subname_loc8](#subname_loc) | varchar(100)          |      | YES |         |       |

\`locales_creature\` table rev. 7933

#### <span id="entry">entry</span>

This entry must be the same as [creature_template.entry](Creature_template#entry "Creature template") and then the row will be used to provide localization support for this creature record.

#### <span id="name_loc">name_loc</span>

Translated content for [creature_template.name](Creature_template#name "Creature template") field for language X. See [localization languages](Localization_lang "Localization lang") list to know which value to use for X.

#### <span id="subname_loc">subname_loc</span>

Translated content for [creature_template.subname](Creature_template#subname "Creature template") field for language X. See [localization languages](Localization_lang "Localization lang") list to know which value to use for X.
