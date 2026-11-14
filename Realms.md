# Realms

## Contents

- [realm_id](#realm_id)
- [name](#name)
- [ip_address](#ip_address)
- [port](#port)
- [icon](#icon)
- [flags](#flags)
- [timezone](#timezone)
- [required_permission_mask](#required_permission_mask)
- [population](#population)
- [allowed_builds](#allowed_builds)

[← Back to Realm database](Category_Realm_database "Category:Realm database")

This table sets up information on all available realms. Each row controls a different realm.

| Field                                                 | Type                | Null | Key | Default   | Extra          |
|-------------------------------------------------------|---------------------|------|-----|-----------|----------------|
| [realm_id](#realm_id)                                 | int(10) unsigned    | PRI  | NO  |           | auto_increment |
| [name](#name)                                         | varchar(32)         | UNI  | NO  |           |                |
| [ip_address](#ip_address)                             | varchar(16)         |      | NO  | 127.0.0.1 |                |
| [port](#port)                                         | int(10) unsigned    |      | NO  | 8085      |                |
| [icon](#icon)                                         | tinyint(3) unsigned |      | NO  | 1         |                |
| [flags](#flags)                                       | tinyint(3) unsigned |      | NO  | 6         |                |
| [timezone](#timezone)                                 | tinyint(3) unsigned |      | NO  | 1         |                |
| [required_permission_mask](#required_permission_mask) | bigint(20) unsigned |      | NO  | 1         |                |
| [population](#population)                             | float unsigned      |      | NO  | 0         |                |
| [allowed_builds](#allowed_builds)                     | varchar(64)         |      | NO  | 8606      |                |

\`realms\` table rev. 7933

#### <span id="realm_id">realm_id</span>

The realm ID. This number is unique for every realm and it MUST correlate with the RealmID configuration value in hellgroundcore.conf.

#### <span id="name">name</span>

The name of the realm. This will appear in the realm selection list as well as in the character selection screen.

#### <span id="ip_address">ip_address</span>

The public IP address of the world server. DO NOT use localhost or 127.0.0.1 in this field as this will cause a loop.

#### <span id="port">port</span>

The port that the world server is running on. If all world servers are on the same machine, they will all need to use a different port.

#### <span id="icon">icon</span>

The icon of the realm.

| Icon | Type   |
|------|--------|
| 0    | Normal |
| 1    | PvP    |
| 4    | Normal |
| 6    | RP     |
| 8    | RP PvP |

#### <span id="flags">flags</span>

This is a bitmask, with the following properties available:

| Flag | Description                       |
|------|-----------------------------------|
| 1    | Invalid - Not shown in Realm List |
| 2    | Offline - Set by hellground-realm |
| 4    | Show version and build            |
| 32   | New Players                       |
| 64   | Recommended                       |

  
Some properties may not behave as expected in the 2.4.3 client due to the fact that they use features from later client builds (32 might not have the desired effect, for example).

The flags are ANDed together. For example, if you set a realm to Recommended (64), and if the realm is Offline (2) - the value of realmflags will be 66.

#### <span id="timezone">timezone</span>

The realm timezone, it will be displayed in the tabs of the realmlist

| timezone | displayed name |
|----------|----------------|
| 1        | Development    |
| 2        | United States  |
| 3        | Oceanic        |
| 4        | Latin America  |
| 5        | Tournament     |
| 6        | Korea          |
| 7        | Tournament     |
| 8        | English        |
| 9        | German         |
| 10       | French         |
| 11       | Spanish        |
| 12       | Russian        |
| 13       | Tournament     |
| 14       | Taiwan         |
| 15       | Tournament     |
| 16       | China          |
| 17       | CN1            |
| 18       | CN2            |
| 19       | CN3            |
| 20       | CN4            |
| 21       | CN5            |
| 22       | CN6            |
| 23       | CN7            |
| 24       | CN8            |
| 25       | Tournament     |
| 26       | Test Server    |
| 27       | Tournament     |
| 28       | QA Server      |
| 29       | CN9            |

  

#### <span id="required_permission_mask">required_permission_mask</span>

Required permission mask for accounts to log in to this realm.

#### <span id="population">population</span>

This field is automatically updated at regular intervals and will have the current population. The formula to calculate the value in this field is: playerCount / maxPlayerCount \* 2. In the realm list in-game, the thresholds for low, medium, and high population are ~~0.5, 1.0, and 2.0 respectively~~ 0.01 for low, 0.02 for medium, 0.03 for high.

#### <span id="allowed_builds">allowed_builds</span>

The client builds that can successfully connect and function with this realm.
