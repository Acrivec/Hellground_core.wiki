# character_aura

## Contents

- [guid](#guid)
- [caster_guid](#caster_guid)
- [spell](#spell)
- [effect_index](#effect_index)
- [amount](#amount)
- [maxduration](#maxduration)
- [remaintime](#remaintime)
- [remaincharges](#remaincharges)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Contains aura information that is loaded when a character is loaded, so the auras that were on the character when it logged out are still kept when it logs back in. A spell can have up to three auras, one in each of its effects.

| Field                           | Type                | Null | Key | Default | Extra |
|---------------------------------|---------------------|------|-----|---------|-------|
| [guid](#guid)                   | int(11) unsigned    | PRI  | NO  | 0       |       |
| [caster_guid](#caster_guid)     | bigint(20) unsigned |      | NO  | 0       |       |
| [spell](#spell)                 | int(11) unsigned    | PRI  | NO  | 0       |       |
| [effect_index](#effect_index)   | int(11) unsigned    | PRI  | NO  | 0       |       |
| [stackcount](#stackcount)       | int(11)             |      | NO  | 1       |       |
| [amount](#amount)               | int(11)             |      | NO  | 0       |       |
| [maxduration](#maxduration)     | int(11)             |      | NO  | 0       |       |
| [remaintime](#remaintime)       | int(11)             |      | NO  | 0       |       |
| [remaincharges](#remaincharges) | int(11)             |      | NO  | 0       |       |

\`character_aura\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the target affected by the aura. See [characters.guid](Characters#guid "Characters")

#### <span id="caster_guid">caster_guid</span>

The GUID of the player who casted the aura. See [characters.guid](Characters#guid "Characters")

#### <span id="spell">spell</span>

The spell from which the aura was applied. See [Spell.dbc](Spell "Spell.dbc") column 1

#### <span id="effect_index">effect_index</span>

The effect index of the spell from which the aura came from. A spell has up to three effects, with the index being 0, 1, or 2.

#### <span id="amount">amount</span>

The modifier value associated with the aura.

#### <span id="maxduration">maxduration</span>

The maximum duration of the aura.

#### <span id="remaintime">remaintime</span>

The time remaining in seconds on the aura. -1 means that the aura is indefinite.

#### <span id="remaincharges">remaincharges</span>

The number of charges remaining on the aura.
