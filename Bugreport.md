# bugreport

## Contents

- [id](#id)
- [type](#type)
- [content](#content)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table stores all the Bug/Suggestion submitted ingame by Players.

| Field               | Type         | Null | Key | Default | Extra          |
|---------------------|--------------|------|-----|---------|----------------|
| [id](#id)           | int(11)      | PRI  | NO  |         | auto_increment |
| [type](#type)       | varchar(255) |      | NO  |         |                |
| [content](#content) | varchar(255) |      | NO  |         |                |

\`bugreport\` table rev. 7933

#### <span id="id">id</span>

Auto generated value when records are inserted by HellGroundCore. This id is just here to be a primary key and eases the data insertion.

#### <span id="type">type</span>

The text description of the type of bug/suggestion.

#### <span id="content">content</span>

The text content of the bug/suggestion.
