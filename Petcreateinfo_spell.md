# petcreateinfo_spell

## Contents

- [entry](#entry)
- [Spell](#Spell)

[← Back to World database](Category_World_database "Category:World database")

This table controls what spells a tameable beast will have once tamed. It also controls the passive auras that the pet will get.

| Field            | Type                  | Null | Key | Default | Extra |
|------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)  | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [Spell1](#Spell) | mediumint(8) unsigned |      | NO  | 0       |       |
| [Spell2](#Spell) | mediumint(8) unsigned |      | NO  | 0       |       |
| [Spell3](#Spell) | mediumint(8) unsigned |      | NO  | 0       |       |
| [Spell4](#Spell) | mediumint(8) unsigned |      | NO  | 0       |       |

\`petcreateinfo_spell\` table rev. 7933

#### <span id="entry">entry</span>

The template ID of the beast. See [creature_template.entry](Creature_template#entry "Creature template")

#### <span id="Spell">Spell</span>

The spell that the pet will have automatically in its pet bar once tamed. Also, the spells in this field need to be "learn" spells because the hunter character will learn the spells so that they can teach other pets those spells. See [Spell.dbc](Spell "Spell.dbc")
