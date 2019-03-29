# LeaguePosition

Collection extension for [LeaguePosition](https://developer.riotgames.com/api-methods/#league-v4/GET_getAllLeaguePositionsForSummoner).

# Class Synopsis


```php
LeaguePosition extends Collection {

    public queueType: string

    public summonerName: string

    public position: string

    public hotStreak: boolean

    public miniSeries: MiniSeries

    public wins: int

    public veteran: boolean

    public losses: int

    public rank: string

    public leagueId: string

    public inactive: boolean

    public freshBlood: boolean

    public leagueName: string

    public tier: string

    public summonerId: string

    public leaguePoints: int

    public LeaguePosition::getWinrate( void ): float|int

    public LeaguePosition::getLeagueName( void ): string

    public LeaguePosition::getGamesPlayed( void ): mixed

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `queueType` | `string` |  |
| `summonerName` | `string` |  |
| `position` | `string` |  |
| `hotStreak` | `boolean` |  |
| `miniSeries` | `MiniSeries` |  |
| `wins` | `int` |  |
| `veteran` | `boolean` |  |
| `losses` | `int` |  |
| `rank` | `string` |  |
| `leagueId` | `string` |  |
| `inactive` | `boolean` |  |
| `freshBlood` | `boolean` |  |
| `leagueName` | `string` |  |
| `tier` | `string` |  |
| `summonerId` | `string` |  |
| `leaguePoints` | `int` |  |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getWinrate`  | ` void ` | `float,int` | Get the winrate for this player |
| `getLeagueName`  | ` void ` | `string` | Get the league string (eg. BRONZE I 76 LP) |
| `getGamesPlayed`  | ` void ` | `mixed` | Get amount of games played |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

