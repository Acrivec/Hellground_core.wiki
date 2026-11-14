# spell_learn_spell

## Contents

- [entry](#entry)
- [SpellID](#SpellID)

[← Back to World database](Category_World_database "Category:World database")

This table holds information on spells that should be learned at the same time a player learns another spell. For example the few spells that are automatically learned when a player first learns a new profession. All fields in this table use spell IDs from Spell.dbc

NOTE: Spells with spell effects SPELL_EFFECT_LEARN_SPELL should NOT be included in this table.

| Field               | Type                 | Null | Key | Default | Extra |
|---------------------|----------------------|------|-----|---------|-------|
| [entry](#entry)     | smallint(5) unsigned | PRI  | NO  | 0       |       |
| [SpellID](#SpellID) | smallint(5) unsigned | PRI  | NO  | 0       |       |

\`spell_learn_spell\` table rev. 7933

#### <span id="entry">entry</span>

The entry of the spell that the player learns, either from a trainer or from anywhere else (`.learn` for example).

#### <span id="SpellID">SpellID</span>

The entry of the spell that will be automatically learned by the player when the player learns the spell specified in [entry](#entry).
