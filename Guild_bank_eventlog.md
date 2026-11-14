# guild_bank_eventlog

## Contents

- [guildid](#guildid)
- [LogGuid](#LogGuid)
- [LogEntry](#LogEntry)
- [TabId](#TabId)
- [PlayerGuid](#PlayerGuid)
- [ItemOrMoney](#ItemOrMoney)
- [ItemStackCount](#ItemStackCount)
- [DestTabId](#DestTabId)
- [TimeStamp](#TimeStamp)

[← Back to Characters database](Category_Characters_database "Category:Characters database")

| Field                             | Type                | Null | Key | Default | Extra |
|-----------------------------------|---------------------|------|-----|---------|-------|
| [guildid](#guildid)               | int(11) unsigned    | PRI  | NO  | 0       |       |
| [LogGuid](#LogGuid)               | int(11) unsigned    | PRI  | NO  | 0       |       |
| [LogEntry](#LogEntry)             | tinyint(1) unsigned |      | NO  | 0       |       |
| [TabId](#TabId)                   | tinyint(1) unsigned |      | NO  | 0       |       |
| [PlayerGuid](#PlayerGuid)         | int(11) unsigned    | MUL  | NO  | 0       |       |
| [ItemOrMoney](#ItemOrMoney)       | int(11) unsigned    |      | NO  | 0       |       |
| [ItemStackCount](#ItemStackCount) | tinyint(3) unsigned |      | NO  | 0       |       |
| [DestTabId](#DestTabId)           | tinyint(1) unsigned |      | NO  | 0       |       |
| [TimeStamp](#TimeStamp)           | bigint(20) unsigned |      | NO  | 0       |       |

\`guild_bank_eventlog\` table rev. 7933

#### <span id="guildid">guildid</span>

*This field has no description yet.*

#### <span id="LogGuid">LogGuid</span>

*This field has no description yet.*

#### <span id="LogEntry">LogEntry</span>

1 = GUILD_BANK_LOG_DEPOSIT_ITEM

2 = GUILD_BANK_LOG_WITHDRAW_ITEM

3 = GUILD_BANK_LOG_MOVE_ITEM

4 = GUILD_BANK_LOG_DEPOSIT_MONEY

5 = GUILD_BANK_LOG_WITHDRAW_MONEY

6 = GUILD_BANK_LOG_REPAIR_MONEY

7 = GUILD_BANK_LOG_MOVE_ITEM2

8 = GUILD_BANK_LOG_UNK1

9 = GUILD_BANK_LOG_BUY_SLOT

#### <span id="TabId">TabId</span>

*This field has no description yet.*

#### <span id="PlayerGuid">PlayerGuid</span>

*This field has no description yet.*

#### <span id="ItemOrMoney">ItemOrMoney</span>

*This field has no description yet.*

#### <span id="ItemStackCount">ItemStackCount</span>

*This field has no description yet.*

#### <span id="DestTabId">DestTabId</span>

*This field has no description yet.*

#### <span id="TimeStamp">TimeStamp</span>

*This field has no description yet.*
