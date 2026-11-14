# pet_levelstats

## Contents

- [creature_entry](#creature_entry)
- [level](#level)
- [hp](#hp)
- [mana](#mana)
- [armor](#armor)
- [str](#str)
- [agi](#agi)
- [sta](#sta)
- [inte](#inte)
- [spi](#spi)

[← Back to World database](Category_World_database "Category:World database")

This table holds information on individual pet base stats based on level.

| Field                             | Type                  | Null | Key | Default | Extra |
|-----------------------------------|-----------------------|------|-----|---------|-------|
| [creature_entry](#creature_entry) | mediumint(8) unsigned | PRI  | NO  |         |       |
| [level](#level)                   | tinyint(3) unsigned   | PRI  | NO  |         |       |
| [hp](#hp)                         | smallint(5) unsigned  |      | NO  |         |       |
| [mana](#mana)                     | smallint(5) unsigned  |      | NO  |         |       |
| [armor](#armor)                   | int(10) unsigned      |      | NO  | 0       |       |
| [str](#str)                       | smallint(5) unsigned  |      | NO  |         |       |
| [agi](#agi)                       | smallint(5) unsigned  |      | NO  |         |       |
| [sta](#sta)                       | smallint(5) unsigned  |      | NO  |         |       |
| [inte](#inte)                     | smallint(5) unsigned  |      | NO  |         |       |
| [spi](#spi)                       | smallint(5) unsigned  |      | NO  |         |       |

\`pet_levelstats\` table rev. 7933

#### <span id="creature_entry">creature_entry</span>

The pet creature template ID. See [creature_template.entry](Creature_template#entry "Creature template")

#### <span id="level">level</span>

The pet level.

#### <span id="hp">hp</span>

The base health of the pet at level = [level](#level).

#### <span id="mana">mana</span>

The base mana of the pet at level = [level](#level).

#### <span id="armor">armor</span>

The base armor of the pet at level = [level](#level).

#### <span id="str">str</span>

The base strength of the pet at level = [level](#level).

#### <span id="agi">agi</span>

The base agility of the pet at level = [level](#level).

#### <span id="sta">sta</span>

The base stamina of the pet at level = [level](#level).

#### <span id="inte">inte</span>

The base intelligence of the pet at level = [level](#level).

#### <span id="spi">spi</span>

The base spirit of the pet at level = [level](#level).
