# spell_affect

## Contents

- [entry](#entry)
- [effectId](#effectId)
- [SpellFamilyMask](#SpellFamilyMask)

[← Back to World database](Category_World_database "Category:World database")

This table holds information on what spells are affected by what spell mods. All spells in this table need to apply an aura that either adds a flat modifier to other spells or adds a percent modifier to other spells. Also, a single row in this table only holds information on a single spell effect that applies the aura. Therefore since a spell may have up to three effects, a maximum of 3 rows per spell is allowed. However, only the spell effects that apply the flat or percent auras will be used.

| Field                               | Type                 | Null | Key | Default | Extra |
|-------------------------------------|----------------------|------|-----|---------|-------|
| [entry](#entry)                     | smallint(5) unsigned | PRI  | NO  | 0       |       |
| [effectId](#effectId)               | tinyint(3) unsigned  | PRI  | NO  | 0       |       |
| [SpellFamilyMask](#SpellFamilyMask) | bigint(20) unsigned  |      | NO  | 0       |       |

\`spell_affect\` table rev. 7933

#### <span id="entry">entry</span>

The modifying spell entry ID. See [Spell.dbc](Spell "Spell.dbc")

#### <span id="effectId">effectId</span>

The effect index of the effect that applies the aura with the flat or percent modifier. This field along with [entry](#entry) defines a single modifying entry. The effect IDs are numbered starting with 0, so the first effect is 0, the next is 1, and finally the last is 2.

#### <span id="SpellFamilyMask">SpellFamilyMask</span>

This field controls what family flag or flags a spell needs to have to be affected by the modifier. This is the main field that defines which spells are affected by modifiers. For SpellFamily see spell.dbc (in WoW-2.4.2 column 198)
