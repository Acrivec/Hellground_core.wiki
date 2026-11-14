# uptime

## Contents

- [starttime](#starttime)
- [startstring](#startstring)
- [uptime](#uptime)
- [maxplayers](#maxplayers)

[← Back to World database](Category_World_database "Category:World database")

This table holds the server's uptime. Trinity will automatically update the latest entry's value until it crashes and a new record is added.

| Field                       | Type                 | Null | Key | Default | Extra |
|-----------------------------|----------------------|------|-----|---------|-------|
| [starttime](#starttime)     | bigint(20) unsigned  | PRI  | NO  | 0       |       |
| [startstring](#startstring) | varchar(64)          |      | NO  |         |       |
| [uptime](#uptime)           | bigint(20) unsigned  |      | NO  | 0       |       |
| [maxplayers](#maxplayers)   | smallint(5) unsigned |      | NO  | 0       |       |

\`uptime\` table rev. 7933

#### <span id="starttime">starttime</span>

The time when the server was started, in Unix time.

#### <span id="startstring">startstring</span>

The time when the server started, formated as a readable string.

#### <span id="uptime">uptime</span>

The uptime of the server, in seconds.

#### <span id="maxplayers">maxplayers</span>

The maximum number of players connected.
