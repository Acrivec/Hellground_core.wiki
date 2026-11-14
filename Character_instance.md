# character_instance

## Contents

- [guid](#guid)
- [instance](#instance)
- [permanent](#permanent)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Contains the instance data for characters.

| Field                   | Type                | Null | Key | Default | Extra |
|-------------------------|---------------------|------|-----|---------|-------|
| [guid](#guid)           | int(11) unsigned    | PRI  | NO  | 0       |       |
| [instance](#instance)   | int(11) unsigned    | PRI  | NO  | 0       |       |
| [permanent](#permanent) | tinyint(1) unsigned |      | NO  | 0       |       |

\`character_instance\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the character. See [characters.guid](Characters#guid "Characters")

#### <span id="instance">instance</span>

The instance ID. See [instance.id](Instance#id "Instance")

#### <span id="permanent">permanent</span>

Boolean 0 or 1 controlling if the player has been bound to the instance. A player is bound to the instance only when he (or his party/raid) kills a creature with the CREATURE_FLAG_EXTRA_INSTANCE_BIND flag set in the [flags_extra](Creature_template#flags_extra "Creature template") field.
