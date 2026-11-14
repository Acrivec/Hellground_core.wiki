# skill_extra_item_template

## Contents

- [spellId](#spellId)
- [requiredSpecialization](#requiredSpecialization)
- [additionalCreateChance](#additionalCreateChance)
- [additionalMaxNum](#additionalMaxNum)

[← Back to World database](Category_World_database "Category:World database")

This table holds information about when using certain profession spells, you have the chance of creating more than one copy of the item.

| Field                                             | Type                  | Null | Key | Default | Extra |
|---------------------------------------------------|-----------------------|------|-----|---------|-------|
| [spellId](#spellId)                               | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [requiredSpecialization](#requiredSpecialization) | mediumint(8) unsigned |      | NO  | 0       |       |
| [additionalCreateChance](#additionalCreateChance) | float                 |      | NO  | 0       |       |
| [additionalMaxNum](#additionalMaxNum)             | tinyint(3) unsigned   |      | NO  | 0       |       |

\`skill_extra_item_template\` table rev. 7933

#### <span id="spellId">spellId</span>

The spell ID that creates the item. See [Spell.dbc](Spell "Spell.dbc")

#### <span id="requiredSpecialization">requiredSpecialization</span>

The required specialization spell ID. The character must have the spell ID specified here learned to have a chance at making another item instantly.

#### <span id="additionalCreateChance">additionalCreateChance</span>

The chance that the player will make another item instantly.

#### <span id="additionalMaxNum">additionalMaxNum</span>

The number of extra copies that can be made.
