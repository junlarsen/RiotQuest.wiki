# Champion Info

Collection extension for [ChampionInfoDto](https://developer.riotgames.com/api-methods/#champion-v3/GET_getChampionInfo).

# Class Synopsis

```php
ChampionInfo extends Collection {

    public $freeChampionIdsForNewPlayers: IntList

    public $freeChampionIds: IntList

    public $maxNewPlayerLevel: int

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| freeChampionIdsForNewPlayers | [IntList](Int-List) | IntList collection of champions which are free to new players. |
| freeChampionIds | [IntList](Int-List) | IntList collection of champions which are free for everybody above level 10. |
| maxNewPlayerLevel | [int](https://www.php.net/manual/en/language.types.integer.php) | The threshold to have access to `freeChampionIdsForNewPlayers`. Passing this level means you will get the regular (`freeChampionIds`) rotation. |

# Methods

This class does not have any class methods.