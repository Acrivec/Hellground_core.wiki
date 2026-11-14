# character_social

## Contents

- [guid](#guid)
- [friend](#friend)
- [flags](#flags)
- [note](#note)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Contains data about characters' friends/ignored list.

| Field             | Type                | Null | Key | Default | Extra |
|-------------------|---------------------|------|-----|---------|-------|
| [guid](#guid)     | int(11) unsigned    | PRI  | NO  | 0       |       |
| [friend](#friend) | int(11) unsigned    | PRI  | NO  | 0       |       |
| [flags](#flags)   | tinyint(1) unsigned | PRI  | NO  | 0       |       |
| [note](#note)     | varchar(48)         |      | NO  |         |       |

\`character_social\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the character. See [characters.guid](Characters#guid "Characters")

#### <span id="friend">friend</span>

The GUID of the friend/ignored. See [characters.guid](Characters#guid "Characters")

#### <span id="flags">flags</span>

1 = Friend  
2 = Ignored  
3 = Ignored Friend

#### <span id="note">note</span>

Note about the friend (which appears beside the friend's name in friend list in Client).
