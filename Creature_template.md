# creature_template

## Contents

- [entry](#entry)
- [heroic_entry](#heroic_entry)
- [KillCredit1](#KillCredit1)
- [KillCredit2](#KillCredit2)
- [modelid_A](#modelid_A)
- [modelid_H](#modelid_H)
- [name](#name)
- [subname](#subname)
- [IconName](#IconName)
- [gossip_menu_id](#gossip_menu_id)
- [minlevel](#minlevel)
- [maxlevel](#maxlevel)
- [minhealth](#minhealth)
- [maxhealth](#maxhealth)
- [minmana](#minmana)
- [maxmana](#maxmana)
- [armor](#armor)
- [faction_A](#faction_A)
- [faction_H](#faction_H)
- [npcflag](#npcflag)
- [speed](#speed)
- [scale](#scale)
- [rank](#rank)
- [mindmg](#mindmg)
- [maxdmg](#maxdmg)
- [dmgschool](#dmgschool)
- [attackpower](#attackpower)
- [baseattacktime](#baseattacktime)
- [rangeattacktime](#rangeattacktime)
- [unit_flags](#unit_flags)
- [dynamicflags](#dynamicflags)
- [family](#family)
- [trainer_type](#trainer_type)
- [trainer_spell](#trainer_spell)
- [class](#class)
- [race](#race)
- [minrangedmg](#minrangedmg)
- [maxrangedmg](#maxrangedmg)
- [rangedattackpower](#rangedattackpower)
- [type](#type)
- [type_flags](#type_flags)
- [lootid](#lootid)
- [pickpocketloot](#pickpocketloot)
- [skinloot](#skinloot)
- [resistance1](#resistance1)
- [resistance2](#resistance2)
- [resistance3](#resistance3)
- [resistance4](#resistance4)
- [resistance5](#resistance5)
- [resistance6](#resistance6)
- [spell1-5](#spell1-5)
- [PetSpellDataId](#PetSpellDataId)
- [mingold](#mingold)
- [maxgold](#maxgold)
- [AIName](#AIName)
- [MovementType](#MovementType)
- [InhabitType](#InhabitType)
- [RacialLeader](#RacialLeader)
- [RegenHealth](#RegenHealth)
- [equipment_id](#equipment_id)
- [mechanic_immune_mask](#mechanic_immune_mask)
- [flags_extra](#flags_extra)
- [ScriptName](#ScriptName)

[← Back to World database](Category_World_database "Category:World database")

This table contains the description of creatures. Each spawned creature is an instance of a template present in this table, this means every creature MUST be defined in this table.

| Field                                         | Type         | Null | Key | Default | Extra |
|-----------------------------------------------|--------------|------|-----|---------|-------|
| [entry](#entry)                               | int(11)      | PRI  | NO  | 0       |       |
| [heroic_entry](#heroic_entry)                 | int(11)      |      | YES |         |       |
| [KillCredit](#KillCredit)                     | int(11)      |      | YES |         |       |
| [modelid_A](#modelid_A)                       | int(11)      |      | YES |         |       |
| [modelid_A2](#modelid_A2)                     | int(11)      |      | YES |         |       |
| [modelid_H](#modelid_H)                       | int(11)      |      | YES |         |       |
| [modelid_H2](#modelid_H2)                     | int(11)      |      | YES |         |       |
| [name](#name)                                 | varchar(300) |      | YES |         |       |
| [subname](#subname)                           | varchar(300) |      | YES |         |       |
| [IconName](#IconName)                         | varchar(300) |      | YES |         |       |
| [minlevel](#minlevel)                         | tinyint(3)   |      | YES |         |       |
| [maxlevel](#maxlevel)                         | tinyint(3)   |      | YES |         |       |
| [minhealth](#minhealth)                       | double       |      | YES |         |       |
| [maxhealth](#maxhealth)                       | double       |      | YES |         |       |
| [minmana](#minmana)                           | double       |      | YES |         |       |
| [maxmana](#maxmana)                           | double       |      | YES |         |       |
| [armor](#armor)                               | int(11)      |      | YES |         |       |
| [xp_modifier](#xp_modifier)                   | float        |      | NO  | 1       |       |
| [faction_A](#faction_A)                       | int(11)      |      | YES |         |       |
| [faction_H](#faction_H)                       | int(11)      |      | YES |         |       |
| [npcflag](#npcflag)                           | double       |      | YES |         |       |
| [speed](#speed)                               | float        |      | YES |         |       |
| [scale](#scale)                               | float        |      | YES |         |       |
| [rank](#rank)                                 | tinyint(3)   |      | YES |         |       |
| [mindmg](#mindmg)                             | float        |      | YES |         |       |
| [maxdmg](#maxdmg)                             | float        |      | YES |         |       |
| [dmgschool](#dmgschool)                       | tinyint(4)   |      | YES |         |       |
| [attackpower](#attackpower)                   | double       |      | YES |         |       |
| [baseattacktime](#baseattacktime)             | double       |      | YES |         |       |
| [rangeattacktime](#rangeattacktime)           | double       |      | YES |         |       |
| [unit_flags](#unit_flags)                     | double       |      | YES |         |       |
| [dynamicflags](#dynamicflags)                 | double       |      | YES |         |       |
| [family](#family)                             | tinyint(4)   |      | YES |         |       |
| [trainer_type](#trainer_type)                 | tinyint(4)   |      | YES |         |       |
| [trainer_spell](#trainer_spell)               | int(11)      |      | YES |         |       |
| [class](#class)                               | tinyint(3)   |      | YES |         |       |
| [race](#race)                                 | tinyint(3)   |      | YES |         |       |
| [minrangedmg](#minrangedmg)                   | float        |      | YES |         |       |
| [maxrangedmg](#maxrangedmg)                   | float        |      | YES |         |       |
| [rangedattackpower](#rangedattackpower)       | int(11)      |      | YES |         |       |
| [type](#type)                                 | tinyint(3)   |      | YES |         |       |
| [type_flags](#type_flags)                     | double       |      | YES |         |       |
| [lootid](#lootid)                             | int(11)      |      | YES |         |       |
| [pickpocketloot](#pickpocketloot)             | int(11)      |      | YES |         |       |
| [skinloot](#skinloot)                         | int(11)      |      | YES |         |       |
| [resistance1](#resistance1)                   | int(11)      |      | YES |         |       |
| [resistance2](#resistance2)                   | int(11)      |      | YES |         |       |
| [resistance3](#resistance3)                   | int(11)      |      | YES |         |       |
| [resistance4](#resistance4)                   | int(11)      |      | YES |         |       |
| [resistance5](#resistance5)                   | int(11)      |      | YES |         |       |
| [resistance6](#resistance6)                   | int(11)      |      | YES |         |       |
| [spell1](#spell1-5)                           | int(11)      |      | YES |         |       |
| [spell2](#spell1-5)                           | int(11)      |      | YES |         |       |
| [spell3](#spell1-5)                           | int(11)      |      | YES |         |       |
| [spell4](#spell1-5)                           | int(11)      |      | YES |         |       |
| [spell5](#spell1-5)                           | int(11)      |      | YES |         |       |
| [PetSpellDataId](#PetSpellDataId)             | int(11)      |      | YES |         |       |
| [mingold](#mingold)                           | int(11)      |      | YES |         |       |
| [maxgold](#maxgold)                           | int(11)      |      | YES |         |       |
| [AIName](#AIName)                             | varchar(192) |      | YES |         |       |
| [MovementType](#MovementType)                 | tinyint(3)   |      | YES |         |       |
| [InhabitType](#InhabitType)                   | tinyint(3)   |      | YES |         |       |
| [RacialLeader](#RacialLeader)                 | tinyint(3)   |      | YES |         |       |
| [RegenHealth](#RegenHealth)                   | tinyint(3)   |      | YES |         |       |
| [equipment_id](#equipment_id)                 | int(11)      |      | YES |         |       |
| [mechanic_immune_mask](#mechanic_immune_mask) | double       |      | YES |         |       |
| [flags_extra](#flags_extra)                   | double       |      | YES |         |       |
| [ScriptName](#ScriptName)                     | varchar(192) |      | YES |         |       |

\`creature_template\` table rev. 7933

#### <span id="entry">entry</span>

Creature's unique id.

#### <span id="heroic_entry">heroic_entry</span>

If not zero, this field refers to an entry of creature_template. If a creature spawned in a heroic instance has the template, it will get the template pointed to by this field instead.

#### <span id="KillCredit1"> KillCredit1 </span>

If this is a kill credit template -- one that is a dummy template that is used when more than one creature can count as a kill in a quest, then this is a link the the fist [entry](#entry) of the creature that could be killed to give quest credit.

#### <span id="KillCredit2"> KillCredit2 </span>

If this is a kill credit template -- one that is a dummy template that is used when more than one creature can count as a kill in a quest, then this is a link the the second [entry](#entry) of the creature that could be killed to give quest credit. If more than two creatures can be killed and count toward a single objective, an EAI or C++ script will be required.

#### <span id="modelid_A">modelid_A</span>

Graphical model that the client applies on this creature when it is on the Alliance side. This is a [creature_model_info.entry](Creature_model_info#entry "Creature model info")

**modelid_A2** is just a second field to store 2 possibilities

#### <span id="modelid_H">modelid_H</span>

Graphical model that the client applies on this creature when it is on the Horde side. This is a [creature_model_info.entry](Creature_model_info#entry "Creature model info")

**modelid_H2** is just a second field to store 2 possibilities

#### <span id="name">name</span>

Base name of the creature.

#### <span id="subname">subname</span>

The subname of the creature that appears in \<\> below the creature's name.

#### <span id="IconName">IconName</span>

Script icon used by guards with directions menu.

#### <span id="gossip_menu_id">gossip_menu_id</span>

#### <span id="minlevel">minlevel</span>

The minimum level of the creature if the creature has a level range.

#### <span id="maxlevel">maxlevel</span>

The maximum level of the creature if the creature has a level range. When added to world, a level in chosen in the specified level range.

#### <span id="minhealth">minhealth</span>

The minimum health of the creature if the creature has variable health.

#### <span id="maxhealth">maxhealth</span>

The maximum health of the creature if the creature has a variable health. When added to world, the health value is chosen in proportion to the level chosen.

#### <span id="minmana">minmana</span>

The miminum mana of the creature if the creature has variable mana.

#### <span id="maxmana">maxmana</span>

The maximum mana of the creature if the creature has variable mana. When added to world, the mana value is chosen in proportion to the level chosen.

#### <span id="armor">armor</span>

The armor value of the creature. It controls how much damage reduction the creature gets from physical attacks.

#### <span id="faction_A">faction_A</span>

The faction if the creature is on the alliance side. See [FactionTemplate.dbc](FactionTemplate "FactionTemplate.dbc"). Just because more than one faction has the same name, the inter-faction relationships can be different.

Note: This field also controls the creature family assistance mechanic. Only creatures with the same faction will assist each other.

#### <span id="faction_H">faction_H</span>

The faction if the creature is on the horde side. See [FactionTemplate.dbc](FactionTemplate "FactionTemplate.dbc"). Just because more than one faction has the same name, the inter-faction relationships can be different.

Note: This field also controls the creature family assistance mechanic. Only creatures with the same faction will assist each other.

#### <span id="npcflag">npcflag</span>

A bitmask that represents what NPC flags the creature has. Each bit controls a different flag and to combine flags, you can add each flag that you want, in effect activating the respective bits.

| Bit       | Flag               | Comment                                                                                                                                                                                                                                     |
|-----------|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1         | Gossip             | If creature has more gossip options, add this flag to bring up a menu.                                                                                                                                                                      |
| 2         | Quest Giver        | Any creature giving or taking quests needs to have this flag.                                                                                                                                                                               |
| 4         | Not used           |                                                                                                                                                                                                                                             |
| 8         | Not Used           |                                                                                                                                                                                                                                             |
| 16        | Trainer            | Allows the creature to have a trainer list to teach spells                                                                                                                                                                                  |
| 32        | Class Trainer      | Specifies the creature as class trainer                                                                                                                                                                                                     |
| 64        | Profession Trainer | Specifies the creature as profession trainer                                                                                                                                                                                                |
| 128       | Vendor             | Any creature selling items needs to have this flag.                                                                                                                                                                                         |
| 256       | Vendor             | Not used by HellGroundCore. Sells ammo. (not sure)                                                                                                                                                                                          |
| 512       | Vendor             | Not used by HellGroundCore. Sells food/drink. (not sure)                                                                                                                                                                                    |
| 1024      | Vendor             | Not used by HellGroundCore. Sells poisons. (not sure)                                                                                                                                                                                       |
| 2048      | Vendor             | Not used by HellGroundCore. Sells reagents. (not sure)                                                                                                                                                                                      |
| 4096      | Repairer           | Creatures with this flag can repair items.                                                                                                                                                                                                  |
| 8192      | Flight Master      | Any creature serving as fly master has this.                                                                                                                                                                                                |
| 16384     | Spirit Healer      | Makes the creature invisible to alive characters and has the resurrect function.                                                                                                                                                            |
| 32768     | Spirit Guide       |                                                                                                                                                                                                                                             |
| 65536     | Innkeeper          | Creatures with this flag can set hearthstone locations.                                                                                                                                                                                     |
| 131072    | Banker             | Creatures with this flag can show the bank                                                                                                                                                                                                  |
| 262144    | Petitioner         |                                                                                                                                                                                                                                             |
| 524288    | Tabard Designer    | Allows the designing of guild tabards.                                                                                                                                                                                                      |
| 1048576   | Battlemaster       | Creatures with this flag port players to battlegrounds.                                                                                                                                                                                     |
| 2097152   | Auctioneer         | Allows creature to display auction list.                                                                                                                                                                                                    |
| 4194304   | Stable Master      | Has the option to stable pets for hunters.                                                                                                                                                                                                  |
| 16777216  | Instantloot        | NPC could be loot immediately without killing, just after clicking on it. More at [MaNGOS forum](http://getmangos.com/community/showthread.php?7532-NPC-Instantly-lootable&p=69998&viewfull=1#post69998) and at Npc_spellclick_spells table |
| 268435456 | Guard              | Creatures with this flag act as guards in cities.                                                                                                                                                                                           |

So if you want an NPC that is a quest giver, a vendor, and can repair you just add the specific flags together: 1 + 2 + 128 + 4096 = 4227.

#### <span id="speed">speed</span>

Controls how fast the creature can move.

#### <span id="scale">scale</span>

If non-zero, this field defines the size of how the model of the creature appears ingame. If zero, it will use default model size taken from the DBC.

#### <span id="rank">rank</span>

The rank of the creature:

| Rank | Name       | Comments                                       |
|------|------------|------------------------------------------------|
| 0    | Normal     |                                                |
| 1    | Elite      | Higher damage, more health, better loot.       |
| 2    | Rare Elite | A rare mob but with elite damage and health.   |
| 3    | World Boss | Highest rank, best loot, longest respawn time. |
| 4    | Rare       | Somewhat better loot, longer respawn time.     |

#### <span id="mindmg">mindmg</span>

Minimum damage the creature deals in melee.

#### <span id="maxdmg">maxdmg</span>

Maximum damage the creature deals in melee.

#### <span id="dmgschool">dmgschool</span>

Creature's melee damage school.

| ID  | Name                |
|-----|---------------------|
| 0   | SPELL_SCHOOL_NORMAL |
| 1   | SPELL_SCHOOL_HOLY   |
| 2   | SPELL_SCHOOL_FIRE   |
| 3   | SPELL_SCHOOL_NATURE |
| 4   | SPELL_SCHOOL_FROST  |
| 5   | SPELL_SCHOOL_SHADOW |
| 6   | SPELL_SCHOOL_ARCANE |

#### <span id="attackpower">attackpower</span>

The attack power for the creature's melee attacks. This field indicates how much dmg is possible to take off from mob, by using -ap or +ap effects.

#### <span id="baseattacktime">baseattacktime</span>

Creature's melee attack time in milliseconds.

#### <span id="rangeattacktime">rangeattacktime</span>

Creature's ranged attack time in milliseconds.

#### <span id="unit_flags">unit_flags</span>

Allows the manual application of unit flags to creatures. Again this is a bitmask field and to apply more than one flag, just add the different numbers. Some possible flags are:

| Flag       | Name                       | Comments                                                                                                             |
|------------|----------------------------|----------------------------------------------------------------------------------------------------------------------|
| 1          | UNIT_FLAG_UNKNOWN7         | Set when unit movement is controlled by server (spline/monster_move packets).                                        |
| 2          | UNIT_FLAG_NON_ATTACKABLE   |                                                                                                                      |
| 4          | UNIT_FLAG_DISABLE_MOVE     |                                                                                                                      |
| 8          | UNIT_FLAG_PVP_ATTACKABLE   | (allow apply pvp rules to attackable state in addition to faction dependent state)                                   |
| 16         | UNIT_FLAG_RENAME           |                                                                                                                      |
| 32         | UNIT_FLAG_RESTING          |                                                                                                                      |
| 64         | UNIT_FLAG_UNKNOWN9         |                                                                                                                      |
| 128        | UNIT_FLAG_NOT_ATTACKABLE_1 | (??) ((UNIT_FLAG_PVP_ATTACKABLE + UNIT_FLAG_NOT_ATTACKABLE_1) is NON_PVP_ATTACKABLE)                                 |
| 256        | UNIT_FLAG_UNKNOWN2         | (2.0.8) (2.4.3, Seems to make the unit unattackable)                                                                 |
| 512        | UNIT_FLAG_UNKNOWN11        |                                                                                                                      |
| 1024       | UNIT_FLAG_LOOTING          | (loot animation)                                                                                                     |
| 2048       | UNIT_FLAG_PET_IN_COMBAT    | (in combat?, 2.0.8)                                                                                                  |
| 4096       | UNIT_FLAG_PVP              | Allows item spells to be casted upon (?)                                                                             |
| 8192       | UNIT_FLAG_SILENCED         | Can't cast spells                                                                                                    |
| 16384      | UNIT_FLAG_UNKNOWN4         | (2.0.8)                                                                                                              |
| 32768      | UNIT_FLAG_UNK_15           | Used by creatures living in water, makes them able to move only under water, autoevade if target moves out of water. |
| 65536      | UNIT_FLAG_UNKNOWN14        |                                                                                                                      |
| 131072     | UNIT_FLAG_PACIFIED         |                                                                                                                      |
| 262144     | UNIT_FLAG_DISABLE_ROTATE   | (stunned, 2.1.1)                                                                                                     |
| 524288     | UNIT_FLAG_IN_COMBAT        |                                                                                                                      |
| 1048576    | UNIT_FLAG_TAXI_FLIGHT      | (disable casting at client side spell not allowed by taxi flight (mounted?), probably used with 0x4 flag)            |
| 2097152    | UNIT_FLAG_DISARMED         | (disable melee spells casting..., "Required melee weapon" added to melee spells tooltip.)                            |
| 4194304    | UNIT_FLAG_CONFUSED         |                                                                                                                      |
| 8388608    | UNIT_FLAG_FLEEING          |                                                                                                                      |
| 16777216   | UNIT_FLAG_UNKNOWN5         | (used in spell Eyes of the Beast for pet...)                                                                         |
| 33554432   | UNIT_FLAG_NOT_SELECTABLE   | Can't be selected by mouse                                                                                           |
| 67108864   | UNIT_FLAG_SKINNABLE        |                                                                                                                      |
| 134217728  | UNIT_FLAG_MOUNT            | (the client seems to handle it perfectly)                                                                            |
| 268435456  | UNIT_FLAG_UNKNOWN17        |                                                                                                                      |
| 536870912  | UNIT_FLAG_UNKNOWN6         | (used in Feing Death spell)                                                                                          |
| 1073741824 | UNIT_FLAG_SHEATHE          |                                                                                                                      |

#### <span id="dynamicflags">dynamicflags</span>

Flags that control visual appearance of the creature.

A few known flags and their use are:

| Flag | Name                      | Comments                                                                    |
|------|---------------------------|-----------------------------------------------------------------------------|
| 1    | UNIT_DYNFLAG_LOOTABLE     |                                                                             |
| 2    | UNIT_DYNFLAG_TRACK_UNIT   |                                                                             |
| 4    | UNIT_DYNFLAG_OTHER_TAGGER | Makes creatures name appear grey (good for simulating dead creatures)       |
| 8    | UNIT_DYNFLAG_ROOTED       |                                                                             |
| 16   | UNIT_DYNFLAG_SPECIALINFO  | Shows creatures basic stats (Health, damage, resistances, tamable).         |
| 32   | UNIT_DYNFLAG_DEAD         | Makes the creature appear dead (this DOES NOT make the creatures name grey) |

#### <span id="family">family</span>

The family this creature belongs to. Only used if [type](#type) is 1 (Beast).

| ID  | Family       | ID  | Family         | ID       | Family             |
|-----|--------------|-----|----------------|----------|--------------------|
| 1   | Wolf         | 15  | Doomguard      | 29       | Nether Ray         |
| 2   | Cat          | 16  | Scorpid        | 30       | Serpent            |
| 3   | Spider       | 17  | Turtle         | 31       | Moth               |
| 4   | Bear         | 18  | Imp            | ***32*** | ***Chimaera***     |
| 5   | Boar         | 19  | Bat            | ***33*** | ***Devilsaur***    |
| 6   | Crocolisk    | 20  | Hyena          | 34       | Ghoul              |
| 7   | Carrion Bird | 21  | Bird of Prey   | ***35*** | ***Silithid***     |
| 8   | Crab         | 22  | Wind Serpent   | ***36*** | ***Worm***         |
| 9   | Gorilla      | 23  | Remote Control | ***37*** | ***Rhino***        |
| 10  | Raptor       | 24  | Felguard       | 38       | Wasp               |
| 11  | Tallstrider  | 25  | Dragonhawk     | ***39*** | ***Core Hound***   |
| 12  | Felhunter    | 26  | Ravager        | ***40*** | ***Spirit Beast*** |
| 13  | Voidwalker   | 27  | Warp Stalker   |          |                    |
| 14  | Succubus     | 28  | Sporebat       |          |                    |

If you want to select only the exotic pets, there is the list: **32, 33, 35, 36, 37, 39, 40** \[exotic ones are highlighted in the table\]

#### <span id="trainer_type">trainer_type</span>

If the NPC is a trainer (has the trainer flag), then this field controls what kind of trainer it is. Both this field and the related field must be filled in for a trainer to work correctly.

| ID  | Type                     | Related Field                                                        | Comments            |
|-----|--------------------------|----------------------------------------------------------------------|---------------------|
| 0   | TRAINER_TYPE_CLASS       | [class](Creature_template#class "Creature template")                 | Trains class spells |
| 1   | TRAINER_TYPE_MOUNTS      | [race](Creature_template#race "Creature template")                   | Trains riding skill |
| 2   | TRAINER_TYPE_TRADESKILLS | [trainer_spell](Creature_template#trainer_spell "Creature template") | Trains professions  |
| 3   | TRAINER_TYPE_PETS        | [class](Creature_template#class "Creature template")                 | Trains pet skills   |

#### <span id="trainer_spell">trainer_spell</span>

If the NPC is a trainer that teaches professions ([trainer_type](Creature_template#trainer_type "Creature template") == 2), then the player must already know the spell ID specified here to be able to talk to this NPC.

#### <span id="class">class</span>

If the NPC is a class trainer or a pet trainer ([trainer_type](Creature_template#trainer_type "Creature template") == 0 or 3), then the player's class must be the same as the value specified here to talk to this trainer. For pet trainers, this value must be 3 (hunter). See [characters.class](Characters#class "Characters")

#### <span id="race">race</span>

If the NPC is a mount trainer ([trainer_type](Creature_template#trainer_type "Creature template") == 1), then the player's race must be the same as the value specified here to talk to this trainer. See [characters.race](Characters#race "Characters")

#### <span id="minrangedmg">minrangedmg</span>

Minimum ranged damage the creature inflicts.

#### <span id="maxrangedmg">maxrangedmg</span>

Maximum range damage the creature inflicts.

#### <span id="rangedattackpower">rangedattackpower</span>

#### <span id="type">type</span>

The type of the creature.

| ID  | Type           |
|-----|----------------|
| 0   | None           |
| 1   | Beast          |
| 2   | Dragonkin      |
| 3   | Demon          |
| 4   | Elemental      |
| 5   | Giant          |
| 6   | Undead         |
| 7   | Humanoid       |
| 8   | Critter        |
| 9   | Mechanical     |
| 10  | Not specified  |
| 11  | Totem          |
| 12  | Non-combat Pet |
| 13  | Gas Cloud      |

#### <span id="type_flags">type_flags</span>

This field can control whether a mob is minable or herbable. If it is either of those two, then the loot given when it is skinned/mined will be stored in the [skinning_loot_template](Loot_Template_tables "Loot Template tables") table. Aside from those two flags, field has no special meaning on the serverside. It will be send to the client in SMSG_CREATURE_QUERY_RESPONSE

Some values provided from the community:

| Flag | Name                       | Comments                                                          |
|------|----------------------------|-------------------------------------------------------------------|
| 1    |                            | Makes the mob tameable (must also be a beast and have family set) |
| 2    | UNIT_FLAG_NOT_ATTACKABLE   |                                                                   |
| 8    | UNIT_FLAG_ATTACKABLE       |                                                                   |
| 128  | UNIT_FLAG_NOT_ATTACKABLE_1 |                                                                   |
| 136  | UNIT_FLAG_NON_PVP_PLAYER   |                                                                   |
| 256  |                            | Makes mob herbable                                                |
| 512  |                            | Makes mob minable                                                 |
| 1024 | UNIT_FLAG_ANIMATION_FROZEN |                                                                   |
| 4096 | UNIT_FLAG_WAR_PLAYER       |                                                                   |

#### <span id="lootid">lootid</span>

The ID of the loot template ID that this creature should use to generate loots. See [creature_loot_template.entry](Loot_Template_tables#entry "Loot Template tables")

#### <span id="pickpocketloot">pickpocketloot</span>

The ID of the pickpocketing loot template that this creature should use to generate pickpocketing loots. See [pickpocketing_loot_template.entry](Loot_Template_tables#entry "Loot Template tables")

#### <span id="skinloot">skinloot</span>

The ID of the skinning loot template that this creature should use to generate skinning loots. See [skinning_loot_template.entry](Loot_Template_tables#entry "Loot Template tables")

#### <span id="resistance1">resistance1</span>

Holy resistance.

#### <span id="resistance2">resistance2</span>

Fire resistance.

#### <span id="resistance3">resistance3</span>

Nature resistance.

#### <span id="resistance4">resistance4</span>

Frost resistance.

#### <span id="resistance5">resistance5</span>

Shadow resistance.

#### <span id="resistance6">resistance6</span>

Arcane resistance.

#### <span id="spell1-5">spell1-5</span>

Spells that are available to the creature.

At this time, these fields are used by core only to populate pet spells if [PetSpellDataId](#PetSpellDataId) is 0

#### <span id="PetSpellDataId">PetSpellDataId</span>

ID linked to CreatureSpellData.dbc 1st column. This dbc contains pet spells (habilities).

#### <span id="mingold">mingold</span>

Minimum money that the creature drops when killed, in copper.

#### <span id="maxgold">maxgold</span>

Maximum money that the creature drops when killed, in copper.

#### <span id="AIName">AIName</span>

Overrides AI used for the creature.

| Name        | Description                                                    |
|-------------|----------------------------------------------------------------|
| NullAI      | Empty AI, creature does nothing.                               |
| AggressorAI | Creature attacks as soon as something is in aggro range.       |
| ReactorAI   | Creature attacks only if aggroed by attack, spell etc.         |
| GuardAI     |                                                                |
| PetAI       | Creature is a pet.                                             |
| TotemAI     | Creature casts spell from field spell1, otherwise like NullAI. |
| EventAI     | Creature uses event based AI.                                  |

#### <span id="MovementType">MovementType</span>

The creature's default movement type.

| ID  | Type                                        |
|-----|---------------------------------------------|
| 0   | Idle; stay in one place                     |
| 1   | Random movement inside the spawndist radius |
| 2   | Waypoint movement                           |

#### <span id="InhabitType">InhabitType</span>

Controls where the creature can move and attack.

| ID  | Type                  |
|-----|-----------------------|
| 1   | Ground only           |
| 2   | Water only            |
| 3   | Both ground and water |
| 4   | Flying                |

#### <span id="RacialLeader">RacialLeader</span>

A flag indicating wheather the creature is a racial leader. Killing racial leaders grants 100 honor.

#### <span id="RegenHealth">RegenHealth</span>

Boolean 1 or 0 controlling if the creature should regenerate its health or not.

#### <span id="equipment_id">equipment_id</span>

The default ID of the equipment that this creature should display. See [creature_equip_template.entry](Creature_equip_template#entry "Creature equip template")

#### <span id="mechanic_immune_mask">mechanic_immune_mask</span>

This makes the creature immune to specific spell natures. See Spell.dbc at row effect_X_mechanic_id.

Uses references from SpellMechanic.dbc.

| Bit   | Type              | Bit       | Type                     |
|-------|-------------------|-----------|--------------------------|
| 1     | MECHANIC_CHARM    | 32768     | MECHANIC_BANDAGE         |
| 2     | MECHANIC_CONFUSED | 65536     | MECHANIC_POLYMORPH       |
| 4     | MECHANIC_DISARM   | 131072    | MECHANIC_BANISH          |
| 8     | MECHANIC_DISTRACT | 262144    | MECHANIC_SHIELD          |
| 16    | MECHANIC_FEAR     | 524288    | MECHANIC_SHACKLE         |
| 32    | MECHANIC_FUMBLE   | 1048576   | MECHANIC_MOUNT           |
| 64    | MECHANIC_ROOT     | 2097152   | MECHANIC_PERSUADE        |
| 128   | MECHANIC_PACIFY   | 4194304   | MECHANIC_TURN            |
| 256   | MECHANIC_SILENCE  | 8388608   | MECHANIC_HORROR          |
| 512   | MECHANIC_SLEEP    | 16777216  | MECHANIC_INVULNERABILITY |
| 1024  | MECHANIC_SNARE    | 33554432  | MECHANIC_INTERRUPT       |
| 2048  | MECHANIC_STUN     | 67108864  | MECHANIC_DAZE            |
| 4096  | MECHANIC_FREEZE   | 134217728 | MECHANIC_DISCOVERY       |
| 8192  | MECHANIC_KNOCKOUT | 268435456 | MECHANIC_IMMUNE_SHIELD   |
| 16384 | MECHANIC_BLEED    | 536870912 | MECHANIC_SAPPED          |

To combine immunities just add values. Immune to everything corresponds to the value 1073741823.

#### <span id="flags_extra">flags_extra</span>

These flags control certain creature specific attributes.

| Bit | Name                                | Description                                                     |
|-----|-------------------------------------|-----------------------------------------------------------------|
| 1   | CREATURE_FLAG_EXTRA_INSTANCE_BIND   | Bounds killer's party to the instance they are in               |
| 2   | CREATURE_FLAG_EXTRA_CIVILIAN        | Makes creature ignore aggro                                     |
| 4   | CREATURE_FLAG_EXTRA_NO_PARRY        | Prohibits creature from parrying                                |
| 8   | CREATURE_FLAG_EXTRA_NO_PARRY_HASTEN | Creatures parries do not speed up its next attack               |
| 16  | CREATURE_FLAG_EXTRA_NO_BLOCK        | Prohibits creature from blocking                                |
| 32  | CREATURE_FLAG_EXTRA_NO_CRUSH        | Prohibits creature from dealing crushing blows                  |
| 64  | CREATURE_FLAG_EXTRA_NO_XP_AT_KILL   | Makes creature reward no XP at kill                             |
| 128 | CREATURE_FLAG_EXTRA_INVISIBLE       | Makes creature invisible for player. Use this for triggers etc. |
| 256 | CREATURE_FLAG_EXTRA_NO_TAUNT        | Makes creature immune to taunt.                                 |
| 512 | CREATURE_FLAG_EXTRA_GHOST           | Makes creature visible only for dead players.                   |

#### <span id="ScriptName">ScriptName</span>

The name of the script that this creature uses, if any. This ties a script from a scripting engine to this creature.
