# item_enchantment_template

## Contents

- [entry](#entry)
- [ench](#ench)
- [chance](#chance)

[← Back to World database](Category_World_database "Category:World database")

This table holds enchantment chance information for items that should have either a random property or a random suffix attached to them.

| Field             | Type                  | Null | Key | Default | Extra |
|-------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)   | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [ench](#ench)     | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [chance](#chance) | float unsigned        |      | NO  | 0       |       |

\`item_enchantment_template\` table rev. 7933

#### <span id="entry">entry</span>

This field ties in with EITHER [RandomProperty](Item_template#RandomProperty "Item template") OR [RandomSuffix](Item_template#RandomSuffix "Item template") fields in the item_template table. An item cannot have both of those fields set at non-zero values.

#### <span id="ench">ench</span>

The enchantment to apply on the item. If the entry for the current row is used in [RandomProperty](Item_template#RandomProperty "Item template"), then this field points to the ID in ItemRandomProperties.dbc. If the entry is used in [RandomSuffix](Item_template#RandomSuffix "Item template"), then this field points to the ID in ItemRandomSuffix.dbc.

#### <span id="chance">chance</span>

The chance for a random property or suffix to be applied to the item. For each entry in this table, the combined chances of all properties/suffixes need to equal 100 otherwise the item may not get a random enchantment on it.
