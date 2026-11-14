# gossip_menu_option

## Contents

- [menu_id](#menu_id)
- [id](#id)
- [option_icon](#option_icon)
- [option_text](#option_text)
- [option_id](#option_id)
- [npc_option_npcflag](#npc_option_npcflag)
- [action_menu_id](#action_menu_id)
- [action_poi_id](#action_poi_id)
- [action_script_id](#action_script_id)
- [box_coded](#box_coded)
- [box_money](#box_money)
- [box_text](#box_text)
- [cond_1](#cond_1)
- [cond_1_val_1](#cond_1_val_1)
- [cond_1_val_2](#cond_1_val_2)
- [cond_2](#cond_2)
- [cond_2_val_1](#cond_2_val_1)
- [cond_2_val_2](#cond_2_val_2)
- [cond_3](#cond_3)
- [cond_3_val_1](#cond_3_val_1)
- [cond_3_val_2](#cond_3_val_2)

[← Back to World database](Category_World_database "Category:World database")

**The \`gossip_menu_option\` table**

*Schema Last Modified: Rev 494 - Schema Verified: Rev 665*

  
**Structure**

|                                           |              |                 |         |          |             |           |             |
|-------------------------------------------|--------------|-----------------|---------|----------|-------------|-----------|-------------|
| **Field**                                 | **Type**     | **Attributes**  | **Key** | **Null** | **Default** | **Extra** | **Comment** |
| [menu_id](#menu_id)                       | smallint(6)  | unsigned        | PRI     | NO       | 0           |           |             |
| [id](#id)                                 | smallint(6)  | unsigned        | PRI     | NO       | 0           |           |             |
| [option_icon](#option_icon)               | mediumint(8) | unsigned        |         | NO       | 0           |           |             |
| [option_text](#option_text)               | text         | utf8_general_ci |         | YES      | NULL        |           |             |
| [option_id](#option_id)                   | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [npc_option_npcflag](#npc_option_npcflag) | int(10)      | unsigned        |         | NO       | 0           |           |             |
| [action_menu_id](#action_menu_id)         | mediumint(8) | unsigned        |         | NO       | 0           |           |             |
| [action_poi_id](#action_poi_id)           | mediumint(8) | unsigned        |         | NO       | 0           |           |             |
| [action_script_id](#action_script_id)     | mediumint(8) | unsigned        |         | NO       | 0           |           |             |
| [box_coded](#box_coded)                   | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [box_money](#box_money)                   | int(11)      | unsigned        |         | NO       | 0           |           |             |
| [box_text](#box_text)                     | text         | utf8_general_ci |         | YES      | NULL        |           |             |
| [cond_1](#cond_1)                         | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [cond_1_val_1](#cond_2_val_1)             | mediumint(8) | unsigned        |         | NO       | 0           |           |             |
| [cond_1_val_2](#cond_1_val_2)             | mediumint(8) | unsigned        |         | NO       | 0           |           |             |
| [cond_2](#cond_2)                         | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [cond_2_val_1](#cond_2_val_1)             | mediumint(8) | unsigned        |         | NO       | 0           |           |             |
| [cond_2_val_2](#cond_2_val_2)             | mediumint(8) | unsigned        |         | NO       | 0           |           |             |
| [cond_3](#cond_3)                         | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [cond_3_val_1](#cond_3_val_1)             | mediumint(8) | unsigned        |         | NO       | 0           |           |             |
| [cond_3_val_2](#cond_3_val_2)             | mediumint(8) | unsigned        |         | NO       | 0           |           |             |

  
**Description of the fields**

#### <span id="menu_id">menu_id</span>

#### <span id="id">id</span>

#### <span id="option_icon">option_icon</span>

#### <span id="option_text">option_text</span>

#### <span id="option_id">option_id</span>

#### <span id="npc_option_npcflag">npc_option_npcflag</span>

#### <span id="action_menu_id">action_menu_id</span>

#### <span id="action_poi_id">action_poi_id</span>

#### <span id="action_script_id">action_script_id</span>

#### <span id="box_coded">box_coded</span>

#### <span id="box_money">box_money</span>

#### <span id="box_text">box_text</span>

#### <span id="cond_1">cond_1</span>

#### <span id="cond_1_val_1">cond_1_val_1</span>

#### <span id="cond_1_val_2">cond_1_val_2</span>

#### <span id="cond_2">cond_2</span>

#### <span id="cond_2_val_1">cond_2_val_1</span>

#### <span id="cond_2_val_2">cond_2_val_2</span>

#### <span id="cond_3">cond_3</span>

#### <span id="cond_3_val_1">cond_3_val_1</span>

#### <span id="cond_3_val_2">cond_3_val_2</span>
