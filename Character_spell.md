# character_spell

## Contents

- [guid](#guid)
- [spell](#spell)
- [slot](#slot)
- [active](#active)
- [disabled](#disabled)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Holds information for each character's spells.

| Field                 | Type                | Null | Key | Default | Extra |
|-----------------------|---------------------|------|-----|---------|-------|
| [guid](#guid)         | int(11) unsigned    | PRI  | NO  | 0       |       |
| [spell](#spell)       | int(11) unsigned    | PRI  | NO  | 0       |       |
| [slot](#slot)         | int(11) unsigned    |      | NO  | 0       |       |
| [active](#active)     | tinyint(3) unsigned |      | NO  | 1       |       |
| [disabled](#disabled) | tinyint(3) unsigned |      | NO  | 0       |       |

\`character_spell\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the character. See [characters.guid](Characters#guid "Characters")

#### <span id="spell">spell</span>

The spell ID. See [Spell.dbc](Spell "Spell.dbc") column 1

#### <span id="slot">slot</span>

*This field has no description yet.*

#### <span id="active">active</span>

Boolean 1 or 0 signifying whether the spell is active (appears in the spell book).

#### <span id="disabled">disabled</span>

Boolean flag 0 or 1 when spell is disabled because talent which teaches it has been unlearned. When talent is learned again the spell will be available again.
