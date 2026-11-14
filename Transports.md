# transports

## Contents

- [entry](#entry)
- [name](#name)
- [period](#period)

[← Back to World database](Category_World_database "Category:World database")

This table contains all type 15 transports (Boats and Zeppelins). All other transport types have their frame time read from TransportAnimation.dbc.

| Field             | Type                  | Null | Key | Default | Extra |
|-------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)   | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [name](#name)     | text                  |      | YES |         |       |
| [period](#period) | mediumint(8) unsigned |      | NO  | 0       |       |

\`transports\` table rev. 7933

#### <span id="entry">entry</span>

This is entry to be used for this transport from [gameobject_template.entry](Gameobject_template#entry "Gameobject template"). It must be a type 15 game object.

#### <span id="name">name</span>

This is an arbitrary name that is only used to describe this transport entry.

#### <span id="period">period</span>

This is the amount of time that it take for the transport to make one full pass through all the frames in TaxiNode.dbc. When a client change occurs, usually this field must be updated as Blizz changes the speeds of the transports on the official servers. The only known way to get this value is to ride the transports on the official servers and then tweak it until you get the proper value. This values in in milliseconds.
