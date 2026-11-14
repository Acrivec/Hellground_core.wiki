# Tutorial:Fix 8033

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td colspan="2"><p><span><strong>Fix tutorial</strong></span><br />
Lady Vashj - yell spam after death</p></td>
</tr>
<tr class="even">
<td>Revision:</td>
<td>8033</td>
</tr>
<tr class="odd">
<td>Issue:</td>
<td>#000229</td>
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

**Problem:** After death, [Lady Vashj](http://db.hellground.net/?npc=21212) was spamming with yell emotes.

## <span id="Step-by-step_solving">Step-by-step solving</span>

**Step 0:** Not much to do before starting, at most checking if report is true (She was freakin screaming all the time so yep, report was true)

**Step 1:** All boss' scripts are sorted so we easily find our Lady in [*boss_lady_vashj.cpp*](https://bitbucket.org/_hellground/hellground-core/src/default/src/scripts/scripts/Outland/coilfang_resevoir/serpent_shrine/boss_lady_vashj.cpp)

**Step 2:** From bug report we know that emotes she uses are the ones supposed to be yelled on aggro, so we easily guess that our emote ID's are the ones defined as `SAY_AGGRO_1 ... SAY_AGGRO_4` (we can of course check it in database); We search boss' script looking for any appearance of them, we get only one match in `boss_lady_vashjAI::StartEvent()`.

**Step 3:** Yelling when starting event sounds OK, so we need to check when is `StartEvent()` called; we have two matches.

**Step 3a:** `StartEvent()` is called in `EnterCombat(Unit* who)`. It would be strange for dead Vashj to enter combat so this one is less likely to happen, we leave it for now, maybe second try will be more promising.

**Step 3b** `StartEvent()` is called in `MoveInLineOfSight(Unit* who)`. Well now we're going somewhere, each time someone moves near Vashj this function is called, it is also called if NPC is dead, so there should be a check for being dead.

**Step 4:** We take a look on our code:

    void MoveInLineOfSight(Unit *who)
    {
        if (!Intro)
        {
            Intro = true;
            DoScriptText(SAY_INTRO, me);
        }
        if (!CanAttack)
            return;

        if (!who || me->getVictim())
            return;

        if (who->isTargetableForAttack() && who->isInAccessiblePlacefor(me) && me->IsHostileTo(who))
        {
            float attackRadius = me->GetAttackDistance(who);
            if (me->IsWithinDistInMap(who, attackRadius) &&
                me->GetDistanceZ(who) <= CREATURE_Z_ATTACK_RANGE &&
                me->IsWithinLOSInMap(who))
            {
                if(Phase != 2)
                    AttackStart(who);

                if(!me->isInCombat())
                    StartEvent();
            }
        }
    }

before calling `StartEvent()` there are few checks for things like `CanAttack` or `who->isTargetableForAttack()`; We can search those functions looking for any dead check, but we can also add a check ourselves and see if it helps.

**Step 5:** We add a check for NPC being dead,

    if(isDead()) return;

"Where?"-You may ask. Well, answer is anywhere (in this function of course) we are now just trying to solve a problem so it does not necessarily be perfect for now. But basicaly we add simplest checks first, so lets place it for example at beginning. Now we compile our core and check it up.

## <span id="Summary">Summary</span>

Adding check seems to fix problem, so we can simply commit it. We can also try to find a better way to do it, for example `if (!CanAttack) return; if (isDead()) return;` can be written as `if (!CanAttack || isDead()) return;`. Other possibility is to set `CanAttack` to false when dying, but this will require further investigation about what `CanAttack` is used for; when, why is it changed and if it is even possible to simply use this value.
