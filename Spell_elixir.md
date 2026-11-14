# spell_elixir

## Contents

- [entry](#entry)
- [mask](#mask)

[← Back to World database](Category_World_database "Category:World database")

This table holds elixir information to be used to properly stack the elixirs.

| Field           | Type                | Null | Key | Default | Extra |
|-----------------|---------------------|------|-----|---------|-------|
| [entry](#entry) | int(11) unsigned    | PRI  | NO  | 0       |       |
| [mask](#mask)   | tinyint(1) unsigned |      | NO  | 0       |       |

\`spell_elixir\` table rev. 7933

#### <span id="entry">entry</span>

The spell ID used by the elixir.

#### <span id="mask">mask</span>

The type of elixir the spell is classified as.

| Value | Type            |
|-------|-----------------|
| 1     | Battle          |
| 2     | Guardian        |
| 3     | Flask           |
| 7     | Unstable flask  |
| 11    | Shattrath flask |
