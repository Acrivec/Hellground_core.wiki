# version

## Contents

- [core_version](#core_version)
- [core_revision](#core_revision)
- [db_version](#db_version)
- [script_version](#script_version)

[← Back to World database](Category_World_database "Category:World database")

This table will contain one row, with the current versions of the core and database.

| Field                             | Type                | Null | Key | Default | Extra |
|-----------------------------------|---------------------|------|-----|---------|-------|
| [core_version](#core_version)     | varchar(120)        |      | YES |         |       |
| [core_revision](#core_revision)   | bigint(20) unsigned |      | YES |         |       |
| [db_version](#db_version)         | varchar(120)        |      | YES |         |       |
| [script_version](#script_version) | varchar(120)        |      | YES |         |       |

\`version\` table rev. 7933

#### <span id="core_version">core_version</span>

Text of the core rev and hash.

#### <span id="core_revision">core_revision</span>

Integer value of the core rev.

#### <span id="db_version">db_version</span>

Text of the database rev.

#### <span id="script_version">script_version</span>

Text of the AI Scripts database rev.
