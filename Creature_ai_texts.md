# creature_ai_texts

## Contents

- [entry](#entry)
- [content_default](#content_default)
- [content_loc](#content_loc)
- [sound](#sound)
- [type](#type)
- [language](#language)
- [emote](#emote)
- [comment](#comment)

[← Back to World database](Category_World_database "Category:World database")

This table holds all the texts used within the eventai (ACID) scripts. This table handles the actual text, display type (say/yell/emote) and corresponding sounds or emote (if any).

| Field                               | Type                  | Null | Key | Default | Extra |
|-------------------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)                     | mediumint(8)          | PRI  | NO  |         |       |
| [content_default](#content_default) | text                  |      | NO  |         |       |
| [content_loc1](#content_loc1)       | text                  |      | YES |         |       |
| [content_loc2](#content_loc2)       | text                  |      | YES |         |       |
| [content_loc3](#content_loc3)       | text                  |      | YES |         |       |
| [content_loc4](#content_loc4)       | text                  |      | YES |         |       |
| [content_loc5](#content_loc5)       | text                  |      | YES |         |       |
| [content_loc6](#content_loc6)       | text                  |      | YES |         |       |
| [content_loc7](#content_loc7)       | text                  |      | YES |         |       |
| [content_loc8](#content_loc8)       | text                  |      | YES |         |       |
| [sound](#sound)                     | mediumint(8) unsigned |      | NO  | 0       |       |
| [type](#type)                       | tinyint(3) unsigned   |      | NO  | 0       |       |
| [language](#language)               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [emote](#emote)                     | smallint(5) unsigned  |      | NO  | 0       |       |
| [comment](#comment)                 | text                  |      | YES |         |       |

\`creature_ai_texts\` table rev. 7933

#### <span id="entry">entry</span>

This is the entry of the text. It corresponds to a script using Action 1 (ACTION_T_SAY) in the eventai_scripts table. This number is always negative.

#### <span id="content_default">content_default</span>

This is the actual text presented in the default language (English).

#### <span id="content_loc">content_loc</span>

This is the actual text presented in the Localization \#(1-8) Clients

| Value | Localization   |
|-------|----------------|
| 1     | Korean         |
| 2     | French         |
| 3     | German         |
| 4     | Chinese        |
| 5     | Taiwanese      |
| 6     | Spanish        |
| 7     | Spanish Mexico |
| 8     | Russian        |

#### <span id="sound">sound</span>

This is the sound Id that will play with along with the corresponding text. All sounds are from sounds.dbc.

#### <span id="type">type</span>

This is the method the text is displayed.

| Value | Type         |
|-------|--------------|
| 0     | Say          |
| 1     | Yell         |
| 2     | Text Emote   |
| 3     | Boss Emote   |
| 4     | Whisper      |
| 5     | Boss Whisper |

#### <span id="language">language</span>

This is the in-game language of the text. Languages are from [Languages.dbc](Languages "Languages.dbc").

#### <span id="emote">emote</span>

This is the emote that the creature performs along with the corresponding text.

#### <span id="comment">comment</span>

This field allows you to label a text entry.
