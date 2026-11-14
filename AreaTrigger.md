# AreaTrigger.dbc

## Contents

- [Structure](#Structure)

[← Back to DBC file list](Category_DBC_files "Category:DBC files")

This dbc defines certain areas on the map that seem to tell the server to fire an event.

#### <span id="Structure">Structure</span>

Structure as of patch 2.4.3.

| Field No | Name  | Type  | Comment                                                            |
|----------|-------|-------|--------------------------------------------------------------------|
| 1        | ID    | Int   | Trigger ID                                                         |
| 2        | MapID | Int   | MapID                                                              |
| 3        | X     | Float | Center Coord X                                                     |
| 4        | Y     | Float | Center Coord Y                                                     |
| 5        | Z     | Float | Center Coord Z                                                     |
| 6        | Size  | Float | Size of Area in Yards - With Center at X,Y,Z                       |
| 7        | Box_X | Float | X Coord - Box_X,Box_Y,Box_Z,Box_O are commonly used when size is 0 |
| 8        | Box_Y | Float | Y Coord                                                            |
| 9        | Box_Z | Float | Z Coord                                                            |
| 10       | Box_O | Float | Orientation                                                        |
