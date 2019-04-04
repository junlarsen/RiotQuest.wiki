# MatchHistory

Collection extension for [MatchHistory](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatchlist).

# Class Synopsis


```php
MatchHistory extends Collection {

    public matches: MatchReferenceList

    public totalGames: int

    public startIndex: int

    public endIndex: int

    public MatchHistory::getMatch( any $id ): MatchReference

    public MatchHistory::getWhereQueue( any $id ): MatchHistory

    public MatchHistory::getWhereChampion( any $id ): MatchHistory

    public MatchHistory::getWhereSeason( any $id ): MatchHistory

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `matches` | `MatchReferenceList` |  Match reference list |
| `totalGames` | `int` |  Total amount of games  |
| `startIndex` | `int` |  Start index in match list |
| `endIndex` | `int` |  End index in match list |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getMatch`  | `any $id` | `MatchReference` | Checks if given match is in this list |
| `getWhereQueue`  | `any $id` | `MatchHistory` | Pulls all matches where Queue is given id |
| `getWhereChampion`  | `any $id` | `MatchHistory` | Pulls all matches where Champion is given id |
| `getWhereSeason`  | `any $id` | `MatchHistory` | Pulls all matches where Season is given id |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

