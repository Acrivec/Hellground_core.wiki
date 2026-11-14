# ip_banned

## Contents

- [ip](#ip)
- [ban_date](#ban_date)
- [unban_date](#unban_date)
- [banned_by](#banned_by)
- [ban_reason](#ban_reason)

[← Back to Realm database](Category_Realm_database "Category:Realm database")

This table contains all of the banned IPs and the date when (or if) the ban will expire.

| Field                     | Type         | Null | Key | Default | Extra |
|---------------------------|--------------|------|-----|---------|-------|
| [ip](#ip)                 | char(16)     | PRI  | NO  |         |       |
| [ban_date](#ban_date)     | int(11)      | PRI  | NO  |         |       |
| [unban_date](#unban_date) | int(11)      |      | NO  |         |       |
| [banned_by](#banned_by)   | varchar(16)  |      | NO  |         |       |
| [ban_reason](#ban_reason) | varchar(100) |      | NO  |         |       |

\`ip_banned\` table rev. 7933

#### <span id="ip">ip</span>

The IP address that is banned.

#### <span id="ban_date">ban_date</span>

The date when the IP was first banned, in Unix time.

#### <span id="unban_date">unban_date</span>

The date when the IP will be unbanned in Unix time. Any date that is set lower than the current date basically classifies as a permanent ban as it will never auto expire.

#### <span id="banned_by">banned_by</span>

The name of the character that banned the IP. The character should belong to an account with the rights to the .ban command in-game.

#### <span id="ban_reason">ban_reason</span>

The reason given for the IP ban.
