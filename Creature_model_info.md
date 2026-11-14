# creature_model_info

## Contents

- [modelid](#modelid)
- [bounding_radius](#bounding_radius)
- [combat_reach](#combat_reach)
- [gender](#gender)
- [modelid_other_gender](#modelid_other_gender)

[← Back to World database](Category_World_database "Category:World database")

This table contains all models of mobs, their gender and other information that are model related. This means that when a creature uses another model, this information will change as well.

| Field                                         | Type                  | Null | Key | Default | Extra |
|-----------------------------------------------|-----------------------|------|-----|---------|-------|
| [modelid](#modelid)                           | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [bounding_radius](#bounding_radius)           | float                 |      | NO  | 0       |       |
| [combat_reach](#combat_reach)                 | float                 |      | NO  | 0       |       |
| [gender](#gender)                             | tinyint(3) unsigned   |      | NO  | 2       |       |
| [modelid_other_gender](#modelid_other_gender) | mediumint(8) unsigned |      | NO  | 0       |       |

\`creature_model_info\` table rev. 7933

#### <span id="modelid">modelid</span>

Display ID from [CreatureDisplayInfo.dbc](CreatureDisplayInfo "CreatureDisplayInfo.dbc")

#### <span id="bounding_radius">bounding_radius</span>

This is the distance the creature stands from the player to attack him while in melee.

#### <span id="combat_reach">combat_reach</span>

Hitbox size.

#### <span id="gender">gender</span>

Gender of the creature

- 0: Male
- 1: Female
- 2: None

#### <span id="modelid_other_gender">modelid_other_gender</span>

Point to [Creature_model_info.modelid](Creature_model_info#modelid "Creature model info"). When the entry is gender male (0) or female (1), this value can point to the display id of the other gender.
