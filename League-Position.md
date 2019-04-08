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

    public LeaguePosition::getFormattedName( void ): string

    public LeaguePosition::getGamesPlayed( void ): int

    public LeaguePosition::getSummoner( void ): Summoner

    public LeaguePosition::isInMiniSeries( void ): bool

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `queueType` | `string` |  The queue type RANKED_SOLO_5x5 |
| `summonerName` | `string` |  Summoner name for this league item |
| `position` | `string` |  The current position for this player |
| `hotStreak` | `boolean` |  Hotstreak  |
| `miniSeries` | `MiniSeries` |  Promotion series |
| `wins` | `int` |  Number of wins this season |
| `veteran` | `boolean` |  Has player played 100 |
| `losses` | `int` |  Number of losses this season |
| `rank` | `string` |  Rank in tier  |
| `leagueId` | `string` |  League ID for this summoner |
| `inactive` | `boolean` |  Is this user decaying |
| `freshBlood` | `boolean` |  Did this user recently join this league |
| `leagueName` | `string` |  Name of league |
| `tier` | `string` |  Tier of rank  |
| `summonerId` | `string` |  SummonerID of user |
| `leaguePoints` | `int` |  Amount of LP |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getWinrate`  | ` void ` | `float,int` | Get the winrate for this player |
| `getFormattedName`  | ` void ` | `string` | Get the league string (eg. BRONZE I 76 LP) |
| `getGamesPlayed`  | ` void ` | `int` | Get amount of games played |
| `getSummoner`  | ` void ` | `Summoner` | Get the summoner object of this player |
| `isInMiniSeries`  | ` void ` | `bool` | Determine whether this player is in a promotional series |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

