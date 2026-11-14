# Lock.dbc

## Contents

- [Structure](#Structure)

[← Back to DBC file list](Category_DBC_files "Category:DBC files")

This dbc contains the various locks used on gameobjects, and the skills and items sometimes needed to open them. For the purposes of this wiki article, only selected fields will be described.

#### <span id="Structure"> Structure </span>

Structure as of patch 2.4.3.

| Field No | Name       | Type | Comment                                                                     |
|----------|------------|------|-----------------------------------------------------------------------------|
| 1        | ID         | Int  |                                                                             |
| 2        | Type       | Int  |                                                                             |
| 10       | Properties | Int  | Item ID if Type = 1, [LockType.dbc](LockType "LockType.dbc") ID is Type = 2 |
| 18       | ReqSkill?  | Int  | Possibly skill lvl                                                          |
