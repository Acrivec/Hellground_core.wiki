# creature_onkill_reputation

## Contents

- [creature_id](#creature_id)
- [RewOnKillRepFaction](#RewOnKillRepFaction)
- [MaxStanding](#MaxStanding)
- [IsTeamAward](#IsTeamAward)
- [RewOnKillRepValue](#RewOnKillRepValue)
- [TeamDependent](#TeamDependent)

[← Back to World database](Category_World_database "Category:World database")

This table controls the reputation given by creatures when killed by other players.

| Field                                        | Type                  | Null | Key | Default | Extra |
|----------------------------------------------|-----------------------|------|-----|---------|-------|
| [creature_id](#creature_id)                  | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [RewOnKillRepFaction1](#RewOnKillRepFaction) | smallint(6)           |      | NO  | 0       |       |
| [RewOnKillRepFaction2](#RewOnKillRepFaction) | smallint(6)           |      | NO  | 0       |       |
| [MaxStanding1](#MaxStanding)                 | tinyint(4)            |      | NO  | 0       |       |
| [IsTeamAward1](#IsTeamAward)                 | tinyint(4)            |      | NO  | 0       |       |
| [RewOnKillRepValue1](#RewOnKillRepValue)     | mediumint(9)          |      | NO  | 0       |       |
| [MaxStanding2](#MaxStanding)                 | tinyint(4)            |      | NO  | 0       |       |
| [IsTeamAward2](#IsTeamAward)                 | tinyint(4)            |      | NO  | 0       |       |
| [RewOnKillRepValue2](#RewOnKillRepValue)     | mediumint(9)          |      | NO  | 0       |       |
| [TeamDependent](#TeamDependent)              | tinyint(3) unsigned   |      | NO  | 0       |       |

\`creature_onkill_reputation\` table rev. 7933

#### <span id="creature_id">creature_id</span>

The template ID of the creature. See [creature_template.entry](Creature_template#entry "Creature template")

#### <span id="RewOnKillRepFaction">RewOnKillRepFaction</span>

The faction ID of the faction that the player will gain or lose points in. See [Faction.dbc](Faction "Faction.dbc")

#### <span id="MaxStanding">MaxStanding</span>

The maximum standing that the creature will award reputation until. If the player achieves this standing or any other standing higher than this, the creature will not award any reputation.

| ID  | Rank       |
|-----|------------|
| 0   | Hated      |
| 1   | Hostile    |
| 2   | Unfriendly |
| 3   | Neutral    |
| 4   | Friendly   |
| 5   | Honored    |
| 6   | Revered    |
| 7   | Exalted    |

#### <span id="IsTeamAward">IsTeamAward</span>

Boolean 0 or 1 that controls if the player receives the reputation not only to the faction but also the faction team.

- 0: Player receives reputation only for the faction
- 1: Player receives reputation both for the faction and the faction's team

NOTE: The reputation value that the player gains for the team (if the field is 1) is half of the value specified in [RewOnKillRepValue](#RewOnKillRepValue)

#### <span id="RewOnKillRepValue">RewOnKillRepValue</span>

The reputation value that the player gains (or loses if it's negative) by killing the creature.

#### <span id="TeamDependent">TeamDependent</span>

Boolean 0 or 1.

- 0: The creature will give reputation to the any player from both fields (RewOnKillRepFaction1 and RewOnKillRepFaction2) if both fields are non-zero.
- 1: The creature will award alliance players the reputation from RewOnKillRepFaction1 and will award horde players the reputation from RewOnKillRepFaction2
