# creature_involvedrelation

## Contents

- [id](#id)
- [quest](#quest)

[← Back to World database](Category_World_database "Category:World database")

Holds NPC quest ender relations on which NPCs finishes which quests.

| Field           | Type                  | Null | Key | Default | Extra |
|-----------------|-----------------------|------|-----|---------|-------|
| [id](#id)       | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [quest](#quest) | mediumint(8) unsigned | PRI  | NO  | 0       |       |

\`creature_involvedrelation\` table rev. 7933

#### <span id="id">id</span>

The ID of the creature. See [creature_template.entry](Creature_template#entry "Creature template")

#### <span id="quest">quest</span>

The quest ID that the creature finishes. See [quest_template.entry](Quest_template#entry "Quest template")
