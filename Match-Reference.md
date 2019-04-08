# MatchReference

Collection extension for [MatchReference](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatchlist).

# Class Synopsis


```php
MatchReference extends Collection {

    public lane: string

    public gameId: double

    public champion: int

    public platformId: string

    public season: int

    public queue: int

    public role: string

    public timestamp: double

    public MatchReference::getChampionIcon( void ): string

    public MatchReference::getChampionName( void ): string

    public MatchReference::getMatch( void ): mixed

    public MatchReference::getRelativeStartTimeMs( void ): int

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `lane` | `string` |  Which lane player player  |
| `gameId` | `double` |  Game ID for game |
| `champion` | `int` |  Champion which player played |
| `platformId` | `string` |  Region game was played on |
| `season` | `int` |  Season game was played in |
| `queue` | `int` |  Queue game was played on |
| `role` | `string` |  Role player player  |
| `timestamp` | `double` |  UNIX timestamp for game end |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getChampionIcon`  | ` void ` | `string` | Get champion icon URL |
| `getChampionName`  | ` void ` | `string` | Get champion name |
| `getMatch`  | ` void ` | `mixed` | Get the current match for this reference |
| `getRelativeStartTimeMs`  | ` void ` | `int` | Get relative time since this game was ended in ms |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

