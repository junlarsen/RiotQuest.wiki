# Match

Collection extension for [Match](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatch).

# Class Synopsis


```php
Match extends Collection {

    public seasonId: int

    public queueId: int

    public gameId: double

    public participantIdentities: ParticipantIdentityList

    public gameVersion: string

    public platformId: string

    public gameMode: string

    public mapId: int

    public gameType: string

    public teams: TeamStatsList

    public participants: MatchParticipantList

    public gameDuration: double

    public gameCreation: double

    public Match::getTimeline( void ): MatchTimeline

    public Match::getRelativeStartTimeMs( void ): int

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `seasonId` | `int` |  Season ID the game was played on |
| `queueId` | `int` |  Queue game was played on |
| `gameId` | `double` |  Game ID of game |
| `participantIdentities` | `ParticipantIdentityList` |  List of participants in this game |
| `gameVersion` | `string` |  Game version game was played on |
| `platformId` | `string` |  Region game was played on |
| `gameMode` | `string` |  Game mode of game |
| `mapId` | `int` |  Which map the game was played on |
| `gameType` | `string` |  Which type of game this was |
| `teams` | `TeamStatsList` |  List of team stats |
| `participants` | `MatchParticipantList` |  List of player stats |
| `gameDuration` | `double` |  Game duration in ms |
| `gameCreation` | `double` |  Game creation in UNIX timestamp |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getTimeline`  | ` void ` | `MatchTimeline` | Gets the timeline for this match |
| `getRelativeStartTimeMs`  | ` void ` | `int` | Get relative time since this game was ended in ms |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

