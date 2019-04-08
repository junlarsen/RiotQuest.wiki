# MatchParticipant

Collection extension for [MatchParticipant](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatch).

# Class Synopsis


```php
MatchParticipant extends Collection {

    public stats: ParticipantStats

    public participantId: int

    public runes: RuneList

    public timeline: ParticipantTimeline

    public teamId: int

    public spell1Id: int

    public spell2Id: int

    public masteries: MasteryList

    public highestAchievedSeasonTier: string

    public championId: int

    public MatchParticipant::getTeamName( void ): string

    public MatchParticipant::getChampionIcon( void ): string

    public MatchParticipant::getChampionName( void ): string

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `stats` | `ParticipantStats` |  Stats for participant |
| `participantId` | `int` |  ID of player |
| `runes` | `RuneList` |  Old runes list |
| `timeline` | `ParticipantTimeline` |  |
| `teamId` | `int` |  Team of player |
| `spell1Id` | `int` |  Left summoner spell ID |
| `spell2Id` | `int` |  Right summoner spell ID |
| `masteries` | `MasteryList` |  Old masteries list |
| `highestAchievedSeasonTier` | `string` |  Highest tier achieved this season |
| `championId` | `int` |  Champion ID of player |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getTeamName`  | ` void ` | `string` | Get the BLUE or RED name of team |
| `getChampionIcon`  | ` void ` | `string` | Get the champion icon URL |
| `getChampionName`  | ` void ` | `string` | Get the champion name |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

