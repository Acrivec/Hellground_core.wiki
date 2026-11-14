# locales_page_text

## Contents

- [entry](#entry)
- [Text_loc](#Text_loc)

[← Back to World database](Category_World_database "Category:World database")

This table is used to provide localized clients with localized string for page_texts.

| Field                  | Type                  | Null | Key | Default | Extra |
|------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)        | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [Text_loc1](#Text_loc) | longtext              |      | YES |         |       |
| [Text_loc2](#Text_loc) | longtext              |      | YES |         |       |
| [Text_loc3](#Text_loc) | longtext              |      | YES |         |       |
| [Text_loc4](#Text_loc) | longtext              |      | YES |         |       |
| [Text_loc5](#Text_loc) | longtext              |      | YES |         |       |
| [Text_loc6](#Text_loc) | longtext              |      | YES |         |       |
| [Text_loc7](#Text_loc) | longtext              |      | YES |         |       |
| [Text_loc8](#Text_loc) | longtext              |      | YES |         |       |

\`locales_page_text\` table rev. 7933

#### <span id="entry">entry</span>

This entry must be the same as [page_text.entry](Page_text#entry "Page text") and then the row will be used to provide localization support for this page_text record.

#### <span id="Text_loc">Text_loc</span>

Translated content for [page_text.text](Page_text#text "Page text") field for language X. See [localization languages](Localization_lang "Localization lang") list to know which value to use for X.
