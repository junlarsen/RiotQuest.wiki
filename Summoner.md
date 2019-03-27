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

    public Summoner::getIconLink( any $provider = ddragon ): string

    public Summoner::rankedPositions( void ): mixed

    public Summoner::matchlist( void ): mixed

    public Summoner::masteryScore( void ): mixed

    public Summoner::masteries( void ): mixed

    public Summoner::liveGame( void ): mixed

    public Summoner::code( void ): mixed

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
| `getIconLink`  | `any $provider = ddragon` | `string` | Get the current summoner icon link |
| `rankedPositions`  | ` void ` | `mixed` | Get the ranked positions for summoner |
| `matchlist`  | ` void ` | `mixed` | Get the matchlist for summoner |
| `masteryScore`  | ` void ` | `mixed` | Get the total mastery score for summoner |
| `masteries`  | ` void ` | `mixed` | Get all masteries for summoner |
| `liveGame`  | ` void ` | `mixed` | Get the live game for summoner |
| `code`  | ` void ` | `mixed` | Get the set third-party-code for summoner |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

