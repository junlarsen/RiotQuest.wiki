# MatchHistory

Collection extension for [MatchHistory](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatchlist).

# Class Synopsis

```php
MatchHistory extends Collection {

    public matches: MatchReferenceList

    public totalGames: int

    public startIndex: int

    public endIndex: int

    public MatchHistory::findMatch( any $id ): bool

    public MatchHistory::whereQueue( any $id ): array

    public MatchHistory::whereChampion( any $id ): array

    public MatchHistory::whereSeason( any $id ): array

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `matches` | `MatchReferenceList` |  |
| `totalGames` | `int` |  |
| `startIndex` | `int` |  |
| `endIndex` | `int` |  |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `findMatch`  | `any $id` | `bool` | Checks if given match is in this list |
| `whereQueue`  | `any $id` | `array` | Pulls all matches where Queue is given id |
| `whereChampion`  | `any $id` | `array` | Pulls all matches where Champion is given id |
| `whereSeason`  | `any $id` | `array` | Pulls all matches where Season is given id |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

