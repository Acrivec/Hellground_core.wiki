# access_requirement

## Contents

- [id](#id)
- [level_min](#level_min)
- [level_max](#level_max)
- [item](#item)
- [item2](#item2)
- [heroic_key](#heroic_key)
- [heroic_key2](#heroic_key2)
- [quest_done](#quest_done)
- [quest_failed_text](#quest_failed_text)
- [heroic_quest_done](#heroic_quest_done)
- [heroic_quest_failed_text](#heroic_quest_failed_text)
- [comment](#comment)

[← Back to World database](Category_World_database "Category:World database")

This table contains the access requirements to enter an instance.

| Field                                                 | Type                  | Null | Key | Default | Extra |
|-------------------------------------------------------|-----------------------|------|-----|---------|-------|
| [id](#id)                                             | bigint(20) unsigned   | PRI  | NO  |         |       |
| [level_min](#level_min)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [level_max](#level_max)                               | tinyint(3) unsigned   |      | NO  | 0       |       |
| [item](#item)                                         | mediumint(8) unsigned |      | NO  | 0       |       |
| [item2](#item2)                                       | mediumint(8) unsigned |      | NO  | 0       |       |
| [heroic_key](#heroic_key)                             | mediumint(8) unsigned |      | NO  | 0       |       |
| [heroic_key2](#heroic_key2)                           | mediumint(8) unsigned |      | NO  | 0       |       |
| [quest_done](#quest_done)                             | mediumint(8) unsigned |      | NO  | 0       |       |
| [quest_failed_text](#quest_failed_text)               | text                  |      | YES |         |       |
| [heroic_quest_done](#heroic_quest_done)               | mediumint(8) unsigned |      | NO  | 0       |       |
| [heroic_quest_failed_text](#heroic_quest_failed_text) | text                  |      | YES |         |       |
| [aura_id](#aura_id)                                   | mediumint(8) unsigned |      | NO  | 0       |       |
| [missing_aura_text](#missing_aura_text)               | text                  |      | YES |         |       |
| [comment](#comment)                                   | text                  |      | YES |         |       |

\`access_requirement\` table rev. 7933

#### <span id="id">id</span>

This is the [access_id](Instance_template#access_id "Instance template") field from the [instance_template](Instance_template "Instance template") table. It is an arbitrary number that merely links the requirements to an instance.

#### <span id="level_min">level_min</span>

The minimum level that you must be in order to enter the instance.

#### <span id="level_max">level_max</span>

The maximum level that you can be in order to enter the instance.

#### <span id="item">item</span>

An [item](Item_template#entry "Item template") that you must have in your inventory to enter the instance. This item can not be in the bank.

#### <span id="item2">item2</span>

A second [item](Item_template#entry "Item template") that you must have in your inventory.

#### <span id="heroic_key">heroic_key</span>

A heroic [key](Item_template#entry "Item template") that you must have on your key ring.

#### <span id="heroic_key2">heroic_key2</span>

A second heroic [key](Item_template#entry "Item template") that you must have on your key ring.

#### <span id="quest_done">quest_done</span>

A [quest](Quest_template#entry "Quest template") that you must have completed.

#### <span id="quest_failed_text">quest_failed_text</span>

The text that is shown if you try and enter the instance without having completed the quest.

#### <span id="heroic_quest_done">heroic_quest_done</span>

A [quest](Quest_template#entry "Quest template") that you must have completed in order to enter the instance in heroic mode.

#### <span id="heroic_quest_failed_text">heroic_quest_failed_text</span>

The text that is shown if you try and enter the instance without having completed the quest to enter in heroic mode.

#### <span id="comment">comment</span>

This field is for any comment you want to make about the requirements. It is arbitrary text.
