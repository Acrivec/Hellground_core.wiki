# spell_threat

## Contents

- [entry](#entry)
- [Threat](#Threat)

[← Back to World database](Category_World_database "Category:World database")

This table holds threat values on all spells that should either give or take away threat.

| Field             | Type                  | Null | Key | Default | Extra |
|-------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)   | mediumint(8) unsigned | PRI  | NO  |         |       |
| [Threat](#Threat) | smallint(6)           |      | NO  |         |       |

\`spell_threat\` table rev. 7933

#### <span id="entry">entry</span>

The spell ID. See [Spell.dbc](Spell "Spell.dbc")

#### <span id="Threat">Threat</span>

The threat value that this spells should add to the caster (or take away if it is negative).
