# account_permissions

## Contents

- [account_id](#account_id)
- [realm_id](#realm_id)
- [permission_mask](#permission_mask)

[← Back to Realm database](Category_Realm_database "Category:Realm database")

This table specifies the gmlevel that a particular account will have on a particular realm.

| Field                               | Type                | Null | Key | Default | Extra |
|-------------------------------------|---------------------|------|-----|---------|-------|
| [account_id](#account_id)           | int(10) unsigned    | PRI  | NO  |         |       |
| [realm_id](#realm_id)               | int(10) unsigned    | PRI  | NO  |         |       |
| [permission_mask](#permission_mask) | bigint(20) unsigned |      | NO  | 1       |       |

\`account_permissions\` table rev. 7933

#### <span id="account_id">account_id</span>

The account ID. See [account.id](Account#id "Account")

#### <span id="realm_id">realm_id</span>

The Realm ID where the access will be available. Setting this value to -1 will result in access to all realms.

#### <span id="permission_mask">permission_mask</span>

The permission mask for specific account.
