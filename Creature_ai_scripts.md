# creature_ai_scripts

## Contents

- [id](#id)
- [creature_id](#creature_id)
- [event_type](#event_type)
- [event_inverse_phase_mask](#event_inverse_phase_mask)
- [Working with Phases](#Working_with_Phases)
- [Quick Phase Reference](#Quick_Phase_Reference)
  - [event_chance](#event_chance)
  - [event_flags](#event_flags)
  - [event_param1](#event_param1)
  - [event_param2](#event_param2)
  - [event_param3](#event_param3)
  - [event_param4](#event_param4)
  - [action_param1](#action_param1)
  - [action_param1](#action_param1_2)
  - [action_param2](#action_param2)
  - [action_param3](#action_param3)
  - [comment](#comment)

[← Back to World database](Category_World_database "Category:World database")

Event AI Script table.

*This text is from the TC1 wiki, but it is believed to have originated with the ScriptDev2 project.*

| Field                                                 | Type                | Null | Key | Default | Extra          |
|-------------------------------------------------------|---------------------|------|-----|---------|----------------|
| [id](#id)                                             | int(11) unsigned    | PRI  | NO  |         | auto_increment |
| [entryOrGUID](#entryOrGUID)                           | int(11)             |      | NO  | 0       |                |
| [event_type](#event_type)                             | tinyint(5) unsigned |      | NO  | 0       |                |
| [event_inverse_phase_mask](#event_inverse_phase_mask) | int(11)             |      | NO  | 0       |                |
| [event_chance](#event_chance)                         | int(3) unsigned     |      | NO  | 100     |                |
| [event_flags](#event_flags)                           | int(3) unsigned     |      | NO  | 0       |                |
| [event_param1](#event_param1)                         | int(11)             |      | NO  | 0       |                |
| [event_param2](#event_param2)                         | int(11)             |      | NO  | 0       |                |
| [event_param3](#event_param3)                         | int(11)             |      | NO  | 0       |                |
| [event_param4](#event_param4)                         | int(11)             |      | NO  | 0       |                |
| [action1_type](#action1_type)                         | tinyint(5) unsigned |      | NO  | 0       |                |
| [action1_param1](#action1_param1)                     | int(11)             |      | NO  | 0       |                |
| [action1_param2](#action1_param2)                     | int(11)             |      | NO  | 0       |                |
| [action1_param3](#action1_param3)                     | int(11)             |      | NO  | 0       |                |
| [action2_type](#action2_type)                         | tinyint(5) unsigned |      | NO  | 0       |                |
| [action2_param1](#action2_param1)                     | int(11)             |      | NO  | 0       |                |
| [action2_param2](#action2_param2)                     | int(11)             |      | NO  | 0       |                |
| [action2_param3](#action2_param3)                     | int(11)             |      | NO  | 0       |                |
| [action3_type](#action3_type)                         | tinyint(5) unsigned |      | NO  | 0       |                |
| [action3_param1](#action3_param1)                     | int(11)             |      | NO  | 0       |                |
| [action3_param2](#action3_param2)                     | int(11)             |      | NO  | 0       |                |
| [action3_param3](#action3_param3)                     | int(11)             |      | NO  | 0       |                |
| [comment](#comment)                                   | varchar(255)        |      | NO  |         |                |

\`creature_ai_scripts\` table rev. 7933

#### <span id="id">id</span>

Unique Identificator for each script in your database.

#### <span id="creature_id">creature_id</span>

[entry](Creature_template#entry "Creature template") of the creature

#### <span id="event_type">event_type</span>

A list of event types EventAI is able to handle. Each event type has its own specific interpretation of the params that accompany it. Params are always read in the ascending order (from Param1 to Param3). Events will not repeat until the creature exits combat or unless EFLAG_REPEATABLE is set. Some events such as EVENT_T_AGGRO, EVENT_T_DEATH, EVENT_T_SPAWNED, and EVENT_T_EVADE cannot repeat.

See [EventAI reference](EventAI#Reference_Tables "EventAI") for all possible values.

#### <span id="event_inverse_phase_mask"> event_inverse_phase_mask </span>

## <span id="Working_with_Phases"> Working with Phases </span>

Working with phases requires a certain amount of math. You will have to know a few things before we begin.

1.  You should have an idea of how many phases the NPC will have.
2.  You will have to know Binary Addition. Don't worry, I'll show you how to do it.

  
**Binary Addition**

- `0110 = 6 (base 10)`
- `0111 = 7 (base 10)`
- `____ = __`
- `1101 = 13 (base 10)`

  

- `07 06 05 04 03 02 01 00 <-- `**`The place values.`**
- `64 32 16 08 04 02 01 00 <-- `**`Note how it doubles in size.`**` `***`This`***` is what you add.`

`_`

- `_1 __ 1 __ 1`
- `04 + 02 + 01 = 07.`

`_`

- `_1 __ 0 __ 1 __ 1 __ 0 <-- Note how place 1, 2, and 4 are `***`1`***`, but place 3 is not.`
- `08 + 04 + 02 + 01 + 00 = 11.`

`So you add 1, 2, and 8 together to get 11. You do not add the 4, because its bit was a 0. `

\_\_ \_\_ \_\_

**Concept**

The overall concept (not method, just yet!) of a phase, is a "section" of activities that the NPC will act on. Hypothetically speaking, if a boss uses Attack "X" only when above 50% health, and only uses attack "Y" only when below 50% health, the boss will be using two different phases.

The "event_inverse_phase_mask" field is the field controlling phase information. Read the following sentence very carefully and memorize it. *The number in this field represents the phases that this action* ***will not*** *be initiated in,* including up to and less than the NPC's total number of phases. Keep this in the back of your head. The reason for this is because this number also casually tells the script how many phases the NPC has. It's surprisingly ingenious.

  
This is where the Binary Addition comes into play. Suppose your NPC has three phases. It will start off in phase 1. (***\****) It will remain in phase 1 unless specifically told to by Action Types 22, 23, 30, and 31, which control phases mid-game once the script is already running.

***\**** (*I should mention right here that anything with an event_inverse_phase_mask of* ***0*** *will happen in* **all** *phases.*)

Suppose we wanted to have an attack that is only used in the NPC's first phase. You know that the NPC will have three phases. You would set up the attack as usual, but in the event_inverse_phase_mask field, you would put a **6**. Why the six? Let's take a look.

We have three phases. We will represent these like this:

- `_3__2__1__<-- `*`Represents the Phase Number and the bit.`*
- `04 02 01`

Phase 1's bit is 1. Phase 2's bit is 2. Phase 3's bit is 4. (If we had a phase 4, it would be 8, and phase 5 would be 16, etc.) To get *6*, we have added the 2 and the 4 from the 2nd and 3rd phases. As was mentioned above, the number that goes into that field represents the bitmask of the phases that the action will *not* take place in.

## <span id="Quick_Phase_Reference"> Quick Phase Reference </span>

This list is for an easy reference of what phase equates to what number, if you're not very phase-savvy. The **"Value"** column is what goes into the "event_inverse_phase_mask" field. The **"Phase"** column indicates the phase number that the hypothetical mob or boss is in that the event ***WILL*** happen in. This field relies on the next field, the **"Max Phases"** field. That is the amount of total phases the mob has. (I.e. my boss has 2 phases, or my boss has 4 phases.) Then there is a **description** field for any numerical work involved. It is the least important field, and can safely be ignored.

Remember, anything with "0" as a phase will occur in all phases. It is 0 by default.

Again, this is based on the following number patterns:

00 + 01 + 02 + 03 + 04 + 05 + 06 + 07 + 008 - Represents Phases.

00 + 01 + 02 + 04 + 08 + 16 + 32 + 64 + 128 - The numerical representations of those phases.

And, once again, how this works, is:

1.  You look at the total number of phases. Suppose it's 3.
2.  You cover up all the numbers to the right of phase 3, which corresponds to the 04 right below it.
3.  Then you decide which phase you want the event to occur in.
4.  Then you look at *all other phases,* and add up the number beneath them.
5.  The number you come up with goes in the "Value" field below in that chart, and what will go into the event_inverse_phase_mask field.

#### <span id="event_chance">event_chance</span>

Event chance field set the chance which event will occur in %.

#### <span id="event_flags">event_flags</span>

*This field has no description yet.*

#### <span id="event_param1">event_param1</span>

*This field has no description yet.*

#### <span id="event_param2">event_param2</span>

*This field has no description yet.*

#### <span id="event_param3">event_param3</span>

*This field has no description yet.*

#### <span id="event_param4">event_param4</span>

*This field has no description yet.*

#### <span id="action_param1">action_param1</span>

*This field has no description yet.*

#### <span id="action_param1_2">action_param1</span>

Spell ID you wish the creature to use.

#### <span id="action_param2">action_param2</span>

*This field has no description yet.*

#### <span id="action_param3">action_param3</span>

*This field has no description yet.*

#### <span id="comment">comment</span>

*This field has no description yet.*
