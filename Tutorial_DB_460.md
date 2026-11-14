# Tutorial:DB 460

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td colspan="2"><p><span><strong>Fix tutorial</strong></span><br />
Refreshing mist</p></td>
</tr>
<tr class="even">
<td>Revision:</td>
<td>DB 460</td>
</tr>
<tr class="odd">
<td>Issue:</td>
<td>#000219</td>
</tr>
<tr class="even">
<td>Difficulty:</td>
<td><a href="Category_Fixing_tutorials_%28medium%29" title="Category:Fixing tutorials (medium)">medium</a></td>
</tr>
<tr class="odd">
<td>Category:</td>
<td>NPC</td>
</tr>
</tbody>
</table>

**Problem:** After [Underbog Collosus](http://db.hellground.net/?npc=21251) death there's a chance that blue 'refreshing mist' is spawned. That blue cloud is supposed to regenerate health and mana. This regeneration was broken.

## <span id="Step-by-step_solving">Step-by-step solving</span>

**Step 0:** Site inspection; After appearing at the crime scene (and cursing few minutes until one collosus finally spawns blue mist) we notice that after entering it player gets [Refreshing Mist](http://db.hellground.net/?spell=38730) buff.

  
**Step 1:** Extract all info we can; Spell is casted, great, but for some reason does not heal us nor regenerate mana. We switch to combat log and see multiple entries like *"[Mushrom Spell Effect](http://db.hellground.net/?npc=22335)'s Refreshing Mist heals us for 0"*. Okay, so the effect is triggered properly (buff is casted by some invisible creature, not magicaly by mist itself) but amount of health it gives is calculated wrong.

  
**Step 2:** Find where health gain is calculated; We get more info about spell, it creates Persistent Area Aura which periodicaly regenerates health (SPELL_AURA_OBS_MOD_HEALTH) and mana (SPELL_AURA_OBS_MOD_MANA). Each tick of peiodic aura is done inside `Aura::PeriodicTick()`, there we can find that amount of healing/regeneration (`pdamage`) is in this case equal to `amount`% of player's max HP/Mana, and basicaly `amount = GetModifierValue();`.

  
**Step 3:** Chasing the rabbit; Now we try to follow best shots hoping for finding something. `Aura::GetModifierValue()` function returns us `m_modifier.m_amount * m_stackAmount` which was calculated earlier. Fast search for "m_amount =" leads us to function which set this value: `Aura::SetModifier(...)`. Then we search for "SetModifier" and get to `Aura::Aura(...)`. so our `amount` is derived from the `damage` value in aura constructor.

  
**Step 4:** Geting back to the ground; Just before `Aura::SetModifier(...)` call we can see some debug log output, hopefuly we had debug log active while investigating crime scene (if not we turn it on now and go on hunt again). From debug log entry we get some nice info - damage is equal to 0. Okay, so this was good trace, it seems that if `damage` was equal to 10 then each of mist's ticks should give us 10% of our health. We can confirm this theory eg. by inserting just before `SetModifier(...)` lines like:

    if (m_spellProto->Id == 38730)
        damage = 10;

After compiling this gives us excellent result, mist is refreshing 10% of mana and HP every 2 secs!

  
**Step 5:** Hellgroundification; As for now we managed to "fix" stuff, now lets fix stuff. Such hacky solutions are BAD, really. We don't want to have tons of if'o'logy in our code, so its time to find proper solution. We must find why `damage` is set to 0 and fix it.

  
**Step 6:** Looking for damage; scrolling upwards we get to place where `damage` is calculated:

    int32 damage;
    if (currentBasePoints)
    {
        damage = *currentBasePoints;
        m_currentBasePoints = damage - 1;
    }else{
        m_currentBasePoints = m_spellProto->EffectBasePoints[eff];
        if (caster)
            damage = caster->CalculateSpellDamage(m_spellProto, m_effIndex, m_currentBasePoints, target);
        else
            damage = m_currentBasePoints + 1;
    }

in most cases including ours `currentBasePoints = NULL` (you can believe, search for it in code or simply check using printf). `EffectBasePoints[eff] = 9` this is constant taken from spell, so it seems problem is inside `Unit::CalculateSpellDamage(...)`.

This function calculates how spell damage is scaled by caster level. Our spell is not supposed to have random value, nor should it scale with level (what for? its 70 only instance) so most of the function have no influence in our case. By eliminating every piece that seems unimportant we get to this:

    // hacky formula for lowlvl spells with high spelldmg after spelllevel calc
    if (getLevel() < 13 &&
        GetObjectGuid().IsCreature() &&
        value > int32(GetMaxHealth()*0.09) &&
        !ToCreature()->isTrigger() &&
        GetEntry() != WORLD_TRIGGER &&
        !(GetOwner() && GetOwner()->GetTypeId() == TYPEID_PLAYER))
            value = int32(GetMaxHealth()*0.07);

Our caster npc is that [Mushrom Spell Effect](http://db.hellground.net/?npc=22335), which is a creature, has low level and health, is not a trigger and does not have owner. So! in this place value is set to 0.07 of mushroom HP rounded, which is equal to 0. Bad for us. We either must increase its HP or level, so this if-clause will be skipped.

  
**Step 8:** Checking solution; by simple query we modify npc's level. Then we investigate everything on site again; Yay! We solved another issue, well done folks.

## <span id="Summary">Summary</span>

Query fixing this problem:

    UPDATE `creature_template` SET `minlevel` = '70', `maxlevel` = '70' WHERE `entry` = '22335'
