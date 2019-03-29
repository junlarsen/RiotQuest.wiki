# ChampionMasteryList

Collection extension for [ChampionMasteryList](https://developer.riotgames.com/api-methods/#champion-mastery-v4/GET_getAllChampionMasteries).

# Class Synopsis

This is a List Collection. RiotQuest uses list objects over native arrays that way we can append functions to them.

Lists work just like regular arrays, but in addition you can append methods to them.

```php
ChampionMasteryList extends Collection {

    public ChampionMasteryList::getWhere( any $id ): ChampionMastery

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getWhere`  | `any $id` | `ChampionMastery` | Get the mastery object where the champion ID is equal to given ID |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

