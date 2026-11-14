# npc_text

## Contents

- [ID](#ID)
- [text0_0-7_0](#text0_0-7_0)
- [text0_1-7_1](#text0_1-7_1)
- [lang0-7](#lang0-7)
- [prob0-7](#prob0-7)
- [em0_0](#em0_0)
- [em0_1-7_1](#em0_1-7_1)
- [em0_2-7_2](#em0_2-7_2)
- [em0_3-7_3](#em0_3-7_3)
- [em0_4-7_4](#em0_4-7_4)
- [em0_5-7_5](#em0_5-7_5)

[← Back to World database](Category_World_database "Category:World database")

**The \`npc_text\` table**

This table contains the texts that are used for gossip. More research needs to be done on this table.

*Schema Last Modified: TC1-1828 - Schema Verified: Rev 665*

  
**Structure**

|                         |              |                 |         |          |             |           |             |
|-------------------------|--------------|-----------------|---------|----------|-------------|-----------|-------------|
| **Field**               | **Type**     | **Attributes**  | **Key** | **Null** | **Default** | **Extra** | **Comment** |
| [ID](#ID)               | mediumint(8) | unsigned        | PRI     | NO       | 0           |           |             |
| [text0_0](#text0_0-7_0) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [text0_1](#text0_1-7_1) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [lang0](#lang0-7)       | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [prob0](#prob0-7)       | float        | signed          |         | NO       | 0           |           |             |
| [em0_0](#em0_0-7_0)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em0_1](#em0_1-7_1)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em0_2](#em0_2-7_2)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em0_3](#em0_3-7_3)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em0_4](#em0_4-7_4)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em0_5](#em0_5-7_5)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [text1_0](#text0_0-7_0) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [text1_1](#text0_1-7_1) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [lang1](#lang0-7)       | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [prob1](#prob0-7)       | float        | signed          |         | NO       | 0           |           |             |
| [em1_0](#em0_0-7_0)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em1_1](#em0_1-7_1)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em1_2](#em0_2-7_2)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em1_3](#em0_3-7_3)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em1_4](#em0_4-7_4)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em1_5](#em0_5-7_5)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [text2_0](#text0_0-7_0) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [text2_1](#text0_1-7_1) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [lang2](#lang0-7)       | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [prob2](#prob0-7)       | float        | signed          |         | NO       | 0           |           |             |
| [em2_0](#em0_0-7_0)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em2_1](#em0_1-7_1)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em2_2](#em0_2-7_2)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em2_3](#em0_3-7_3)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em2_4](#em0_4-7_4)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em2_5](#em0_5-7_5)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [text3_0](#text0_0-7_0) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [text3_1](#text0_1-7_1) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [lang3](#lang0-7)       | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [prob3](#prob0-7)       | float        | signed          |         | NO       | 0           |           |             |
| [em3_0](#em0_0-7_0)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em3_1](#em0_1-7_1)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em3_2](#em0_2-7_2)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em3_3](#em0_3-7_3)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em3_4](#em0_4-7_4)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em3_5](#em0_5-7_5)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [text4_0](#text0_0-7_0) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [text4_1](#text0_1-7_1) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [lang4](#lang0-7)       | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [prob4](#prob0-7)       | float        | signed          |         | NO       | 0           |           |             |
| [em4_0](#em0_0-7_0)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em4_1](#em0_1-7_1)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em4_2](#em0_2-7_2)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em4_3](#em0_3-7_3)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em4_4](#em0_4-7_4)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em4_5](#em0_5-7_5)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [text5_0](#text0_0-7_0) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [text5_1](#text0_1-7_1) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [lang5](#lang0-7)       | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [prob5](#prob0-7)       | float        | signed          |         | NO       | 0           |           |             |
| [em5_0](#em0_0-7_0)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em5_1](#em0_1-7_1)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em5_2](#em0_2-7_2)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em5_3](#em0_3-7_3)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em5_4](#em0_4-7_4)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em5_5](#em0_5-7_5)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [text6_0](#text0_0-7_0) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [text6_1](#text0_1-7_1) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [lang6](#lang0-7)       | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [prob6](#prob0-7)       | float        | signed          |         | NO       | 0           |           |             |
| [em6_0](#em0_0-7_0)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em6_1](#em0_1-7_1)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em6_2](#em0_2-7_2)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em6_3](#em0_3-7_3)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em6_4](#em0_4-7_4)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em6_5](#em0_5-7_5)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [text7_0](#text0_0-7_0) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [text7_1](#text0_1-7_1) | longtext     | utf8_general_ci |         | YES      | NULL        |           |             |
| [lang7](#lang0-7)       | tinyint(3)   | unsigned        |         | NO       | 0           |           |             |
| [prob7](#prob0-7)       | float        | signed          |         | NO       | 0           |           |             |
| [em7_0](#em0_0-7_0)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em7_1](#em0_1-7_1)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em7_2](#em0_2-7_2)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em7_3](#em0_3-7_3)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em7_4](#em0_4-7_4)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |
| [em7_5](#em0_5-7_5)     | smallint(5)  | unsigned        |         | NO       | 0           |           |             |

  
**Description of the fields**

#### <span id="ID">ID</span>

This is the ID of the text entry. This ID comes from WDB cache.

#### <span id="text0_0-7_0">text0_0-7_0</span>

Is this the first choice of locale 0?

#### <span id="text0_1-7_1">text0_1-7_1</span>

Second choice?

#### <span id="lang0-7">lang0-7</span>

The language of the text in game (post list of possible values)

#### <span id="prob0-7">prob0-7</span>

This is the probability that the NPC will say this text

#### <span id="em0_0">em0_0</span>

Emote on greet?

#### <span id="em0_1-7_1">em0_1-7_1</span>

Emote on ?

#### <span id="em0_2-7_2">em0_2-7_2</span>

Emote on ?

#### <span id="em0_3-7_3">em0_3-7_3</span>

Emote on ?

#### <span id="em0_4-7_4">em0_4-7_4</span>

Emote on ?

#### <span id="em0_5-7_5">em0_5-7_5</span>

Emote on ?
