# pet_spell_cooldown

## Contents

- [guid](#guid)
- [spell](#spell)
- [time](#time)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds information on pet spell cooldowns.

| Field           | Type                | Null | Key | Default | Extra |
|-----------------|---------------------|------|-----|---------|-------|
| [guid](#guid)   | int(11) unsigned    | PRI  | NO  | 0       |       |
| [spell](#spell) | int(11) unsigned    | PRI  | NO  | 0       |       |
| [time](#time)   | bigint(20) unsigned |      | NO  | 0       |       |

\`pet_spell_cooldown\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the pet. See [character_pet.id](Character_pet#id "Character pet")

#### <span id="spell">spell</span>

The spell ID to which the cooldown applies.

#### <span id="time">time</span>

The time when the cooldown expires, in Unix time.
