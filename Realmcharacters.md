# Realmcharacters

**The \`realmcharacters\` table**

This table holds information on the number of characters each account has for each realm.

*Schema Last Modified: Rev 581 - Schema Verified: Rev 665*

  
**Structure**

|                       |            |                |         |          |             |           |             |
|-----------------------|------------|----------------|---------|----------|-------------|-----------|-------------|
| **Field**             | **Type**   | **Attributes** | **Key** | **Null** | **Default** | **Extra** | **Comment** |
| [realmid](#realmid)   | int(11)    | unsigned       | PRI     | NO       | 0           |           |             |
| [acctid](#acctid)     | bigint(20) | unsigned       | PRI     | NO       | NULL        |           |             |
| [numchars](#numchars) | tinyint(3) | unsigned       |         | NO       | 0           |           |             |

  
**Description of the fields**

#### <span id="realmid">realmid</span>

The ID of the realm. See [realmlist.id](Realmlist#id "Realmlist")

#### <span id="acctid">acctid</span>

The account ID. See [account.id](Account#id "Account")

#### <span id="numchars">numchars</span>

The number of characters the account has on the realm.
