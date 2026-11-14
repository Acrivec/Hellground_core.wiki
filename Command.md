# command

## Contents

- [name](#name)
- [permission_mask](#permission_mask)
- [help](#help)

[← Back to World database](Category_World_database "Category:World database")

Holds help and security information for commands.

| Field                               | Type                | Null | Key | Default | Extra |
|-------------------------------------|---------------------|------|-----|---------|-------|
| [name](#name)                       | varchar(50)         | PRI  | NO  |         |       |
| [permission_mask](#permission_mask) | bigint(20) unsigned |      | NO  | 1       |       |
| [help](#help)                       | longtext            |      | YES |         |       |

\`command\` table rev. 7933

#### <span id="name">name</span>

The name of the command.

#### <span id="permission_mask">permission_mask</span>

The permision_mask required to use the command.

#### <span id="help">help</span>

The help text displayed by the .help command.
