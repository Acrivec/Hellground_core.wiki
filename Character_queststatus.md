# character_queststatus

## Contents

- [guid](#guid)
- [quest](#quest)
- [status](#status)
- [rewarded](#rewarded)
- [explored](#explored)
- [timer](#timer)
- [mobcount1](#mobcount1)
- [mobcount2](#mobcount2)
- [mobcount3](#mobcount3)
- [mobcount4](#mobcount4)
- [itemcount1](#itemcount1)
- [itemcount2](#itemcount2)
- [itemcount3](#itemcount3)
- [itemcount4](#itemcount4)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Holds information on the quest status of each character.

| Field                     | Type                | Null | Key | Default | Extra |
|---------------------------|---------------------|------|-----|---------|-------|
| [guid](#guid)             | int(11) unsigned    | PRI  | NO  | 0       |       |
| [quest](#quest)           | int(11) unsigned    | PRI  | NO  | 0       |       |
| [status](#status)         | int(11) unsigned    |      | NO  | 0       |       |
| [rewarded](#rewarded)     | tinyint(1) unsigned |      | NO  | 0       |       |
| [explored](#explored)     | tinyint(1) unsigned |      | NO  | 0       |       |
| [timer](#timer)           | bigint(20) unsigned |      | NO  | 0       |       |
| [mobcount1](#mobcount1)   | int(11) unsigned    |      | NO  | 0       |       |
| [mobcount2](#mobcount2)   | int(11) unsigned    |      | NO  | 0       |       |
| [mobcount3](#mobcount3)   | int(11) unsigned    |      | NO  | 0       |       |
| [mobcount4](#mobcount4)   | int(11) unsigned    |      | NO  | 0       |       |
| [itemcount1](#itemcount1) | int(11) unsigned    |      | NO  | 0       |       |
| [itemcount2](#itemcount2) | int(11) unsigned    |      | NO  | 0       |       |
| [itemcount3](#itemcount3) | int(11) unsigned    |      | NO  | 0       |       |
| [itemcount4](#itemcount4) | int(11) unsigned    |      | NO  | 0       |       |

\`character_queststatus\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the character. See [characters.guid](Characters#guid "Characters")

#### <span id="quest">quest</span>

The quest ID. See [quest_template.entry](Quest_template#entry "Quest template")

#### <span id="status">status</span>

The current quest status.

| Value | Status                   | Comments                                    |
|-------|--------------------------|---------------------------------------------|
| 0     | QUEST_STATUS_NONE        | Quest isn't shown in quest list; default    |
| 1     | QUEST_STATUS_COMPLETE    | Quest has been completed                    |
| 2     | QUEST_STATUS_UNAVAILABLE | Quest is unavailable to the character       |
| 3     | QUEST_STATUS_INCOMPLETE  | Quest is active in quest log but incomplete |
| 4     | QUEST_STATUS_AVAILABLE   | Quest is available to be taken by character |

Possible values

  

#### <span id="rewarded">rewarded</span>

Boolean 1 or 0 representing whether the quest has been rewarded or not.

#### <span id="explored">explored</span>

Boolean 1 or 0 representing if the character has explored what was needed to explore for the quest.

#### <span id="timer">timer</span>

Remaining time left on the quest if the quest has a timer. See [quest_template.LimitTime](Quest_template#LimitTime "Quest template")

#### <span id="mobcount1">mobcount1</span>

Current count of the number of kills or casts on the first creature or gameobject, if any. Corresponds with [quest_template.ReqCreatureOrGOCount1](Quest_template#ReqCreatureOrGOCount1 "Quest template")

#### <span id="mobcount2">mobcount2</span>

Current count of the number of kills or casts on the second creature or gameobject, if any. Corresponds with [quest_template.ReqCreatureOrGOCount2](Quest_template#ReqCreatureOrGOCount2 "Quest template")

#### <span id="mobcount3">mobcount3</span>

Current count of the number of kills or casts on the third creature or gameobject, if any. Corresponds with [quest_template.ReqCreatureOrGOCount3](Quest_template#ReqCreatureOrGOCount3 "Quest template")

#### <span id="mobcount4">mobcount4</span>

Current count of the number of kills or casts on the fourth creature or gameobject, if any. Corresponds with [quest_template.ReqCreatureOrGOCount4](Quest_template#ReqCreatureOrGOCount4 "Quest template")

#### <span id="itemcount1">itemcount1</span>

Current item count for the first item in a delivery quest, if any. Corresponds with [quest_template.ReqItemCount1](Quest_template#ReqItemCount1 "Quest template")

#### <span id="itemcount2">itemcount2</span>

Current item count for the second item in a delivery quest, if any. Corresponds with [quest_template.ReqItemCount2](Quest_template#ReqItemCount2 "Quest template")

#### <span id="itemcount3">itemcount3</span>

Current item count for the third item in a delivery quest, if any. Corresponds with [quest_template.ReqItemCount3](Quest_template#ReqItemCount3 "Quest template")

#### <span id="itemcount4">itemcount4</span>

Current item count for the fourth item in a delivery quest, if any. Corresponds with [quest_template.ReqItemCount4](Quest_template#ReqItemCount4 "Quest template")
