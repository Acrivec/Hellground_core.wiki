# areatrigger_scripts

## Contents

- [entry](#entry)
- [ScriptName](#ScriptName)

[← Back to World database](Category_World_database "Category:World database")

This table links area triggers to C++ scripts.

| Field                     | Type         | Null | Key | Default | Extra |
|---------------------------|--------------|------|-----|---------|-------|
| [entry](#entry)           | mediumint(8) | PRI  | NO  |         |       |
| [ScriptName](#ScriptName) | char(64)     |      | NO  |         |       |

\`areatrigger_scripts\` table rev. 7933

#### <span id="entry">entry</span>

This is the trigger identifier from [AreaTrigger.dbc](AreaTrigger "AreaTrigger.dbc")

#### <span id="ScriptName">ScriptName</span>

The name of the script that this areatrigger uses, if any. This ties a script from a scripting engine to this trigger.
