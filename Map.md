# Map.dbc

## Contents

- [Structure](#Structure)
- [Valid types](#Valid_types)
- [Content](#Content)

[← Back to DBC file list](Category_DBC_files "Category:DBC files")

This dbc contains extensive data regarding the game maps. For the purposes of this wiki article, only selected data will be included.

#### <span id="Structure"> Structure </span>

Structure as of patch 2.4.3.

| Field No | Name           | Type    |
|----------|----------------|---------|
| 1        | MapID          | Int     |
| 2        | InternalName   | String  |
| 3        | Type           | Int     |
| 4        | IsBattleground | Boolean |
| 5        | DisplayName    | String  |

#### <span id="Valid_types"> Valid types </span>

| ID  | Description |
|-----|-------------|
| 0   | None        |
| 1   | Party       |
| 2   | Raid        |
| 3   | PVP         |
| 4   | Arena       |
| 5+  | None        |

#### <span id="Content"> Content </span>

| Map ID | Internal Name         | Type | IsBattleground | Display Name                          |
|--------|-----------------------|------|----------------|---------------------------------------|
| 0      | Azeroth               | 0    | 0              | Eastern Kingdoms                      |
| 1      | Kalimdor              | 0    | 0              | Kalimdor                              |
| 13     | test                  | 0    | 0              | Testing                               |
| 25     | ScottTest             | 0    | 0              | Scott Test                            |
| 29     | Test                  | 1    | 0              | CashTest                              |
| 30     | PVPZone01             | 3    | 1              | Alterac Valley                        |
| 33     | Shadowfang            | 1    | 0              | Shadowfang Keep                       |
| 34     | StormwindJail         | 1    | 0              | Stormwind Stockade                    |
| 35     | StormwindPrison       | 0    | 0              | \<unused\>StormwindPrison             |
| 36     | DeadminesInstance     | 1    | 0              | Deadmines                             |
| 37     | PVPZone02             | 0    | 1              | Azshara Crater                        |
| 42     | Collin                | 0    | 0              | Collin's Test                         |
| 43     | WailingCaverns        | 1    | 0              | Wailing Caverns                       |
| 44     | Monastery             | 1    | 0              | \<unused\> Monastery                  |
| 47     | RazorfenKraulInstance | 1    | 0              | Razorfen Kraul                        |
| 48     | Blackfathom           | 1    | 0              | Blackfathom Deeps                     |
| 70     | Uldaman               | 1    | 0              | Uldaman                               |
| 90     | GnomeragonInstance    | 1    | 0              | Gnomeregan                            |
| 109    | SunkenTemple          | 1    | 0              | Sunken Temple                         |
| 129    | RazorfenDowns         | 1    | 0              | Razorfen Downs                        |
| 169    | EmeraldDream          | 2    | 0              | Emerald Dream                         |
| 189    | MonasteryInstances    | 1    | 0              | Scarlet Monastery                     |
| 209    | TanarisInstance       | 1    | 0              | Zul'Farrak                            |
| 229    | BlackRockSpire        | 1    | 0              | Blackrock Spire                       |
| 230    | BlackrockDepths       | 1    | 0              | Blackrock Depths                      |
| 249    | OnyxiaLairInstance    | 2    | 0              | Onyxia's Lair                         |
| 269    | CavernsOfTime         | 1    | 0              | Opening of the Dark Portal            |
| 289    | SchoolofNecromancy    | 1    | 0              | Scholomance                           |
| 309    | Zul'gurub             | 2    | 0              | Zul'Gurub                             |
| 329    | Stratholme            | 1    | 0              | Stratholme                            |
| 349    | Mauradon              | 1    | 0              | Maraudon                              |
| 369    | DeeprunTram           | 0    | 0              | Deeprun Tram                          |
| 389    | OrgrimmarInstance     | 1    | 0              | Ragefire Chasm                        |
| 409    | MoltenCore            | 2    | 0              | Molten Core                           |
| 429    | DireMaul              | 1    | 0              | Dire Maul                             |
| 449    | AlliancePVPBarracks   | 0    | 0              | Alliance PVP Barracks                 |
| 450    | HordePVPBarracks      | 0    | 0              | Horde PVP Barracks                    |
| 451    | development           | 0    | 0              | Development Land                      |
| 469    | BlackwingLair         | 2    | 0              | Blackwing Lair                        |
| 489    | PVPZone03             | 3    | 1              | Warsong Gulch                         |
| 509    | AhnQiraj              | 2    | 0              | Ruins of Ahn'Qiraj                    |
| 529    | PVPZone04             | 3    | 1              | Arathi Basin                          |
| 530    | Expansion01           | 0    | 0              | Outland                               |
| 531    | AhnQirajTemple        | 2    | 0              | Ahn'Qiraj Temple                      |
| 532    | Karazahn              | 2    | 0              | Karazhan                              |
| 533    | Stratholme Raid       | 2    | 0              | Naxxramas                             |
| 534    | HyjalPast             | 2    | 0              | The Battle for Mount Hyjal            |
| 540    | HellfireMilitary      | 1    | 0              | Hellfire Citadel: The Shattered Halls |
| 542    | HellfireDemon         | 1    | 0              | Hellfire Citadel: The Blood Furnace   |
| 543    | HellfireRampart       | 1    | 0              | Hellfire Citadel: Ramparts            |
| 544    | HellfireRaid          | 2    | 0              | Magtheridon's Lair                    |
| 545    | CoilfangPumping       | 1    | 0              | Coilfang: The Steamvault              |
| 546    | CoilfangMarsh         | 1    | 0              | Coilfang: The Underbog                |
| 547    | CoilfangDraenei       | 1    | 0              | Coilfang: The Slave Pens              |
| 548    | CoilfangRaid          | 2    | 0              | Coilfang: Serpentshrine Cavern        |
| 550    | TempestKeepRaid       | 2    | 0              | Tempest Keep                          |
| 552    | TempestKeepArcane     | 1    | 0              | Tempest Keep: The Arcatraz            |
| 553    | TempestKeepAtrium     | 1    | 0              | Tempest Keep: The Botanica            |
| 554    | TempestKeepFactory    | 1    | 0              | Tempest Keep: The Mechanar            |
| 555    | AuchindounShadow      | 1    | 0              | Auchindoun: Shadow Labyrinth          |
| 556    | AuchindounDemon       | 1    | 0              | Auchindoun: Sethekk Halls             |
| 557    | AuchindounEthereal    | 1    | 0              | Auchindoun: Mana-Tombs                |
| 558    | AuchindounDraenei     | 1    | 0              | Auchindoun: Auchenai Crypts           |
| 559    | PVPZone05             | 4    | 0              | Nagrand Arena                         |
| 560    | HillsbradPast         | 1    | 0              | The Escape From Durnholde             |
| 562    | bladesedgearena       | 4    | 0              | Blade's Edge Arena                    |
| 564    | BlackTemple           | 2    | 0              | Black Temple                          |
| 565    | GruulsLair            | 2    | 0              | Gruul's Lair                          |
| 566    | NetherstormBG         | 3    | 1              | Eye of the Storm                      |
| 568    | ZulAman               | 2    | 0              | Zul'Aman                              |
| 572    | PVPLordaeron          | 4    | 0              | Ruins of Lordaeron                    |
| 580    | SunwellPlateau        | 2    | 0              | The Sunwell                           |
| 582    | Transport176244       | 0    | 0              | Transport: Rut'theran to Auberdine    |
| 584    | Transport176231       | 0    | 0              | Transport: Menethil to Theramore      |
| 585    | Sunwell5ManFix        | 1    | 0              | Magister's Terrace                    |
| 586    | Transport181645       | 0    | 0              | Transport: Exodar to Auberdine        |
| 587    | Transport177233       | 0    | 0              | Transport: Feathermoon Ferry          |
| 588    | Transport176310       | 0    | 0              | Transport: Menethil to Auberdine      |
| 589    | Transport175080       | 0    | 0              | Transport: Orgrimmar to Grom'Gol      |
| 590    | Transport176495       | 0    | 0              | Transport: Grom'Gol to Undercity      |
| 591    | Transport164871       | 0    | 0              | Transport: Undercity to Orgrimmar     |
| 593    | Transport20808        | 0    | 0              | Transport: Booty Bay to Ratchet       |
| 598    | Sunwell5Man           | 1    | 0              | Sunwell Fix (Unused)                  |
