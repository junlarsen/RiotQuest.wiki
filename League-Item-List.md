# LeagueItemList

Collection extension for [LeagueItemList](https://developer.riotgames.com/api-methods/#league-v4/GET_getLeagueById).

# Class Synopsis

This is a List Collection. RiotQuest uses list objects over native arrays that way we can append functions to them.

Lists work just like regular arrays, but in addition you can append methods to them.

```php
LeagueItemList extends Collection {

    public LeagueItemList::getWhereWinrateMoreThan( any $percentage ): LeagueItemList

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getWhereWinrateMoreThan`  | `any $percentage` | `LeagueItemList` | Get every user in this league where winrate is over given percentage |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

