# ChampionMastery

Collection extension for [ChampionMastery](https://developer.riotgames.com/api-methods/#champion-mastery-v4/GET_getChampionMastery).

# Class Synopsis


```php
ChampionMastery extends Collection {

    public chestGranted: boolean

    public championLevel: int

    public championPoints: int

    public championId: double

    public championPointsUntilNextLevel: double

    public lastPlayTime: double

    public tokensEarned: int

    public championPointsSinceLastLevel: double

    public summonerId: string

    public ChampionMastery::getSummoner( void ): Summoner

    public ChampionMastery::getChampionIcon( void ): string

    public ChampionMastery::getLastPlayed( void ): Carbon|CarbonInterface

    public ChampionMastery::isChestGranted( void ): bool

    public ChampionMastery::getChampionName( void ): string

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `chestGranted` | `boolean` |  Has a chest been earned this season for this champion |
| `championLevel` | `int` |  Mastery level on champion |
| `championPoints` | `int` |  Number of points on champion |
| `championId` | `double` |  The champion ID |
| `championPointsUntilNextLevel` | `double` |  Points until next mastery level |
| `lastPlayTime` | `double` |  Unix Timestamp of last playtime |
| `tokensEarned` | `int` |  Mastery tokens earned towards graduation |
| `championPointsSinceLastLevel` | `double` |  Points earned since last level |
| `summonerId` | `string` |  The summoner ID |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getSummoner`  | ` void ` | `Summoner` | Gets the summoner which holds this mastery |
| `getChampionIcon`  | ` void ` | `string` | Get champion icon for banned champion |
| `getLastPlayed`  | ` void ` | `Carbon,CarbonInterface` | Get Carbon instance for last playtime |
| `isChestGranted`  | ` void ` | `bool` | Checks whether chest has been granted |
| `getChampionName`  | ` void ` | `string` | Gets the champion name for this mastery record |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

