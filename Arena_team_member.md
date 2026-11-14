# arena_team_member

## Contents

- [arenateamid](#arenateamid)
- [guid](#guid)
- [played_week](#played_week)
- [wons_week](#wons_week)
- [played_season](#played_season)
- [wons_season](#wons_season)
- [personal_rating](#personal_rating)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Holds data for every particular team member.

| Field                               | Type             | Null | Key | Default | Extra |
|-------------------------------------|------------------|------|-----|---------|-------|
| [arenateamid](#arenateamid)         | int(10) unsigned | PRI  | NO  | 0       |       |
| [guid](#guid)                       | int(10) unsigned | PRI  | NO  | 0       |       |
| [played_week](#played_week)         | int(10) unsigned |      | NO  | 0       |       |
| [wons_week](#wons_week)             | int(10) unsigned |      | NO  | 0       |       |
| [played_season](#played_season)     | int(10) unsigned |      | NO  | 0       |       |
| [wons_season](#wons_season)         | int(10) unsigned |      | NO  | 0       |       |
| [personal_rating](#personal_rating) | int(10) unsigned |      | NO  | 0       |       |

\`arena_team_member\` table rev. 7933

#### <span id="arenateamid">arenateamid</span>

ID of arena team. (Matches [arenateam.arenateamid](Arena_team#arenateamid "Arena team") field)

#### <span id="guid">guid</span>

Player's GUID from [characters.guid](Characters#guid "Characters").

#### <span id="played_week">played_week</span>

Number of games played this week.

#### <span id="wons_week">wons_week</span>

Number of games won this week.

#### <span id="played_season">played_season</span>

Number of games played this season.

#### <span id="wons_season">wons_season</span>

Number of games won this season.

#### <span id="personal_rating">personal_rating</span>

Personal rating of a specified member.
