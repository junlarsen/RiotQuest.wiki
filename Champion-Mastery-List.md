# ChampionMasteryList

Collection extension for [ChampionMasteryList](https://developer.riotgames.com/api-methods/#champion-mastery-v4/GET_getAllChampionMasteries).

# Class Synopsis

This is a List Collection. RiotQuest uses list objects over native arrays that way we can append functions to them.

Lists work just like regular arrays, but in addition you can append methods to them.

```php
ChampionMasteryList extends Collection {

    public ChampionMasteryList::findChampion( any $id ): ChampionMastery

    public ChampionMasteryList::getWhereLevelEquals( any $level ): Collection

    public ChampionMasteryList::getWhereLevelMoreThan( any $level ): Collection

    public ChampionMasteryList::getWhereLevelLessThan( any $level ): Collection

    public ChampionMasteryList::getWherePointsMoreThan( any $points ): Collection

    public ChampionMasteryList::getWherePointsLessThan( any $points ): Collection

    public ChampionMasteryList::getWhereChestGranted( void ): Collection

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `findChampion`  | `any $id` | `ChampionMastery` | Get the mastery object where the champion ID is equal to given ID |
| `getWhereLevelEquals`  | `any $level` | `Collection` | Get every mastery record where level is equal to given level |
| `getWhereLevelMoreThan`  | `any $level` | `Collection` | Get every mastery record where level is more than given level |
| `getWhereLevelLessThan`  | `any $level` | `Collection` | Get every mastery record where level is less than given level |
| `getWherePointsMoreThan`  | `any $points` | `Collection` | Get every mastery record where points is more than given points |
| `getWherePointsLessThan`  | `any $points` | `Collection` | Get every mastery record where points is less than given points |
| `getWhereChestGranted`  | ` void ` | `Collection` | Get every mastery record where the chest has been acquired |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

