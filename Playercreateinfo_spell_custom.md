# playercreateinfo_spell_custom

## Contents

- [race](#race)
- [class](#class)
- [Spell](#Spell)
- [Note](#Note)
- [Active](#Active)

[← Back to World database](Category_World_database "Category:World database")

This table holds information on what spells newly created characters should start out with if the PlayerStart.AllSpells setting in enabled in TrinityCore.conf. A character in this table is defined by his/her race and class combination.

| Field             | Type                  | Null | Key | Default | Extra |
|-------------------|-----------------------|------|-----|---------|-------|
| [race](#race)     | tinyint(3) unsigned   | PRI  | NO  | 0       |       |
| [class](#class)   | tinyint(3) unsigned   | PRI  | NO  | 0       |       |
| [Spell](#Spell)   | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [Note](#Note)     | varchar(255)          |      | YES |         |       |
| [Active](#Active) | tinyint(3) unsigned   |      | NO  | 1       |       |

\`playercreateinfo_spell_custom\` table rev. 7933

#### <span id="race">race</span>

The character's race.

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

The character's class.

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

#### <span id="Spell">Spell</span>

The spell ID. See [Spell.dbc](Spell "Spell.dbc")

#### <span id="Note">Note</span>

A note explaining what the spell is. This is only for reference purposes and not used by trinity.

#### <span id="Active">Active</span>

Boolean 0 or 1 controlling if the spell is active or not.
