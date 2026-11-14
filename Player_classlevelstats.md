# player_classlevelstats

## Contents

- [class](#class)
- [level](#level)
- [basehp](#basehp)
- [basemana](#basemana)

[← Back to World database](Category_World_database "Category:World database")

This table holds information on the base health and mana of characters when they level up. Each class has different level stats. All of the values in this table signify only the base health and mana of the class at a specific level.

| Field                 | Type                 | Null | Key | Default | Extra |
|-----------------------|----------------------|------|-----|---------|-------|
| [class](#class)       | tinyint(3) unsigned  | PRI  | NO  |         |       |
| [level](#level)       | tinyint(3) unsigned  | PRI  | NO  |         |       |
| [basehp](#basehp)     | smallint(5) unsigned |      | NO  |         |       |
| [basemana](#basemana) | smallint(5) unsigned |      | NO  |         |       |

\`player_classlevelstats\` table rev. 7933

#### <span id="class">class</span>

The character class.

| Value | ID  | Name    |
|-------|-----|---------|
| 1     | 1   | Warrior |
| 2     | 2   | Paladin |
| 4     | 3   | Hunter  |
| 8     | 4   | Rogue   |
| 16    | 5   | Priest  |
| 64    | 7   | Shaman  |
| 128   | 8   | Mage    |
| 256   | 9   | Warlock |
| 1024  | 11  | Druid   |

#### <span id="level">level</span>

The level at which the stats should be applied.

#### <span id="basehp">basehp</span>

The base health of the character (before stamina bonuses).

#### <span id="basemana">basemana</span>

The base mana of the character (before intellect bonuses).
