# item_text

## Contents

- [id](#id)
- [text](#text)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table is part of the mail system and holds the text information of every letter.

| Field         | Type             | Null | Key | Default | Extra |
|---------------|------------------|------|-----|---------|-------|
| [id](#id)     | int(11) unsigned | PRI  | NO  | 0       |       |
| [text](#text) | longtext         |      | YES |         |       |

\`item_text\` table rev. 7933

#### <span id="id">id</span>

The text entry ID. This number is unique to every text entry in this table.

#### <span id="text">text</span>

The actual text that was sent as mail using the mail system. There are some special messages that are sent through the mail and therefore use this table but have a special format to them:

- Auction won (sent to bidder): "\<owner's GUID as hex\>:\<winning bid in copper\>:\<buyout price in copper\>"
- Auction successful (sent to owner): "\<bidder's GUID as hex\>:\<winning bid in copper\>:0:\<deposit in copper\>:\<auction cut in copper\>"
