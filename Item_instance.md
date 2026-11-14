# item_instance

## Contents

- [guid](#guid)
- [owner_guid](#owner_guid)
- [data](#data)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds individual item instance information for all items currently equipped in some kind of character bag or bank, in auctionhouses, in guild banks or in mails.

| Field                     | Type             | Null | Key | Default | Extra |
|---------------------------|------------------|------|-----|---------|-------|
| [guid](#guid)             | int(11) unsigned | PRI  | NO  | 0       |       |
| [owner_guid](#owner_guid) | int(11) unsigned | MUL  | NO  | 0       |       |
| [data](#data)             | longtext         |      | YES |         |       |

\`item_instance\` table rev. 7933

#### <span id="guid">guid</span>

The GUID of the item. This number is unique for each item instance.

#### <span id="owner_guid">owner_guid</span>

The GUID of the character who has ownership of this item. See [characters.guid](Characters#guid "Characters")

#### <span id="data">data</span>

Much like the data field in the character table, this field has many number fields all separated by a space which contain specific individual item information like any enchantments applied to the item, etc.

| Index | Value Name                      | Comments                                                                                                               |
|-------|---------------------------------|------------------------------------------------------------------------------------------------------------------------|
| 0     | OBJECT_FIELD_GUID               | Item GUID                                                                                                              |
| 2     | OBJECT_FIELD_TYPE               | Should be 3 (TYPE_OBJECT + TYPE_ITEM)                                                                                  |
| 3     | OBJECT_FIELD_ENTRY              | Item template [entry](Item_template#entry "Item template")                                                             |
| 4     | OBJECT_FIELD_SCALE_X            | 1.0                                                                                                                    |
| 5     | OBJECT_FIELD_PADDING            |                                                                                                                        |
| 6     | ITEM_FIELD_OWNER                | Same value as [owner_guid](#owner_guid)                                                                                |
| 8     | ITEM_FIELD_CONTAINED            | If the item is in a bag, the GUID of the bag item; otherwise owner GUID.                                               |
| 10    | ITEM_FIELD_CREATOR              | [GUID](Characters#guid "Characters") of character who created the item.                                                |
| 12    | ITEM_FIELD_GIFTCREATOR          | [GUID](Characters#guid "Characters") of character who created the [item](Character_gifts#item_guid "Character gifts"). |
| 14    | ITEM_FIELD_STACK_COUNT          | Current number of item copies in the stack.                                                                            |
| 15    | ITEM_FIELD_DURATION             |                                                                                                                        |
| 16    | ITEM_FIELD_SPELL_CHARGES        |                                                                                                                        |
| 21    | ITEM_FIELD_FLAGS                |                                                                                                                        |
| 22    | ITEM_FIELD_ENCHANTMENT          |                                                                                                                        |
| 55    | ITEM_FIELD_PROPERTY_SEED        | Also called ITEM_FIELD_SUFFIX_FACTOR                                                                                   |
| 56    | ITEM_FIELD_RANDOM_PROPERTIES_ID |                                                                                                                        |
| 57    | ITEM_FIELD_ITEM_TEXT_ID         | [Text id](Item_text#id "Item text") used and shown by the item.                                                        |
| 58    | ITEM_FIELD_DURABILITY           | Current item durability.                                                                                               |
| 59    | ITEM_FIELD_MAXDURABILITY        | Maximum item durability.                                                                                               |
