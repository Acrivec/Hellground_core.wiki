# spell_linked_spell

## Contents

- [spell_trigger](#spell_trigger)
- [spell_ effect](#spell_effect)
- [type](#type)
  - [0 (CAST)](#0_.28CAST.29)
  - [1 (HIT)](#1_.28HIT.29)
  - [2 (AURA)](#2_.28AURA.29)
- [comment](#comment)

[← Back to World database](Category_World_database "Category:World database")

| Field                           | Type                 | Null | Key | Default | Extra |
|---------------------------------|----------------------|------|-----|---------|-------|
| [spell_trigger](#spell_trigger) | int(10)              | PRI  | NO  |         |       |
| [spell_effect](#spell_effect)   | int(10)              | PRI  | NO  | 0       |       |
| [type](#type)                   | smallint(3) unsigned | PRI  | NO  | 0       |       |
| [comment](#comment)             | text                 |      | NO  |         |       |

\`spell_linked_spell\` table rev. 7933

#### <span id="spell_trigger"> spell_trigger </span>

The spell that when cast will trigger the spell listed in spell_effect.

#### <span id="spell_effect"> spell\_ effect </span>

The spell that you want to be triggered. How this spell acts is determined by the type field.

#### <span id="type"> type </span>

Three values are possible (0,1,2).

##### <span id="0_.28CAST.29"> 0 (CAST) </span>

Trigger mode  
spell_trigger \> 0: "When spell_trigger is casted..."

spell_trigger \< 0: "When the aura due to spell_trigger is removed..."

Effect  
spell_effect \> 0: spell_effect is also casted (with triggered flag) on the same targets, on the caster if spell_trigger has no target.

spell_effect \< 0: Auras due to spell_effect are removed.

##### <span id="1_.28HIT.29"> 1 (HIT) </span>

Trigger mode  
For this mode spell_trigger must be positive. Effect is executed when spell_trigger hits a target. I suppose that if the spell_trigger hits more than one target, the effect is executed for each target hit.

Effect  
spell_effect \> 0: spell_effect is casted (with triggered flag) on the same target.

spell_effect \< 0: Auras due to spell_effect are removed.

##### <span id="2_.28AURA.29"> 2 (AURA) </span>

Trigger mode  
For this mode spell_trigger must be positive. Effect is executed when the aura spell_trigger is applyed AND when it is removed from a target.

Effect  
spell_effect \> 0 (ADD/REMOVE AURA)

- ON APPLY: Adds aura spell_effect on the same target.
- ON REMOVE: Removes aura spell_effect from the same target.

spell_effect \< 0 (IMMUNITY)

- ON APPLY: Makes the target immune to spell_effect.
- ON REMOVE: Clears target immunity to spell_effec

#### <span id="comment"> comment </span>

Optional comment to explain the link.
