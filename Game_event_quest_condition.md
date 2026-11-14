# game_event_quest_condition

## Contents

- [quest](#quest)
- [event_id](#event_id)
- [condition_id](#condition_id)
- [num](#num)

[← Back to World database](Category_World_database "Category:World database")

This table contains the mapping of a quest in a world event to the condition that it will fulfill. It also contains how much a given quest will add to a condition once that quest is completed by a player.

| Field                         | Type                  | Null | Key | Default | Extra |
|-------------------------------|-----------------------|------|-----|---------|-------|
| [quest](#quest)               | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [event_id](#event_id)         | mediumint(8) unsigned |      | NO  | 0       |       |
| [condition_id](#condition_id) | mediumint(8) unsigned |      | NO  | 0       |       |
| [num](#num)                   | float                 |      | YES | 0       |       |

\`game_event_quest_condition\` table rev. 7933

#### <span id="quest">quest</span>

The [quest](Quest_template#entry "Quest template") that will trigger this condition.

#### <span id="event_id">event_id</span>

The [event](Game_event#entry "Game event") that associated with this quest and condition.

#### <span id="condition_id">condition_id</span>

The [condition](Game_event_condition#condition_id "Game event condition") that will be triggered on quest complete.

#### <span id="num">num</span>

The number of "units" (for lack of a better word) that will be added to the condition to fulfill the [required number](Game_event_condition#req_num "Game event condition") needed for the condition.
