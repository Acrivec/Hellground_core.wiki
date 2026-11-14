# locales_gameobject

## Contents

- [entry](#entry)
- [name_loc](#name_loc)
- [castbarcaption_loc](#castbarcaption_loc)

[← Back to World database](Category_World_database "Category:World database")

This table is used to provide to localized clients with localized string for gameobjects.

| Field                                      | Type                  | Null | Key | Default | Extra |
|--------------------------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)                            | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [name_loc1](#name_loc)                     | varchar(100)          |      | NO  |         |       |
| [name_loc2](#name_loc)                     | varchar(100)          |      | NO  |         |       |
| [name_loc3](#name_loc)                     | varchar(100)          |      | NO  |         |       |
| [name_loc4](#name_loc)                     | varchar(100)          |      | NO  |         |       |
| [name_loc5](#name_loc)                     | varchar(100)          |      | NO  |         |       |
| [name_loc6](#name_loc)                     | varchar(100)          |      | NO  |         |       |
| [name_loc7](#name_loc)                     | varchar(100)          |      | NO  |         |       |
| [name_loc8](#name_loc)                     | varchar(100)          |      | NO  |         |       |
| [castbarcaption_loc1](#castbarcaption_loc) | varchar(100)          |      | NO  |         |       |
| [castbarcaption_loc2](#castbarcaption_loc) | varchar(100)          |      | NO  |         |       |
| [castbarcaption_loc3](#castbarcaption_loc) | varchar(100)          |      | NO  |         |       |
| [castbarcaption_loc4](#castbarcaption_loc) | varchar(100)          |      | NO  |         |       |
| [castbarcaption_loc5](#castbarcaption_loc) | varchar(100)          |      | NO  |         |       |
| [castbarcaption_loc6](#castbarcaption_loc) | varchar(100)          |      | NO  |         |       |
| [castbarcaption_loc7](#castbarcaption_loc) | varchar(100)          |      | NO  |         |       |
| [castbarcaption_loc8](#castbarcaption_loc) | varchar(100)          |      | NO  |         |       |

\`locales_gameobject\` table rev. 7933

#### <span id="entry">entry</span>

This entry must be the same as [gameobject_template.entry](Gameobject_template#entry "Gameobject template") and then the row will be used to provide localization support for this gameobject record.

#### <span id="name_loc">name_loc</span>

Translated content for [gameobject_template.name](Gameobject_template#name "Gameobject template") field for language X. See [localization languages](Localization_lang "Localization lang") list to know which value to use for X.

#### <span id="castbarcaption_loc">castbarcaption_loc</span>

Translated content for [gameobject_template.castBarCaption](Gameobject_template#castBarCaption "Gameobject template") field for language X. See [localization languages](Localization_lang "Localization lang") list to know which value to use for X.
