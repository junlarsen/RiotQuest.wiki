# TeamStats

Collection extension for [TeamStats](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatch).

# Class Synopsis


```php
TeamStats extends Collection {

    public firstDragon: boolean

    public firstInhibitor: boolean

    public bans: TeamBansList

    public baronKills: int

    public firstRiftHerald: boolean

    public firstBaron: boolean

    public riftHeraldKills: int

    public teamId: int

    public firstBlood: boolean

    public firstTower: boolean

    public vilemawKills: int

    public inhibitorKills: int

    public towerKills: int

    public dominionVictoryScore: int

    public win: string

    public dragonKills: int

    public TeamStats::getWinBoolean( void ): bool

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `firstDragon` | `boolean` |  Did this team get first dragon |
| `firstInhibitor` | `boolean` |  Did this team get the first inhibitor |
| `bans` | `TeamBansList` |  List of champions this team banned |
| `baronKills` | `int` |  Amount of barons killed by team |
| `firstRiftHerald` | `boolean` |  Did this team kill the first  |
| `firstBaron` | `boolean` |  Did this team kill the first baron |
| `riftHeraldKills` | `int` |  Amount of rift heralds killed by team |
| `teamId` | `int` |  Team ID |
| `firstBlood` | `boolean` |  Did this team get first blood |
| `firstTower` | `boolean` |  Did this team get first tower |
| `vilemawKills` | `int` |  Amount of vilemaws killed by team |
| `inhibitorKills` | `int` |  Amount of inhibitors taken down by team |
| `towerKills` | `int` |  Amount of towers taken down by team |
| `dominionVictoryScore` | `int` |  Victory score in dominion |
| `win` | `string` |  Did this team win or not |
| `dragonKills` | `int` |  Amount of dragons killed by team |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getWinBoolean`  | ` void ` | `bool` | Returns the team win result as a bool |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

