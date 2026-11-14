# mail_external

## Contents

- [id](#id)
- [receiver](#receiver)
- [subject](#subject)
- [message](#message)
- [money](#money)
- [item](#item)
- [item_count](#item_count)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Entries to this table will be processed into the in-game mail system.

| Field                     | Type                | Null | Key | Default         | Extra          |
|---------------------------|---------------------|------|-----|-----------------|----------------|
| [id](#id)                 | bigint(20) unsigned | PRI  | NO  |                 | auto_increment |
| [receiver](#receiver)     | bigint(20) unsigned |      | NO  |                 |                |
| [subject](#subject)       | varchar(200)        |      | YES | Support Message |                |
| [message](#message)       | varchar(500)        |      | YES | Support Message |                |
| [money](#money)           | bigint(20) unsigned |      | NO  | 0               |                |
| [item](#item)             | bigint(20) unsigned |      | NO  | 0               |                |
| [item_count](#item_count) | bigint(20) unsigned |      | NO  | 0               |                |

\`mail_external\` table rev. 7933

#### <span id="id">id</span>

Unique row identifier - Auto-generated.

#### <span id="receiver">receiver</span>

character.guid of party to receive message. See [characters.guid](Characters#guid "Characters")

#### <span id="subject">subject</span>

Subject Text

#### <span id="message">message</span>

Message Text

#### <span id="money">money</span>

Money to include with message (in copper).

#### <span id="item">item</span>

item_template.entry of Item to attach to message. See [item_template.entry](Item_template#entry "Item template")

#### <span id="item_count">item_count</span>

Number of items in stack to attach to message.
