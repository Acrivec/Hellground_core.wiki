# character_reputation

## Contents

- [guid](#guid)
- [faction](#faction)
- [standing](#standing)
- [flags](#flags)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds the reputation information for each character.

| Field                 | Type       | Null | Key | Default | Extra |
|-----------------------|------------|------|-----|---------|-------|
| [guid](#guid)         | bigint(10) | PRI  | NO  | 0       |       |
| [faction](#faction)   | bigint(10) | PRI  | NO  | 0       |       |
| [standing](#standing) | bigint(10) |      | YES |         |       |
| [flags](#flags)       | bigint(10) |      | YES |         |       |

\`character_reputation\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the character. See [characters.guid](Characters#guid "Characters")

#### <span id="faction">faction</span>

The faction ID that the character has the given reputation in. See [Faction.dbc](Faction "Faction.dbc")

#### <span id="standing">standing</span>

The current reputation value that the character has.

#### <span id="flags">flags</span>

This field is a bitmask containing flags that apply to the faction and how it's displayed to the character. Just like any flag field, you can combine flags by adding them together. If this field is 0, then it is not shown in the reputation list in-game.

| Flag | Name                   | Comments                                        |
|------|------------------------|-------------------------------------------------|
| 1    | FACTION_FLAG_VISIBLE   | Displayed in the reputation tab                 |
| 2    | FACTION_FLAG_AT_WAR    | Active when the player sets the at war checkbox |
| 4    | FACTION_FLAG_UNKNOWN   |                                                 |
| 8    | FACTION_FLAG_INVISIBLE |                                                 |
| 16   | FACTION_FLAG_OWN_TEAM  |                                                 |
| 32   | FACTION_FLAG_INACTIVE  |                                                 |
