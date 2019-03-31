# League

Collection extension for [League](https://developer.riotgames.com/api-methods/#league-v4/GET_getAllLeaguePositionsForSummoner).

# Class Synopsis


```php
League extends Collection {

    public leagueId: string

    public tier: string

    public entries: LeagueItemList

    public queue: string

    public name: string

    public League::getPlayerWhereId( any $id ): LeagueItem

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `leagueId` | `string` |  The league ID of this league |
| `tier` | `string` |  Which tier this league is |
| `entries` | `LeagueItemList` |  Players in this league |
| `queue` | `string` |  Queue type for this league |
| `name` | `string` |  The league |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getPlayerWhereId`  | `any $id` | `LeagueItem` | Get player in league where summoner ID is equal to given ID |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

