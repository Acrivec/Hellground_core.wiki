# npc_trainer

## Contents

- [entry](#entry)
- [spell](#spell)
- [spellcost](#spellcost)
- [reqskill](#reqskill)
- [reqskillvalue](#reqskillvalue)
- [reqlevel](#reqlevel)

[← Back to World database](Category_World_database "Category:World database")

This table holds all the spells that each trainer can teach.

| Field                           | Type                  | Null | Key | Default | Extra |
|---------------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)                 | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [spell](#spell)                 | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [spellcost](#spellcost)         | int(10) unsigned      |      | NO  | 0       |       |
| [reqskill](#reqskill)           | smallint(5) unsigned  |      | NO  | 0       |       |
| [reqskillvalue](#reqskillvalue) | smallint(5) unsigned  |      | NO  | 0       |       |
| [reqlevel](#reqlevel)           | tinyint(3) unsigned   |      | NO  | 0       |       |

\`npc_trainer\` table rev. 7933

#### <span id="entry">entry</span>

The template ID of the creature. See [creature_template.entry](Creature_template#entry "Creature template")

#### <span id="spell">spell</span>

The learning spell ID.

#### <span id="spellcost">spellcost</span>

The cost that the player needs to pay in order to learn the spell.

#### <span id="reqskill">reqskill</span>

The required skill the player needs to have in order to be able to learn the spell. See ID in SkillLine.dbc

#### <span id="reqskillvalue">reqskillvalue</span>

The proficiency in the skill from [reqskill](#reqskill) that the player needs to meet in order to learn the spell.

#### <span id="reqlevel">reqlevel</span>

The level the player needs to be in order to learn the spell.
