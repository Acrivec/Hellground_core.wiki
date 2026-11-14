# spell_script_target

## Contents

- [entry](#entry)
- [type](#type)
- [targetEntry](#targetEntry)

[← Back to World database](Category_World_database "Category:World database")

Used to control SpellEffect with ImpliciteTargetA-B == 7, 8, 38, 46, 60.

These spell effects require a specific target in either alive or dead state (for creatures).

| Field                       | Type                  | Null | Key | Default | Extra |
|-----------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)             | mediumint(8) unsigned | PRI  | NO  |         |       |
| [type](#type)               | tinyint(3) unsigned   | PRI  | NO  | 0       |       |
| [targetEntry](#targetEntry) | mediumint(8) unsigned | PRI  | NO  | 0       |       |

\`spell_script_target\` table rev. 7933

#### <span id="entry">entry</span>

The spell ID. See Spell.dbc

When adding a new entry, be sure to check to see if the spell triggers another spell. If it does, don't forget to check that spell as well to see if it has ImplictTargetA-B = 38 and if it does, add an entry in this table for it as well.

#### <span id="type">type</span>

One of these type are available

- 0 = Gameobject
- 1 = Creature
- 2 = Creature who must be dead (killed by Player or Npc)

NOTE: A creature corpse and a creature that *looks* dead are two different things. One is actually dead and the other is just using an emote to appear dead.

#### <span id="targetEntry">targetEntry</span>

Can be: [creature_template.entry](Creature_template#entry "Creature template") or [gameobject_template.entry](Gameobject_template#entry "Gameobject template") depending on the choosen type.

This specified entry will be automatically targeted if it is near the player casting the spell.
