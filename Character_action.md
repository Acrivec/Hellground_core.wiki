# character_action

## Contents

- [guid](#guid)
- [button](#button)
- [action](#action)
- [type](#type)
- [misc](#misc)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Contains all the individual button data for each character. A button is any of the places in the GUI where you can place for example a spell, item, or macro as a shortcut.

| Field             | Type                 | Null | Key | Default | Extra |
|-------------------|----------------------|------|-----|---------|-------|
| [guid](#guid)     | int(11) unsigned     | PRI  | NO  | 0       |       |
| [button](#button) | tinyint(3) unsigned  | PRI  | NO  | 0       |       |
| [action](#action) | smallint(5) unsigned |      | NO  | 0       |       |
| [type](#type)     | tinyint(3) unsigned  |      | NO  | 0       |       |
| [misc](#misc)     | tinyint(3) unsigned  |      | NO  | 0       |       |

\`character_action\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the character. See [characters.guid](Characters#guid "Characters")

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

Possible values

#### <span id="action">action</span>

Depending on the type value, this could be either the spell ID ([Spell.dbc](Spell "Spell.dbc")), the [item ID](Item_template#entry "Item template") or macro ID.

#### <span id="type">type</span>

The type of action:

|     |       |
|-----|-------|
| 0   | Spell |
| 64  | Macro |
| 128 | Item  |

Types

#### <span id="misc">misc</span>

More info needed here.  
It is mostly 0 however it is sometimes 11.  
If it is 11, the type is always 128 and the action ID is 57xxx.
