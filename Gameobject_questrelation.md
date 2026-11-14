# gameobject_questrelation

## Contents

- [id](#id)
- [quest](#quest)

[← Back to World database](Category_World_database "Category:World database")

Holds game object quest giver relations. The game objects in this table should all be of type QUESTGIVER (2).

| Field           | Type                  | Null | Key | Default | Extra |
|-----------------|-----------------------|------|-----|---------|-------|
| [id](#id)       | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [quest](#quest) | mediumint(8) unsigned | PRI  | NO  | 0       |       |

\`gameobject_questrelation\` table rev. 7933

#### <span id="id">id</span>

The template ID of the game object. See [gameobject_template.entry](Gameobject_template#entry "Gameobject template")

#### <span id="quest">quest</span>

The quest ID that this game object starts. See [quest_template.entry](Quest_template#entry "Quest template")
