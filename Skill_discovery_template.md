# skill_discovery_template

## Contents

- [spellId](#spellId)
- [reqSpell](#reqSpell)
- [chance](#chance)

[← Back to World database](Category_World_database "Category:World database")

This table controls the so called "discovery" system of learning spells. This system is solely (?) used by the alchemy profession and controls the chance for a player to "discover" another recipe while creating items with other recipes.

| Field                 | Type                  | Null | Key | Default | Extra |
|-----------------------|-----------------------|------|-----|---------|-------|
| [spellId](#spellId)   | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [reqSpell](#reqSpell) | mediumint(8) unsigned |      | NO  | 0       |       |
| [chance](#chance)     | float                 |      | NO  | 0       |       |

\`skill_discovery_template\` table rev. 7933

#### <span id="spellId">spellId</span>

The recipe spell ID that has a chance to be automatically discovered. See Spell.dbc

#### <span id="reqSpell">reqSpell</span>

If nonzero, this field controls what spell must be specifically used to trigger the discovery (eg, spell 41458 will only be discovered while using spell 28575). If it is zero, then any recipe use can trigger the discovery. See Spell.dbc

#### <span id="chance">chance</span>

The chance, in percent, that a recipe has of being automatically "discovered", whether by any recipe use or by the specific recipe use defined in [reqSpell](#reqSpell)
