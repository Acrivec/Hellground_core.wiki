# account_punishment

## Contents

- [account_id](#account_id)
- [punishment_type_id](#punishment_type_id)
- [punishment_date](#punishment_date)
- [expiration_date](#expiration_date)
- [punished_by](#punished_by)
- [reason](#reason)
- [active](#active)

[← Back to Realm database](Category_Realm_database "Category:Realm database")

This table lists all of the accounts that have been banned along with the date when (or if) the ban will expire.

| Field                                     | Type                | Null | Key | Default | Extra |
|-------------------------------------------|---------------------|------|-----|---------|-------|
| [account_id](#account_id)                 | int(10) unsigned    | PRI  | NO  |         |       |
| [punishment_type_id](#punishment_type_id) | tinyint(3) unsigned | PRI  | NO  |         |       |
| [punishment_date](#punishment_date)       | int(11)             | PRI  | NO  |         |       |
| [expiration_date](#expiration_date)       | int(11)             |      | NO  |         |       |
| [punished_by](#punished_by)               | varchar(45)         |      | NO  |         |       |
| [reason](#reason)                         | varchar(100)        |      | NO  |         |       |
| [active](#active)                         | tinyint(4)          |      | NO  | 1       |       |

\`account_punishment\` table rev. 7933

#### <span id="account_id">account_id</span>

The account ID. See [account.id](Account#id "Account")

#### <span id="punishment_type_id">punishment_type_id</span>

*This field has no description yet.*

#### <span id="punishment_date">punishment_date</span>

The date when the account was banned, in Unix time.

#### <span id="expiration_date">expiration_date</span>

The date when the account will be automatically unbanned, in Unix time. A value less than the current date means, in effect, a permanent ban.

#### <span id="punished_by">punished_by</span>

The character with the rights to the .ban command that banned the account.

#### <span id="reason">reason</span>

The reason for the ban.

#### <span id="active">active</span>

Boolean 0 or 1 controlling if the ban is currently active or not.
