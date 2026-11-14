# character_gifts

## Contents

- [guid](#guid)
- [item_guid](#item_guid)
- [entry](#entry)
- [flags](#flags)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds data about wrapped/gift items.

| Field                   | Type             | Null | Key | Default | Extra |
|-------------------------|------------------|------|-----|---------|-------|
| [guid](#guid)           | int(20) unsigned | MUL  | NO  | 0       |       |
| [item_guid](#item_guid) | int(11) unsigned | PRI  | NO  | 0       |       |
| [entry](#entry)         | int(20) unsigned |      | NO  | 0       |       |
| [flags](#flags)         | int(20) unsigned |      | NO  | 0       |       |

\`character_gifts\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the character. See [characters.guid](Characters#guid "Characters")

#### <span id="item_guid">item_guid</span>

The GUID of the item. See [item_instance.guid](Item_instance#guid "Item instance")

#### <span id="entry">entry</span>

The entry of the item. See [item_template.entry](Item_template#entry "Item template")

#### <span id="flags">flags</span>

*This field has no description yet.*
