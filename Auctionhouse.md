# auctionhouse

## Contents

- [id](#id)
- [auctioneerguid](#auctioneerguid)
- [itemguid](#itemguid)
- [item_template](#item_template)
- [itemowner](#itemowner)
- [buyoutprice](#buyoutprice)
- [time](#time)
- [buyguid](#buyguid)
- [lastbid](#lastbid)
- [startbid](#startbid)
- [deposit](#deposit)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

Contains all information about the currently ongoing auctions in the auction houses. It controls what items are put up for auction and who put it up, who is the highest bidder, etc.

This table is used by HellGroundCore while running and not a table that you would usually edit.

| Field                                           | Type             | Null | Key | Default | Extra |
|-------------------------------------------------|------------------|------|-----|---------|-------|
| [id](#id)                                       | int(11) unsigned | PRI  | NO  | 0       |       |
| [houseid](#houseid)                             | int(11) unsigned |      | NO  | 0       |       |
| [itemguid](#itemguid)                           | int(11) unsigned |      | NO  | 0       |       |
| [item_template](#item_template)                 | int(11) unsigned |      | NO  | 0       |       |
| [item_count](#item_count)                       | int(11) unsigned |      | NO  | 0       |       |
| [item_randompropertyid](#item_randompropertyid) | int(11)          |      | NO  | 0       |       |
| [itemowner](#itemowner)                         | int(11) unsigned |      | NO  | 0       |       |
| [buyoutprice](#buyoutprice)                     | int(11)          |      | NO  | 0       |       |
| [time](#time)                                   | bigint(40)       |      | NO  | 0       |       |
| [buyguid](#buyguid)                             | int(11) unsigned |      | NO  | 0       |       |
| [lastbid](#lastbid)                             | int(11)          |      | NO  | 0       |       |
| [startbid](#startbid)                           | int(11)          |      | NO  | 0       |       |
| [deposit](#deposit)                             | int(11)          |      | NO  | 0       |       |

\`auctionhouse\` table rev. 7933

#### <span id="id">id</span>

Unique identifier for every auction.

#### <span id="auctioneerguid">auctioneerguid</span>

The GUID of the creature where the auction item was added. See [creature.guid](Creature#guid "Creature")

#### <span id="itemguid">itemguid</span>

The GUID of the item that is up for auction. See [item_instance.guid](Item_instance#guid "Item instance")

#### <span id="item_template">item_template</span>

The entry of the item up for auction. See [item_template.entry](Item_template#entry "Item template")

#### <span id="itemowner">itemowner</span>

The GUID of the owner of the item up for auction. See [characters.guid](Characters#guid "Characters")

#### <span id="buyoutprice">buyoutprice</span>

The buyout price of the item in copper. Divide by 100 to get silver and by 100 again to get gold.

#### <span id="time">time</span>

The time when the auction will end, measured in [Unix time](http://en.wikipedia.org/wiki/Unix_time) (number of seconds from 00:00 Jan 1, 1970).

#### <span id="buyguid">buyguid</span>

The GUID of the highest bidder. See [characters.guid](Characters#guid "Characters")

#### <span id="lastbid">lastbid</span>

The amount of copper of the last bid put on the item.

#### <span id="startbid">startbid</span>

The amount of copper of the starting bid.

#### <span id="deposit">deposit</span>

The amount of copper spent on the deposit.
