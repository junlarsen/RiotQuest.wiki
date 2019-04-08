# FeaturedGameInfo

Collection extension for [FeaturedGameInfo](https://developer.riotgames.com/api-methods/#spectator-v4/GET_getFeaturedGames).

# Class Synopsis


```php
FeaturedGameInfo extends Collection {

    public gameId: double

    public gameStartTime: double

    public platformId: string

    public gameMode: string

    public mapId: double

    public gameType: string

    public bannedChampions: BannedChampionList

    public observers: Observer

    public participants: ParticipantList

    public gameLength: double

    public gameQueueConfigId: double

    public FeaturedGameInfo::getStartTime( void ): Carbon|CarbonInterface

    public FeaturedGameInfo::getRelativeStartTimeMs( void ): int

    public FeaturedGameInfo::getObserverKey( void ): string

    public FeaturedGameInfo::getBannedChampionIds( void ): array

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `gameId` | `double` |  Game ID for this game |
| `gameStartTime` | `double` |  Unix timestamp of when this game started |
| `platformId` | `string` |  Platform game is being played on |
| `gameMode` | `string` |  Game mode game is being played |
| `mapId` | `double` |  Map game is being played on |
| `gameType` | `string` |  Game type of game |
| `bannedChampions` | `BannedChampionList` |  Banned champions in this game |
| `observers` | `Observer` |  Observers for this game |
| `participants` | `ParticipantList` |  List of participants in game |
| `gameLength` | `double` |  Length game has been going for |
| `gameQueueConfigId` | `double` |  Queue ID of game |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getStartTime`  | ` void ` | `Carbon,CarbonInterface` | Get Carbon instance for start time |
| `getRelativeStartTimeMs`  | ` void ` | `int` | Get relative start time |
| `getObserverKey`  | ` void ` | `string` | Get the observer key |
| `getBannedChampionIds`  | ` void ` | `array` | Get the banned champion |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

