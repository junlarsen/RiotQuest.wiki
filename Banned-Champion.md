# BannedChampion

Collection extension for [BannedChampion](https://developer.riotgames.com/api-methods/#spectator-v4/GET_getFeaturedGames).

# Class Synopsis


```php
BannedChampion extends Collection {

    public pickTurn: int

    public championId: double

    public teamId: double

    public BannedChampion::getChampionIcon( void ): string

    public BannedChampion::getChampionName( void ): string

    public BannedChampion::getTeamName( void ): string

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `pickTurn` | `int` |  The pick turn this ban was made |
| `championId` | `double` |  The champion ID for the ban |
| `teamId` | `double` |  ID for the team who banned this champion |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getChampionIcon`  | ` void ` | `string` | Get champion icon for banned champion |
| `getChampionName`  | ` void ` | `string` | Get champion name for banned champion |
| `getTeamName`  | ` void ` | `string` | Get team name ( BLUE or RED ) |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

