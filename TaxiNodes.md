# TaxiNodes.dbc

## Contents

- [Structure](#Structure)

[← Back to DBC file list](Category_DBC_files "Category:DBC files")

This dbc contains extensive name and location data for flight nodes. This information is used when clicking on a flight master. Selected fields have been described for the purpose of this Wiki. Much of the remaining data is of unknown purpose at this time.

#### <span id="Structure"> Structure </span>

Structure as of patch 2.4.3.

| Field No | Name   | Type   | Comment                                  |
|----------|--------|--------|------------------------------------------|
| 1        | ID     | Int    |                                          |
| 2        | Map ID | Int    | Reference to [Map.dbc](Map "Map.dbc") ID |
| 3        | X      | Float  | X Coordinate                             |
| 4        | Y      | Float  | Y Coordinate                             |
| 5        | Z      | Float  | Z Coordinate                             |
| 6        | Name   | String | Location Name                            |
