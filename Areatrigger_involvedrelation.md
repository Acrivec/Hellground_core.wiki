# areatrigger_involvedrelation

## Contents

- [id](#id)
- [quest](#quest)

[← Back to World database](Category_World_database "Category:World database")

Enable a trigger to finish one condition of a quest (explore)

If there is a record in the table for this a quest, then the quest will not be completed until the player activates this areatriger. The quest is not necessarily finished after that, but that one condition of the quest is satisfied. If the only condition of the quest is to explore an area, then the quest will be complete.

| Field           | Type                  | Null | Key | Default | Extra |
|-----------------|-----------------------|------|-----|---------|-------|
| [id](#id)       | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [quest](#quest) | mediumint(8) unsigned |      | NO  | 0       |       |

\`areatrigger_involvedrelation\` table rev. 7933

#### <span id="id">id</span>

This is the trigger identifier from [AreaTrigger.dbc](AreaTrigger "AreaTrigger.dbc")

#### <span id="quest">quest</span>

Quest's identifier (see [quest_template.entry](Quest_template#entry "Quest template"))
