# hellground_string

## Contents

- [entry](#entry)
- [content_default](#content_default)
- [content_loc](#content_loc)

[← Back to World database](Category_World_database "Category:World database")

This table holds all of the strings used internally by the server. This table is provided with the main purpose of translation in mind.

To see which locale IDs correspond to what languages, visit the [Localization_lang](Localization_lang "Localization lang") page.

NOTE: The % arguments need to stay in the exact same order as they are provided by default in the English translation.

| Field                               | Type                  | Null | Key | Default | Extra |
|-------------------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)                     | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [content_default](#content_default) | text                  |      | NO  |         |       |
| [content_loc1](#content_loc)        | text                  |      | YES |         |       |
| [content_loc2](#content_loc)        | text                  |      | YES |         |       |
| [content_loc3](#content_loc)        | text                  |      | YES |         |       |
| [content_loc4](#content_loc)        | text                  |      | YES |         |       |
| [content_loc5](#content_loc)        | text                  |      | YES |         |       |
| [content_loc6](#content_loc)        | text                  |      | YES |         |       |
| [content_loc7](#content_loc)        | text                  |      | YES |         |       |
| [content_loc8](#content_loc)        | text                  |      | YES |         |       |

\`hellground_string\` table rev. 7933

#### <span id="entry">entry</span>

The ID that the core uses to identify a string. These IDs are contained and used internally and need to correspond to what the core expects. The core will not operate if all IDs aren't in this table.

#### <span id="content_default">content_default</span>

The English translation (locale ID 0).

#### <span id="content_loc">content_loc</span>

The translation in another language depending on the locale ID of that language.
