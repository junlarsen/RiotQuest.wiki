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

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `seasonId` | `int` |  |
| `queueId` | `int` |  |
| `gameId` | `double` |  |
| `participantIdentities` | `ParticipantIdentityList` |  |
| `gameVersion` | `string` |  |
| `platformId` | `string` |  |
| `gameMode` | `string` |  |
| `mapId` | `int` |  |
| `gameType` | `string` |  |
| `teams` | `TeamStatsList` |  |
| `participants` | `MatchParticipantList` |  |
| `gameDuration` | `double` |  |
| `gameCreation` | `double` |  |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getTimeline`  | ` void ` | `MatchTimeline` | Gets the timeline for this match |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

