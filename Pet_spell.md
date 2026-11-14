# pet_spell

## Contents

- [guid](#guid)
- [spell](#spell)
- [slot](#slot)
- [active](#active)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds information on individual pet spells.

| Field             | Type             | Null | Key | Default | Extra |
|-------------------|------------------|------|-----|---------|-------|
| [guid](#guid)     | int(11) unsigned | PRI  | NO  | 0       |       |
| [spell](#spell)   | int(11) unsigned | PRI  | NO  | 0       |       |
| [slot](#slot)     | int(11) unsigned |      | NO  | 0       |       |
| [active](#active) | int(11) unsigned |      | NO  | 0       |       |

\`pet_spell\` table rev. 7933

#### <span id="guid">guid</span>

The pet GUID. See [character_pet.id](Character_pet#id "Character pet")

#### <span id="spell">spell</span>

The spell ID. See [Spell.dbc](Spell "Spell.dbc")

#### <span id="slot">slot</span>

*This field has no description yet.*

#### <span id="active">active</span>

Boolean 0 or 1 controlling if the spell is active or not.
