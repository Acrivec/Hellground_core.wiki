# character_spell_cooldown

## Contents

- [guid](#guid)
- [spell](#spell)
- [item](#item)
- [time](#time)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Holds the remaining cooldowns from either character spells or item spells for each character.

| Field           | Type                | Null | Key | Default | Extra |
|-----------------|---------------------|------|-----|---------|-------|
| [guid](#guid)   | int(11) unsigned    | PRI  | NO  | 0       |       |
| [spell](#spell) | int(11) unsigned    | PRI  | NO  | 0       |       |
| [item](#item)   | int(11) unsigned    |      | NO  | 0       |       |
| [time](#time)   | bigint(20) unsigned |      | NO  | 0       |       |

\`character_spell_cooldown\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the character. See [characters.guid](Characters#guid "Characters")

#### <span id="spell">spell</span>

The spell ID. See [Spell.dbc](Spell "Spell.dbc") column 1

#### <span id="item">item</span>

If the spell was casted from an item, the item ID. See [item_template.entry](Item_template#entry "Item template")

#### <span id="time">time</span>

The time when the spell cooldown will finish, measured in [Unix time](http://en.wikipedia.org/wiki/Unix_time)
