# battlemaster_entry

## Contents

- [entry](#entry)
- [bg_template](#bg_template)

[← Back to World database](Category_World_database "Category:World database")

Holds information on which NPC can start what battleground or arena.

| Field                       | Type                  | Null | Key | Default | Extra |
|-----------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)             | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [bg_template](#bg_template) | mediumint(8) unsigned |      | NO  | 0       |       |

\`battlemaster_entry\` table rev. 7933

#### <span id="entry">entry</span>

The ID of the creature. See [creature_template.entry](Creature_template#entry "Creature template")

#### <span id="bg_template">bg_template</span>

The battleground template ID. See [Battleground_template](Battleground_template "Battleground template")
