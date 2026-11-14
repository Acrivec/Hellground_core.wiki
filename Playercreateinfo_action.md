# playercreateinfo_action

## Contents

- [race](#race)
- [class](#class)
- [button](#button)
- [action](#action)
- [type](#type)
- [misc](#misc)

[← Back to World database](Category_World_database "Category:World database")

This table holds information on what default actions a brand new character should start out with. Each race-class combination can have a different default starting setup.

| Field             | Type                 | Null | Key | Default | Extra |
|-------------------|----------------------|------|-----|---------|-------|
| [race](#race)     | tinyint(3) unsigned  | PRI  | NO  | 0       |       |
| [class](#class)   | tinyint(3) unsigned  | PRI  | NO  | 0       |       |
| [button](#button) | smallint(5) unsigned | PRI  | NO  | 0       |       |
| [action](#action) | smallint(5) unsigned |      | NO  | 0       |       |
| [type](#type)     | smallint(5) unsigned |      | NO  | 0       |       |
| [misc](#misc)     | smallint(5) unsigned |      | NO  | 0       |       |

\`playercreateinfo_action\` table rev. 7933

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

  

#### <span id="button">button</span>

The ID of the button on the action bar where the action icon will be placed.  
Special bars are used for stances, auras, pets, stealth, and other similar special modes.

| Button IDs | Set (key)                         |
|------------|-----------------------------------|
| 1-11       | 1 (SHIFT + 1)                     |
| 12-23      | 2 (SHIFT + 2)                     |
| 24-35      | 3 (SHIFT + 3) == Right Side Bar   |
| 36-47      | 4 (SHIFT + 4) == Right Side Bar 2 |
| 48-59      | 5 (SHIFT + 5) == Bottom Right Bar |
| 60-71      | 6 (SHIFT + 6) == Bottom Left Bar  |
| 72-83      | 1 SpecialA                        |
| 84-95      | 1 SpecialB                        |
| 96-107     | 1 SpecialC                        |
| 108-119    | 1 SpecialD                        |

  

#### <span id="action">action</span>

Depending on the type value, this could be either the spell ID (Spell.dbc), the [item ID](Item_template#entry "Item template") or macro ID.

#### <span id="type">type</span>

The type of action:

|     |       |
|-----|-------|
| 0   | Spell |
| 64  | Macro |
| 128 | Item  |

  

#### <span id="misc">misc</span>

*This field has no description yet.*
