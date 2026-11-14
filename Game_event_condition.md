# game_event_condition

## Contents

- [event_id](#event_id)
- [condition_id](#condition_id)
- [req_num](#req_num)
- [max_world_state_field](#max_world_state_field)
- [done_world_state_field](#done_world_state_field)
- [description](#description)

[← Back to World database](Category_World_database "Category:World database")

This table contains conditions to meet for the specified [game event](Game_event#entry "Game event") to be completed. Also contains the world state fields used for reporting the given conditions progress and/or max required value. This table will do absolutely nothing if you have not set the [event](Game_event "Game event") to be a [world event](Game_event#world_event "Game event").

| Field                                             | Type                  | Null | Key | Default | Extra |
|---------------------------------------------------|-----------------------|------|-----|---------|-------|
| [event_id](#event_id)                             | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [condition_id](#condition_id)                     | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [req_num](#req_num)                               | float                 |      | YES | 0       |       |
| [max_world_state_field](#max_world_state_field)   | smallint(5) unsigned  |      | NO  | 0       |       |
| [done_world_state_field](#done_world_state_field) | smallint(5) unsigned  |      | NO  | 0       |       |
| [description](#description)                       | varchar(25)           |      | NO  |         |       |

\`game_event_condition\` table rev. 7933

#### <span id="event_id">event_id</span>

This is a link to the [event entry](Game_event#entry "Game event") in the [game_event](Game_event "Game event") table.

#### <span id="condition_id">condition_id</span>

This is the condition ID for this particular world event condition. It is an arbitrary number, and you can have multiple conditions for each world event. It links to the [condition_id](Game_event_quest_condition#condition_id "Game event quest condition") field of the [game_event_quest_condition](Game_event_quest_condition "Game event quest condition") table.

#### <span id="req_num">req_num</span>

This is an arbitrary value that determines when this condition is met. For example, if you set this value to 1000, and there is only one quest in [game_event_quest_condition](Game_event_quest_condition "Game event quest condition") that will fulfill this condition, and it increases this condition by 100 (by setting the [num](Game_event_quest_condition#num "Game event quest condition") field to 100), then you would need to have your players complete 10 of that quest to fulfill this condition.

#### <span id="max_world_state_field">max_world_state_field</span>

This is the world state update field number sent to the client that is used to report the maximum number of needed points in order to satisfy this condition. It can be found in [gossip texts](Npc_text "Npc text") referenced with \$XXXXw where XXXX is the world state number that will be sent when that gossip is displayed. If you are doing a custom event, you can pick any number you want that isn't in use, it just needs to match the custom text that you put into the [npc_text](Npc_text "Npc text") table.

#### <span id="done_world_state_field">done_world_state_field</span>

This is the world state update field number sent to the client that is used to report the number of accumulated points so far for this condition. It can be found in [gossip texts](Npc_text "Npc text") referenced with \$XXXXw where XXXX is the world state number that will be sent when that gossip is displayed. If you are doing a custom event, you can pick any number you want that isn't in use, it just needs to match the custom text that you put into the [npc_text](Npc_text "Npc text") table.

#### <span id="description">description</span>

Arbitrary text field describing this condition.
