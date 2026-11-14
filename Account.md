# account

## Contents

- [account_id](#account_id)
- [username](#username)
- [email](#email)
- [pass_hash](#pass_hash)
- [token_key](#token_key)
- [join_date](#join_date)
- [registration_ip](#registration_ip)
- [expansion_id](#expansion_id)
- [account_state_id](#account_state_id)
- [locale_id](#locale_id)
- [failed_logins](#failed_logins)
- [last_ip](#last_ip)
- [last_local_ip](#last_local_ip)
- [last_login](#last_login)
- [online](#online)
- [opcodes_disabled](#opcodes_disabled)
- [active_flags](#active_flags)
- [client_os_version_id](#client_os_version_id)

[← Back to Realm database](Category_Realm_database "Category:Realm database")

This table holds information on all available accounts.

| Field                                         | Type                | Null | Key | Default             | Extra          |
|-----------------------------------------------|---------------------|------|-----|---------------------|----------------|
| [account_id](#account_id)                     | int(10) unsigned    | PRI  | NO  |                     | auto_increment |
| [username](#username)                         | varchar(16)         | UNI  | NO  |                     |                |
| [email](#email)                               | varchar(50)         |      | NO  |                     |                |
| [pass_hash](#pass_hash)                       | char(40)            |      | NO  |                     |                |
| [token_key](#token_key)                       | varchar(100)        |      | YES |                     |                |
| [join_date](#join_date)                       | timestamp           |      | NO  | CURRENT_TIMESTAMP   |                |
| [registration_ip](#registration_ip)           | varchar(16)         |      | NO  | 0.0.0.0             |                |
| [expansion_id](#expansion_id)                 | tinyint(3) unsigned | MUL  | NO  | 0                   |                |
| [account_state_id](#account_state_id)         | tinyint(3) unsigned | MUL  | NO  | 1                   |                |
| [locale_id](#locale_id)                       | tinyint(3) unsigned |      | NO  | 0                   |                |
| [failed_logins](#failed_logins)               | int(10) unsigned    |      | NO  | 0                   |                |
| [last_ip](#last_ip)                           | varchar(16)         |      | NO  | 0.0.0.0             |                |
| [last_local_ip](#last_local_ip)               | varchar(16)         |      | NO  | 0.0.0.0             |                |
| [last_login](#last_login)                     | timestamp           |      | NO  | 0000-00-00 00:00:00 |                |
| [online](#online)                             | tinyint(3) unsigned |      | NO  | 0                   |                |
| [opcodes_disabled](#opcodes_disabled)         | int(10) unsigned    |      | NO  | 0                   |                |
| [account_flags](#account_flags)               | int(10) unsigned    |      | NO  | 0                   |                |
| [client_os_version_id](#client_os_version_id) | tinyint(3) unsigned | MUL  | NO  | 0                   |                |

\`account\` table rev. 7933

#### <span id="account_id">account_id</span>

The unique account ID.

#### <span id="username">username</span>

The account user name.

#### <span id="email">email</span>

The e-mail address associated with this account.

#### <span id="pass_hash">pass_hash</span>

This field contains the encrypted password. The encryption is SHA1 and is in the following format: username:password. The SQL to create the password (or to compare with the current hash) is:

    SELECT SHA1(CONCAT(UPPER(`username`), ':', UPPER(<pass>)));

#### <span id="token_key">token_key</span>

*This field has no description yet.*

#### <span id="join_date">join_date</span>

The date when the account was created.

#### <span id="registration_ip">registration_ip</span>

The IP used for registration.

#### <span id="expansion_id">expansion_id</span>

Boolean 0 or 1 controlling if the client logged in on the account has any expansions. (For example if client is TBC, but expansion is set to 0, it will not be able to enter Outland etc.)

#### <span id="account_state_id">account_state_id</span>

*This field has no description yet.*

#### <span id="locale_id">locale_id</span>

The locale used by the client logged into this account. If multiple locale data has been configured and added to the world servers, the world servers will return the proper locale strings to the client. See [localization IDs](Localization_lang "Localization lang")

#### <span id="failed_logins">failed_logins</span>

The number of failed logins attempted on the account.

#### <span id="last_ip">last_ip</span>

The last IP used by the person who logged in the account.

#### <span id="last_local_ip">last_local_ip</span>

*This field has no description yet.*

#### <span id="last_login">last_login</span>

The date when the account was last logged into.

#### <span id="online">online</span>

*This field has no description yet.*

#### <span id="opcodes_disabled">opcodes_disabled</span>

*This field has no description yet.*

#### <span id="active_flags">active_flags</span>

*This field has no description yet.*

#### <span id="client_os_version_id">client_os_version_id</span>

*This field has no description yet.*
