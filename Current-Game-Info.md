# CurrentGameInfo

Collection extension for [CurrentGameInfo](https://developer.riotgames.com/api-methods/#spectator-v4/GET_getCurrentGameInfoBySummoner).

# Class Synopsis


```php
CurrentGameInfo extends Collection {

    public gameId: double

    public gameStartTime: double

    public platformId: string

    public gameMode: string

    public mapId: double

    public gameType: string

    public bannedChampions: BannedChampionList

    public observers: Observer

    public participants: CurrentGameParticipantList

    public gameLength: double

    public gameQueueConfigId: double

    public CurrentGameInfo::getStartTime( void ): Carbon

    public CurrentGameInfo::getRelativeStartTimeMs( void ): int

    public CurrentGameInfo::getObserverKey( void ): string

    public CurrentGameInfo::getBannedChampionIds( void ): array

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `gameId` | `double` |  Game ID for the live game |
| `gameStartTime` | `double` |  Unix timestamp for game start |
| `platformId` | `string` |  Platform game is being played on |
| `gameMode` | `string` |  Game mode which is being played |
| `mapId` | `double` |  Map which is being played |
| `gameType` | `string` |  Game type which is being played |
| `bannedChampions` | `BannedChampionList` |  List of banned champions |
| `observers` | `Observer` |  Observer for this game |
| `participants` | `CurrentGameParticipantList` |  List of participants in this game |
| `gameLength` | `double` |  Length this game has been going for |
| `gameQueueConfigId` | `double` |  Queue ID for this game |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getStartTime`  | ` void ` | `Carbon` | Get Carbon instance for start time |
| `getRelativeStartTimeMs`  | ` void ` | `int` | Get relative start time |
| `getObserverKey`  | ` void ` | `string` | Get the observer key |
| `getBannedChampionIds`  | ` void ` | `array` | Get the banned champion |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

