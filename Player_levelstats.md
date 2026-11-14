# player_levelstats

## Contents

- [race](#race)
- [class](#class)
- [level](#level)
- [basehp](#basehp)
- [basemana](#basemana)
- [str](#str)
- [agi](#agi)
- [sta](#sta)
- [inte](#inte)
- [spi](#spi)

[← Back to World database](Category_World_database "Category:World database")

This table holds information on what stats are gained by characters when they level up. Each race-class combination has different level stats. All of the values in this table signify only the base stats of the race-class combination at a specific level.

| Field           | Type                | Null | Key | Default | Extra |
|-----------------|---------------------|------|-----|---------|-------|
| [race](#race)   | tinyint(3) unsigned | PRI  | NO  |         |       |
| [class](#class) | tinyint(3) unsigned | PRI  | NO  |         |       |
| [level](#level) | tinyint(3) unsigned | PRI  | NO  |         |       |
| [str](#str)     | tinyint(3) unsigned |      | NO  |         |       |
| [agi](#agi)     | tinyint(3) unsigned |      | NO  |         |       |
| [sta](#sta)     | tinyint(3) unsigned |      | NO  |         |       |
| [inte](#inte)   | tinyint(3) unsigned |      | NO  |         |       |
| [spi](#spi)     | tinyint(3) unsigned |      | NO  |         |       |

\`player_levelstats\` table rev. 7933

#### <span id="race">race</span>

The character race. This field along with [class](#class) defines what stats to be applied on the character.

| Value | ID  | Name      |
|-------|-----|-----------|
| 1     | 1   | Human     |
| 2     | 2   | Orc       |
| 4     | 3   | Dwarf     |
| 8     | 4   | Night Elf |
| 16    | 5   | Undead    |
| 32    | 6   | Tauren    |
| 64    | 7   | Gnome     |
| 128   | 8   | Troll     |
| 512   | 10  | Blood Elf |
| 1024  | 11  | Draenei   |

#### <span id="class">class</span>

The character class. This field along with [race](#race) defines what stats to be applied on the character.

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

#### <span id="str">str</span>

The base strength of the character.

#### <span id="agi">agi</span>

The base agility of the character.

#### <span id="sta">sta</span>

The base stamina of the character.

#### <span id="inte">inte</span>

The base intellect of the character.

#### <span id="spi">spi</span>

The base spirit of the character.
