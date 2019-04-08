# LeagueItem

Collection extension for [LeagueItem](https://developer.riotgames.com/api-methods/#league-v4/GET_getLeagueById).

# Class Synopsis


```php
LeagueItem extends Collection {

    public summonerName: string

    public hotStreak: boolean

    public miniSeries: MiniSeries

    public wins: int

    public veteran: boolean

    public losses: int

    public freshBlood: boolean

    public inactive: boolean

    public rank: string

    public summonerId: string

    public leaguePoints: int

    public LeagueItem::getSummoner( void ): Summoner

    public LeagueItem::getWinrate( void ): float|int

    public LeagueItem::getGamesPlayed( void ): int

    public LeagueItem::isInMiniSeries( void ): bool

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `summonerName` | `string` |  Summoner name of player |
| `hotStreak` | `boolean` |  Is player on hot |
| `miniSeries` | `MiniSeries` |  Promotion series |
| `wins` | `int` |  Number of wins in this season |
| `veteran` | `boolean` |  Has player played over 100 games in this league |
| `losses` | `int` |  Number of losses this season |
| `freshBlood` | `boolean` |  Did player recently join this league |
| `inactive` | `boolean` |  Is this player decaying |
| `rank` | `string` |  Rank of player |
| `summonerId` | `string` |  Summoner ID of player |
| `leaguePoints` | `int` |  LP for player |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getSummoner`  | ` void ` | `Summoner` | Get the summoner object for this league item |
| `getWinrate`  | ` void ` | `float,int` | Get the winrate for this player |
| `getGamesPlayed`  | ` void ` | `int` | Get amount of games played |
| `isInMiniSeries`  | ` void ` | `bool` | Determine whether this player is in a promotional series |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

