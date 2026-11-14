# pet_name_generation

## Contents

- [id](#id)
- [word](#word)
- [entry](#entry)
- [half](#half)

[← Back to World database](Category_World_database "Category:World database")

This table holds pieces of names (first and last half) that are use for pet name generation.

| Field           | Type                  | Null | Key | Default | Extra          |
|-----------------|-----------------------|------|-----|---------|----------------|
| [id](#id)       | mediumint(8) unsigned | PRI  | NO  |         | auto_increment |
| [word](#word)   | tinytext              |      | NO  |         |                |
| [entry](#entry) | mediumint(8) unsigned |      | NO  | 0       |                |
| [half](#half)   | tinyint(4)            |      | NO  | 0       |                |

\`pet_name_generation\` table rev. 7933

#### <span id="id">id</span>

The ID of the entry. This is an auto increment field and this is an arbitrary number. When adding entries it is best to just let the database pick the next available ID number.

#### <span id="word">word</span>

The name part for this entry.

#### <span id="entry">entry</span>

The entry from [creature_template.entry](Creature_template#entry "Creature template") for the creature that you want this part of the name to be generated for.

#### <span id="half">half</span>

This determines whether this is the first or last half of the name for this entry.

- 0 First half
- 1 Last half
