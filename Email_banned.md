# email_banned

## Contents

- [email](#email)
- [ban_date](#ban_date)
- [banned_by](#banned_by)
- [ban_reason](#ban_reason)

[← Back to Realm database](Category_Realm_database "Category:Realm database")

This table contains all of the banned e-mails and the date when (or if) the ban will expire.

| Field                     | Type         | Null | Key | Default | Extra |
|---------------------------|--------------|------|-----|---------|-------|
| [email](#email)           | varchar(50)  | PRI  | NO  |         |       |
| [ban_date](#ban_date)     | int(11)      |      | NO  |         |       |
| [banned_by](#banned_by)   | varchar(16)  |      | NO  |         |       |
| [ban_reason](#ban_reason) | varchar(100) |      | NO  |         |       |

\`email_banned\` table rev. 7933

#### <span id="email">email</span>

The e-mail address that is banned.

#### <span id="ban_date">ban_date</span>

The date when the e-mail was first banned, in Unix time.

#### <span id="banned_by">banned_by</span>

The name of the character that banned the e-mail. The character should belong to an account with the rights to the .ban command in-game.

#### <span id="ban_reason">ban_reason</span>

The reason given for the e-mail ban.
