# character_pet

## Contents

- [id](#id)
- [entry](#entry)
- [owner](#owner)
- [modelid](#modelid)
- [CreatedBySpell](#CreatedBySpell)
- [PetType](#PetType)
- [level](#level)
- [exp](#exp)
- [Reactstate](#Reactstate)
- [loyaltypoints](#loyaltypoints)
- [loyalty](#loyalty)
- [trainpoint](#trainpoint)
- [name](#name)
- [renamed](#renamed)
- [slot](#slot)
- [curhealth](#curhealth)
- [curmana](#curmana)
- [curhappiness](#curhappiness)
- [savetime](#savetime)
- [resettalents_cost](#resettalents_cost)
- [resettalents_time](#resettalents_time)
- [abdata](#abdata)
- [teachspelldata](#teachspelldata)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds the pet data for each pet summoned by anyone in the game.

| Field                                   | Type                | Null | Key | Default | Extra |
|-----------------------------------------|---------------------|------|-----|---------|-------|
| [id](#id)                               | int(11) unsigned    | PRI  | NO  | 0       |       |
| [entry](#entry)                         | int(11) unsigned    |      | NO  | 0       |       |
| [owner](#owner)                         | int(11) unsigned    | MUL  | NO  | 0       |       |
| [modelid](#modelid)                     | int(11) unsigned    |      | YES | 0       |       |
| [CreatedBySpell](#CreatedBySpell)       | int(11) unsigned    |      | NO  | 0       |       |
| [PetType](#PetType)                     | tinyint(3) unsigned |      | NO  | 0       |       |
| [level](#level)                         | int(11) unsigned    |      | NO  | 1       |       |
| [exp](#exp)                             | int(11) unsigned    |      | NO  | 0       |       |
| [Reactstate](#Reactstate)               | tinyint(1) unsigned |      | NO  | 0       |       |
| [loyaltypoints](#loyaltypoints)         | int(11)             |      | NO  | 0       |       |
| [loyalty](#loyalty)                     | int(11) unsigned    |      | NO  | 0       |       |
| [trainpoint](#trainpoint)               | int(11)             |      | NO  | 0       |       |
| [name](#name)                           | varchar(100)        |      | YES | Pet     |       |
| [renamed](#renamed)                     | tinyint(1) unsigned |      | NO  | 0       |       |
| [slot](#slot)                           | int(11) unsigned    |      | NO  | 0       |       |
| [curhealth](#curhealth)                 | int(11) unsigned    |      | NO  | 1       |       |
| [curmana](#curmana)                     | int(11) unsigned    |      | NO  | 0       |       |
| [curhappiness](#curhappiness)           | int(11) unsigned    |      | NO  | 0       |       |
| [savetime](#savetime)                   | bigint(20) unsigned |      | NO  | 0       |       |
| [resettalents_cost](#resettalents_cost) | int(11) unsigned    |      | NO  | 0       |       |
| [resettalents_time](#resettalents_time) | bigint(20) unsigned |      | NO  | 0       |       |
| [abdata](#abdata)                       | longtext            |      | YES |         |       |
| [teachspelldata](#teachspelldata)       | longtext            |      | YES |         |       |

\`character_pet\` table rev. 7933

#### <span id="id">id</span>

The special pet ID. This is a unique identifier among all pets.

#### <span id="entry">entry</span>

The creature entry of this pet. See [creature_template.entry](Creature_template#entry "Creature template")

#### <span id="owner">owner</span>

The GUID of the pet's owner. See [characters.guid](Characters#guid "Characters")

#### <span id="modelid">modelid</span>

The model ID to use to display the pet.

#### <span id="CreatedBySpell">CreatedBySpell</span>

The ID of the spell that has created this pet. For hunters, this is usually the Tame Beast spell. For warlocks or other classes (mages), it is the spell ID that summoned the creature. See [Spell.dbc](Spell "Spell.dbc") column 1

#### <span id="PetType">PetType</span>

The type of pet that this is. 0 = summoned pet, 1 = tamed pet

#### <span id="level">level</span>

The current level of the pet.

#### <span id="exp">exp</span>

The current experience that this pet has. For summoned pets, this field is always 0.

#### <span id="Reactstate">Reactstate</span>

The current reaction state of the pet (passive, aggressive, etc).

#### <span id="loyaltypoints">loyaltypoints</span>

The current number of loyalty points the pet has. For summoned pets, this field is always 0.

#### <span id="loyalty">loyalty</span>

The current loyalty of the pet. For summoned pets, this field is always 0.

#### <span id="trainpoint">trainpoint</span>

The number of training points that are available for this pet. For summoned pets, this field is always 0.

#### <span id="name">name</span>

The pet's name.

#### <span id="renamed">renamed</span>

Boolean 1 or 0. 1 = Pet has been renamed, 0 = Pet has never been renamed and still uses the same name as the creature that was tamed.

#### <span id="slot">slot</span>

The pet slot that the pet is in. The slot is a number between 0 and 3 inclusive.

#### <span id="curhealth">curhealth</span>

The current pet health at the time it was saved to DB.

#### <span id="curmana">curmana</span>

The current pet mana at the time it was saved to DB.

#### <span id="curhappiness">curhappiness</span>

The current pet happiness.

#### <span id="savetime">savetime</span>

The time when the pet was last saved, in Unix time.

#### <span id="resettalents_cost">resettalents_cost</span>

Holds information about current pet's reset talents cost.

#### <span id="resettalents_time">resettalents_time</span>

Holds information about time left for next pet talent's reset cost reduction,

#### <span id="abdata">abdata</span>

*This field has no description yet.*

#### <span id="teachspelldata">teachspelldata</span>

This field holds IDs of spells that have been taught to this pet, abilities that this pet has.
