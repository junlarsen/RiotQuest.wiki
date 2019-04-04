# TeamBans

Collection extension for [TeamBans](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatch).

# Class Synopsis


```php
TeamBans extends Collection {

    public pickTurn: int

    public championId: int

    public TeamBans::getChampionIcon( void ): string

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `pickTurn` | `int` |  Which turn this ban was made |
| `championId` | `int` |  ID of champion who was banned |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getChampionIcon`  | ` void ` | `string` | Get champion icon for banned champion |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

