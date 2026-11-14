# saved_variables

## Contents

- [NextArenaPointDistributionTime](#NextArenaPointDistributionTime)
- [HeroicQuest](#HeroicQuest)
- [NormalQuest](#NormalQuest)
- [CookingQuest](#CookingQuest)
- [FishingQuest](#FishingQuest)
- [PVPAlliance](#PVPAlliance)
- [PVPHorde](#PVPHorde)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

| Field                                                             | Type                | Null | Key | Default | Extra |
|-------------------------------------------------------------------|---------------------|------|-----|---------|-------|
| [NextArenaPointDistributionTime](#NextArenaPointDistributionTime) | bigint(40) unsigned |      | NO  | 0       |       |
| [HeroicQuest](#HeroicQuest)                                       | int(5) unsigned     |      | NO  | 0       |       |
| [NormalQuest](#NormalQuest)                                       | int(5) unsigned     |      | NO  | 0       |       |
| [CookingQuest](#CookingQuest)                                     | int(5) unsigned     |      | NO  | 0       |       |
| [FishingQuest](#FishingQuest)                                     | int(5) unsigned     |      | NO  | 0       |       |
| [PVPAlliance](#PVPAlliance)                                       | int(5) unsigned     |      | NO  | 0       |       |
| [PVPHorde](#PVPHorde)                                             | int(5) unsigned     |      | NO  | 0       |       |

\`saved_variables\` table rev. 7933

#### <span id="NextArenaPointDistributionTime">NextArenaPointDistributionTime</span>

Time when next Arena points distribution will be made. In Timestamp.

#### <span id="HeroicQuest">HeroicQuest</span>

[Entry](Quest_template#entry "Quest template") of daily Heroic quest which is available today.

#### <span id="NormalQuest">NormalQuest</span>

[Entry](Quest_template#entry "Quest template") of daily Normal quest which is available today.

#### <span id="CookingQuest">CookingQuest</span>

[Entry](Quest_template#entry "Quest template") of daily Cooking quest which is available today.

#### <span id="FishingQuest">FishingQuest</span>

[Entry](Quest_template#entry "Quest template") of daily Fishing quest which is available today.

#### <span id="PVPAlliance">PVPAlliance</span>

[Entry](Quest_template#entry "Quest template") of daily Battleground quest which is available today for Alliance. It should be the equivalent of Horde quest

#### <span id="PVPHorde">PVPHorde</span>

[Entry](Quest_template#entry "Quest template") of daily Heroic quest which is available today for Horde. It should be the equivalent of Alliance quest.
