# Spell.dbc

## Contents

- [Structure](#Structure)
- [Old information](#Old_information)

[← Back to DBC file list](Category_DBC_files "Category:DBC files")

This dbc contains extensive information about spells. For the purpose of this Wiki, only selected fields are listed.

#### <span id="Structure"> Structure </span>

Structure as of patch 2.4.3.

| Field No | Name        | Type   | Comment                     |
|----------|-------------|--------|-----------------------------|
| 1        | ID          | Int    | Spell ID                    |
| 128      | Name        | String | Spell Name                  |
| 145      | Rank        | String | Spell Rank (or Racial flag) |
| 162      | Description | String | Additional descriptive text |
| 179      | Description | String | Additional descriptive text |

Most other fields are unknown at this time, since no analysis of the DBC at this version has been found.

#### <span id="Old_information"> Old information </span>

Structure as of patch 1.12.1.

| Field No | Name            | Type   | Comment                                                                                                |
|----------|-----------------|--------|--------------------------------------------------------------------------------------------------------|
| 1        | ID              | Int    | Spell ID                                                                                               |
| 76       | Dmg Dice 1      | Int    | Spell Effect 1: damage on spell cast, or heal, or per tic.                                             |
| 77       | Dmg Dice 1      | Int    | Spell Effect 2: damage on spell cast min/max, or heal, or yards of effect ex. "knock backs".           |
| 78       | Dmg Dice 1      | Int    | Spell Effect 3: damage on spell cast max, is usually used for mods though ex. "Reduced Dmg Done -53%". |
| 117      | Icon            | String | Spell Icon found in Spellicon.dbc                                                                      |
| 120      | Name of Spell   | String | Displayed Name ex. "Renew".                                                                            |
| 138      | Effect of Spell | String | Displayed Effect ex. "Spell Damage received is reduced \$s1".                                          |
| 147      | Buff/Debuff     | String | Displayed Buff/Debuff ex. "Dazed.".                                                                    |

All information has been found by Falkaga by experimentation and is 99.9% accurate.

Below are examples where the Damage Dice are mixed around.

*Spell ID: 1949*

**Hellfire:**

**Dmg Dice 1:** -XXX Health of caster per tic on Channeling.

**Dmg Dice 2:** XXXX Damage Min per tic.

**Dmg Dice 3:** XXXX Damage Max per tic.

*Spell ID: 19393*

**Soul Burn:**

**Dmg Dice 1:** XXXX Damage Min per tic.

**Dmg Dice 2:** None (Silence Effect, but does no damage)

**Dmg Dice 3:** Mod Damage Done -XXX%

*Spell ID: 23331*

**Blast Wave:**

**Dmg Dice 1:** XXXX Damage Min.

**Dmg Dice 2:** Reduce XXX% Run Speed.

**Dmg Dice 3:** Knockback XXX Yards.
