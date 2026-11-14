# instance

## Contents

- [id](#id)
- [map](#map)
- [resettime](#resettime)
- [difficulty](#difficulty)
- [data](#data)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

This table holds static information on all current instances that have not yet been reset.

| Field                     | Type                | Null | Key | Default | Extra |
|---------------------------|---------------------|------|-----|---------|-------|
| [id](#id)                 | int(11) unsigned    | PRI  | NO  | 0       |       |
| [map](#map)               | int(11) unsigned    | MUL  | NO  | 0       |       |
| [resettime](#resettime)   | bigint(40)          | MUL  | NO  | 0       |       |
| [difficulty](#difficulty) | tinyint(1) unsigned |      | NO  | 0       |       |
| [data](#data)             | longtext            |      | YES |         |       |

\`instance\` table rev. 7933

#### <span id="id">id</span>

The instance ID. This number is unique to every instance.

#### <span id="map">map</span>

The map ID the instance is in. See [Map.dbc](Map "Map.dbc")

#### <span id="resettime">resettime</span>

The time when the instance will be reset, in Unix time. This field is zero for raid and heroic instances.

#### <span id="difficulty">difficulty</span>

The difficulty of the current instance. 1 = heroic, 0 = normal

#### <span id="data">data</span>

Specific data belonging to the individual instance.
