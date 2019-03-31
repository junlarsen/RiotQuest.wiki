# ChampionInfo

Collection extension for [ChampionInfo](https://developer.riotgames.com/api-methods/#champion-v3/GET_getChampionInfo).

# Class Synopsis


```php
ChampionInfo extends Collection {

    public freeChampionIdsForNewPlayers: IntList

    public freeChampionIds: IntList

    public maxNewPlayerLevel: int

    public ChampionInfo::getCombinedList( void ): Collection

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `freeChampionIdsForNewPlayers` | `IntList` |  List of champions that are free for level  |
| `freeChampionIds` | `IntList` |  List of champions that are free for everybody else |
| `maxNewPlayerLevel` | `int` |  Threshold to keep the forNewPlayers rotation |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getCombinedList`  | ` void ` | `Collection` | Get a collection of combined lists |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

