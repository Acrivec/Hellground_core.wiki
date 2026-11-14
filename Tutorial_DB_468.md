# Tutorial:DB 468

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td colspan="2"><p><span><strong>Fix tutorial</strong></span><br />
Coilfang Strider - root immunity</p></td>
</tr>
<tr class="even">
<td>Revision:</td>
<td>DB 468</td>
</tr>
<tr class="odd">
<td>Issue:</td>
<td>#000228</td>
</tr>
<tr class="even">
<td>Difficulty:</td>
<td><a href="Category_Fixing_tutorials_%28trivial%29" title="Category:Fixing tutorials (trivial)">trivial</a></td>
</tr>
<tr class="odd">
<td>Category:</td>
<td>NPC</td>
</tr>
</tbody>
</table>

**Problem:** [Coilfang Strider](http://db.hellground.net/?npc=22056), one of Lady Vashj's adds, was immune to all root effects (like druids' Entangling Roots or Netherweave Net).

## <span id="Step-by-step_solving">Step-by-step solving</span>

**Step 0:** Confirm that bug report was right, check all wowhead/wowwiki/wowpedia info about this NPC looking for argument against it.

  
**Step 1:** This bug concerns all Coilfang Striders not a particular one, so we should start searching creature_template table. One of its columns is [mechanic_immune_mask](Creature_template#mechanic_immune_mask "Creature template") which seems to fit our purposes.

  
**Step 2:** We check what immunities does the Coilfang Strider have:

    SELECT `mechanic_immune_mask` FROM `creature_template` WHERE `entry`=22056;

result is 550183867, as a binary number: 100000 11001011 00100011 1**0**111011. According to table reference immunity for root effects is 64, binary 01000000; so we should add this immunity.

  
**Step 3:** Adding on bitmasks should be done by binary operation OR represented by "\|":

    UPDATE `creature_template` SET `mechanic_immune_mask` = `mechanic_immune_mask` | 64 WHERE `entry`=22056;

and this is query which fixes this issue.
