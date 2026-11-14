# Reserved name

**The \`reserved_name\` table**

This table serves as a simple list of names that players (gmlevel == 0) cannot use when naming their characters.

*Schema Last Modified: TC1-1828 - Schema Verified: Rev 665*

  
**Structure**

|               |             |                 |         |          |             |           |             |
|---------------|-------------|-----------------|---------|----------|-------------|-----------|-------------|
| **Field**     | **Type**    | **Attributes**  | **Key** | **Null** | **Default** | **Extra** | **Comment** |
| [name](#name) | varchar(12) | utf8_general_ci | PRI     | NO       | NULL        |           |             |

  
**Description of the fields**

#### <span id="name">name</span>

The name that cannot be used by players when naming characters.
