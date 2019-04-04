# Player

Collection extension for [Player](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatch).

# Class Synopsis


```php
Player extends Collection {

    public currentPlatformId: string

    public summonerName: string

    public matchHistoryUri: string

    public platformId: string

    public currentAccountId: string

    public profileIcon: int

    public summonerId: string

    public accountId: string

    public Player::getSummonerIcon( void ): string

    public Player::getSummoner( void ): Summoner

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `currentPlatformId` | `string` |  The current region the summoner is on |
| `summonerName` | `string` |  Summoner name of player |
| `matchHistoryUri` | `string` |  Link to match history |
| `platformId` | `string` |  The region the account was created on |
| `currentAccountId` | `string` |  Current account ID |
| `profileIcon` | `int` |  Summoner icon ID |
| `summonerId` | `string` |  Current summoner Id |
| `accountId` | `string` |  Original account ID |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getSummonerIcon`  | ` void ` | `string` | Get the summoner icon link |
| `getSummoner`  | ` void ` | `Summoner` | Get the summoner object |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

