# Tutorial:Fix 8076

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td colspan="2"><p><span><strong>Fix tutorial</strong></span><br />
Wildlord Antelarion</p></td>
</tr>
<tr class="even">
<td>Revision:</td>
<td>8076</td>
</tr>
<tr class="odd">
<td>Issue:</td>
<td>#000175</td>
</tr>
<tr class="even">
<td>Difficulty:</td>
<td><a href="Category_Fixing_tutorials_%28easy%29" title="Category:Fixing tutorials (easy)">easy</a></td>
</tr>
<tr class="odd">
<td>Category:</td>
<td>Scripts</td>
</tr>
</tbody>
</table>

**Problem:** [Wildlord Antelarion](http://db.hellground.net/?npc=22127) is supposed to give player replacement [Druid Signal](http://db.hellground.net/?item=31763) when player loses orginal one. This npc also offers replacement for other item ([Felsworn Gas Mask](http://db.hellground.net/?item=31366)) for other quest, problem is: no matter if player chooses option to "Restore Druid Signal" or "Restore Felsworn Gas Mask" he receives Felsworn Gas Mask.

## <span id="Step-by-step_solving">Step-by-step solving</span>

**Step 0:** Before starting we at most need to check if report is true (it was).

  
**Step 1:** Where to begin; seems that npc is not doing what he should, so first guess is problem with npc script. Those are sorted by zone, we find Antelarion in [*blades_edge_mountains.cpp*](https://bitbucket.org/_hellground/hellground-core/src/default/src/scripts/scripts/Outland/blades_edge_mountains/blades_edge_mountains.cpp). There are two functions which are needed for "talking" npcs, one which prepares "hello gossip"-things npc say and menu options displayed when first spoken to; and one which is called when player chooses an option. In our case that functions are `GossipHello_npc_wildlord_antelarion(...)` and `GossipSelect_npc_wildlord_antelarion(...)`.

  
**Step 2:** Hello gossip; this function seems fine, it makes npc display some words of greeting, aviable quests, and if needed (if player has certain quests started) two options for restoring item. As we noticed displaying options works well, problem shall be in the other function.

  
**Step 3:** Gossip select; function begins like:

    bool GossipSelect_npc_wildlord_antelarion(Player* player, Creature* creature, uint32 sender, uint32 action){

    uint32 entry = 0;
    if (action == GOSSIP_SENDER_INFO)
        entry = 31366;
    else if (action == GOSSIP_SENDER_INFO +1)
        entry = 31763;

So depending on choosen action we set `entry` value to entry of item we need, this seems well, item ids are correct.

    if (entry != 0)
    {
        ItemPosCountVec dest;
        uint8 msg = player->CanStoreNewItem(NULL_BAG, NULL_SLOT, dest, 31366, 1);
        if (msg == EQUIP_ERR_OK)
        {
            Item* item = player->StoreNewItem(dest, 31366, true);
            player->SendNewItem(item,1,true,false,true);
        }
        player->CLOSE_GOSSIP_MENU();
    }
    return true;

entry is not 0 means we had chosen one of "restore" options, so we get inside this if-clause.

then we check if and where player can store an item with id 31366. If he can then... wait a minute...

  
**Step 4:** Yep, our `entry` is completely unused, someone made a mistake when adding new option to this script. Script always checks for and gives item 31366 which is Felsworn Gas Mask. So solution is simple, replace `31366` with `entry` in `CanStoreNewItem(...)` and `StoreNewItem(...)`

    uint8 msg = player->CanStoreNewItem(NULL_BAG, NULL_SLOT, dest, entry, 1);
    if (msg == EQUIP_ERR_OK)
    {
        Item* item = player->StoreNewItem(dest, entry, true);
        player->SendNewItem(item,1,true,false,true);
    }

## <span id="Summary">Summary</span>

Lesson for today: Everybody makes mistakes. If you screw something up don't worry, making mistakes is also a way of learning, someone will fix it sooner or soon™.
