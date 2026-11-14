# character_bgcoord

## Contents

- [guid](#guid)
- [bgid](#bgid)
- [bgteam](#bgteam)
- [bgmap](#bgmap)
- [bgx](#bgx)
- [bgy](#bgy)
- [bgz](#bgz)
- [bgo](#bgo)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table is used to save character data for battlegrounds.

| Field             | Type             | Null | Key | Default | Extra |
|-------------------|------------------|------|-----|---------|-------|
| [guid](#guid)     | int(11) unsigned | PRI  | NO  | 0       |       |
| [bgid](#bgid)     | int(10) unsigned |      | NO  | 0       |       |
| [bgteam](#bgteam) | int(10) unsigned |      | NO  | 0       |       |
| [bgmap](#bgmap)   | int(10) unsigned |      | NO  | 0       |       |
| [bgx](#bgx)       | float            |      | NO  | 0       |       |
| [bgy](#bgy)       | float            |      | NO  | 0       |       |
| [bgz](#bgz)       | float            |      | NO  | 0       |       |
| [bgo](#bgo)       | float            |      | NO  | 0       |       |

\`character_bgcoord\` table rev. 7933

#### <span id="guid">guid</span>

Player's GUID - See [characters.guid](Characters#guid "Characters")

#### <span id="bgid">bgid</span>

Battleground ID

#### <span id="bgteam">bgteam</span>

Battleground Team ID

#### <span id="bgmap">bgmap</span>

Map ID (See [Map.dbc](Map "Map.dbc"))

#### <span id="bgx">bgx</span>

BG Entry Location X Coordinate

#### <span id="bgy">bgy</span>

BG Entry Location Y Coordinate

#### <span id="bgz">bgz</span>

BG Entry Location Z Coordinate

#### <span id="bgo">bgo</span>

BG Entry Location Orientation
