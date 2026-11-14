# character_queststatus_daily

## Contents

- [guid](#guid)
- [quest](#quest)
- [time](#time)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Holds information on the daily quest status of every player. The quest must have [type](Quest_template#Type "Quest template") = 87 or the 4096 flag at [SpecialFlags](Quest_template#SpecialFlags "Quest template").

| Field           | Type                | Null | Key | Default | Extra |
|-----------------|---------------------|------|-----|---------|-------|
| [guid](#guid)   | int(11) unsigned    | PRI  | NO  | 0       |       |
| [quest](#quest) | int(11) unsigned    | PRI  | NO  | 0       |       |
| [time](#time)   | bigint(20) unsigned |      | NO  | 0       |       |

\`character_queststatus_daily\` table rev. 7933

#### <span id="guid">guid</span>

The character GUID. See [characters.guid](Characters#guid "Characters")

#### <span id="quest">quest</span>

The quest ID of the daily quest. See [quest_template.entry](Quest_template#entry "Quest template")

#### <span id="time">time</span>

The time when the quest was taken, in Unix time.
