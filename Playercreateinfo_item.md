# playercreateinfo_item

## Contents

- [race](#race)
- [class](#class)
- [itemid](#itemid)
- [amount](#amount)

[← Back to World database](Category_World_database "Category:World database")

This table is used for any custom items that you might want to give to characters on creation. It was formerly used to hold the normal items that characters get as well, but now that info is read from CharStartOutfit.dbc

| Field             | Type                  | Null | Key | Default | Extra |
|-------------------|-----------------------|------|-----|---------|-------|
| [race](#race)     | tinyint(3) unsigned   | MUL  | NO  | 0       |       |
| [class](#class)   | tinyint(3) unsigned   |      | NO  | 0       |       |
| [itemid](#itemid) | mediumint(8) unsigned |      | NO  | 0       |       |
| [amount](#amount) | tinyint(3) unsigned   |      | NO  | 1       |       |

\`playercreateinfo_item\` table rev. 7933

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

#### <span id="itemid">itemid</span>

The template ID of the item. See [item_template.entry](Item_template#entry "Item template")

#### <span id="amount">amount</span>

The number of copies of that item.
