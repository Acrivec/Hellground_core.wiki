# logs

## Contents

- [time](#time)
- [realm](#realm)
- [type](#type)
- [string](#string)

[← Back to Realm database](Category_Realm_database "Category:Realm database")

**The \`logs\` table**

This table holds log information from the running realm and world processes (if configured to do so). *This is an optional table.*

*Schema Last Modified: Rev 205 - Schema Verified: Rev 665*

  
**Structure**

|                   |          |                 |         |          |             |           |             |
|-------------------|----------|-----------------|---------|----------|-------------|-----------|-------------|
| **Field**         | **Type** | **Attributes**  | **Key** | **Null** | **Default** | **Extra** | **Comment** |
| [time](#time)     | int(14)  |                 | PRI     | NO       |             |           |             |
| [realm](#realm)   | int(4)   |                 | PRI     | NO       |             |           |             |
| [type](#type)     | int(4)   |                 |         | NO       |             |           |             |
| [string](#string) | text     | utf8_general_ci |         | YES      | NULL        |           |             |

  
**Description of the fields**

#### <span id="time">time</span>

UNIX Timestamp. To see formatted time you can use this query:

    SELECT FROM_UNIXTIME(`time`);

#### <span id="realm">realm</span>

The ID of the realm. See [realmlist.id](Realmlist#id "Realmlist")

#### <span id="type">type</span>

Log entry type. One from the following table.

|         |             |
|---------|-------------|
| LogType | Description |
| 0       | STRING      |
| 1       | ERROR       |
| 2       | BASIC       |
| 3       | DETAIL      |
| 4       | DEBUG       |
| 5       | CHAR        |
| 6       | WORLD       |
| 7       | RA          |
| 8       | GM          |
| 9       | CRASH       |
| 10      | CHAT        |

#### <span id="string">string</span>

Text of log entry.
