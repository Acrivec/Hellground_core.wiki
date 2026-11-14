# game_event_model_equip

## Contents

- [guid](#guid)
- [modelid](#modelid)
- [equipment_id](#equipment_id)
- [event](#event)

[← Back to World database](Category_World_database "Category:World database")

Contains all creature instances that need to change display id and/or equipment during defined game events.

| Field                         | Type                  | Null | Key | Default | Extra |
|-------------------------------|-----------------------|------|-----|---------|-------|
| [guid](#guid)                 | int(10) unsigned      | PRI  | NO  | 0       |       |
| [modelid](#modelid)           | mediumint(8) unsigned |      | NO  | 0       |       |
| [equipment_id](#equipment_id) | mediumint(8) unsigned |      | NO  | 0       |       |
| [event](#event)               | smallint(5) unsigned  |      | NO  | 0       |       |

\`game_event_model_equip\` table rev. 7933

#### <span id="guid">guid</span>

Guid of the creature participating in the event ([creature.guid](Creature#guid "Creature"))

#### <span id="modelid">modelid</span>

New model to be used while the event is active (Refers to [creature_model_info.modelid](Creature_model_info#modelid "Creature model info")) Use 0 if only the [equipment](#equipment_id) is to be changed during event.

#### <span id="equipment_id">equipment_id</span>

New equipment to be used during the event (Refers to [creature_equip_template.entry](Creature_equip_template#entry "Creature equip template"))) Use 0 if only the [model](#modelid) is to be changed during event.

#### <span id="event">event</span>

Entry of the event ([game_event.entry](Game_event#entry "Game event"))

- In this table, event entry can only be positive
