# Summoner

Collection extension for [Summoner](https://developer.riotgames.com/api-methods/#summoner-v4/GET_getBySummonerName).

# Class Synopsis


```php
Summoner extends Collection {

    public id: string

    public accountId: string

    public puuid: string

    public name: string

    public profileIconId: int

    public revisionDate: double

    public summonerLevel: int

    public Summoner::getSummonerIcon( void ): string

    public Summoner::getRanked( void ): LeaguePositionList

    public Summoner::getMatchlist( any $filters ): MatchHistory

    public Summoner::getMasteryScore( void ): int

    public Summoner::getMasteryList( void ): ChampionMasteryList

    public Summoner::getCurrentGame( void ): CurrentGameInfo

    public Summoner::getThirdPartyCode( void ): string

    public Summoner::isUnranked( void ): bool

    public Summoner::isAboveNewPlayerThreshold( void ): bool

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `id` | `string` |  |
| `accountId` | `string` |  |
| `puuid` | `string` |  |
| `name` | `string` |  |
| `profileIconId` | `int` |  |
| `revisionDate` | `double` |  |
| `summonerLevel` | `int` |  |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getSummonerIcon`  | ` void ` | `string` | Get the current summoner icon link |
| `getRanked`  | ` void ` | `LeaguePositionList` | Get the ranked positions for summoner |
| `getMatchlist`  | `any $filters` | `MatchHistory` | Get the matchlist for summoner |
| `getMasteryScore`  | ` void ` | `int` | Get the total mastery score for summoner |
| `getMasteryList`  | ` void ` | `ChampionMasteryList` | Get all masteries for summoner |
| `getCurrentGame`  | ` void ` | `CurrentGameInfo` | Get the live game for summoner |
| `getThirdPartyCode`  | ` void ` | `string` | Get the set third-party-code for summoner |
| `isUnranked`  | ` void ` | `bool` | Returns whether this user is unranked or not |
| `isAboveNewPlayerThreshold`  | ` void ` | `bool` | Determines whether the player gets to use the low-level or normal rotation |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

