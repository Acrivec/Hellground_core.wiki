# npc_gossip

## Contents

- [npc_guid](#npc_guid)
- [textid](#textid)

[← Back to World database](Category_World_database "Category:World database")

This table is the link between NPCs and gossip text. When you click on an NPC that says something more than just "Greetings \$N", this is the table that links that NPC to the text.

| Field                 | Type                  | Null | Key | Default | Extra |
|-----------------------|-----------------------|------|-----|---------|-------|
| [npc_guid](#npc_guid) | int(10) unsigned      | PRI  | NO  | 0       |       |
| [textid](#textid)     | mediumint(8) unsigned |      | NO  | 0       |       |

\`npc_gossip\` table rev. 7933

#### <span id="npc_guid">npc_guid</span>

You place the GUID from [creature.guid](Creature#guid "Creature") in this field for the NPC that you want to have gossip.

#### <span id="textid">textid</span>

This is the ID from [npc_text.ID](Npc_text#ID "Npc text") of the text that you want the NPC to say.

  
Now, to get your NPC to actually say something, you need to update [creature_template.npcflag](Creature_template#npcflag "Creature template") with the gossip flag, which is 1.
