# arena_team

## Contents

- [arenateamid](#arenateamid)
- [name](#name)
- [captainguid](#captainguid)
- [type](#type)
- [BackgroundColor](#BackgroundColor)
- [EmblemStyle](#EmblemStyle)
- [EmblemColor](#EmblemColor)
- [BorderStyle](#BorderStyle)
- [BorderColor](#BorderColor)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table saves main arena team data, team ID, captain's GUID, type (2v2, 3v3 or 5v5), and visual settings for team.

| Field                               | Type                | Null | Key | Default | Extra |
|-------------------------------------|---------------------|------|-----|---------|-------|
| [arenateamid](#arenateamid)         | int(10) unsigned    | PRI  | NO  | 0       |       |
| [name](#name)                       | char(255)           |      | NO  |         |       |
| [captainguid](#captainguid)         | int(10) unsigned    |      | NO  | 0       |       |
| [type](#type)                       | tinyint(3) unsigned |      | NO  | 0       |       |
| [BackgroundColor](#BackgroundColor) | int(10) unsigned    |      | NO  | 0       |       |
| [EmblemStyle](#EmblemStyle)         | int(10) unsigned    |      | NO  | 0       |       |
| [EmblemColor](#EmblemColor)         | int(10) unsigned    |      | NO  | 0       |       |
| [BorderStyle](#BorderStyle)         | int(10) unsigned    |      | NO  | 0       |       |
| [BorderColor](#BorderColor)         | int(10) unsigned    |      | NO  | 0       |       |

\`arena_team\` table rev. 7933

#### <span id="arenateamid">arenateamid</span>

The unique ID of arena team.

#### <span id="name">name</span>

Name of the team.

#### <span id="captainguid">captainguid</span>

GUID of team's captain. See [characters](Characters "Characters") table for more information.

#### <span id="type">type</span>

2, 3 or 5 which represents 2v2, 3v3 or 5v5 team.

#### <span id="BackgroundColor">BackgroundColor</span>

Coded background color flag of your arena team.

#### <span id="EmblemStyle">EmblemStyle</span>

Emblem (logo) ID of your arena team.

#### <span id="EmblemColor">EmblemColor</span>

Coded emblem color.

#### <span id="BorderStyle">BorderStyle</span>

Boreder style number.

#### <span id="BorderColor">BorderColor</span>

Coded border color.
